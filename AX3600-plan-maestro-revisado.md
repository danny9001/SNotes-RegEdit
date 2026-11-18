# Plan Maestro revisado — Xiaomi Mi AIoT Router AX3600 → OpenWrt

> Documento de contexto para retomar el trabajo en Claude Code (PC o sesión conectada a tu PC).
> Incluye: el plan original, la revisión crítica, el plan corregido, el protocolo de ejecución segura y los datos que faltan.
>
> **Estado de verificación:** esta revisión se hizo de memoria, **sin poder consultar las fuentes en vivo**. Todo lo marcado con ⚠️ debe confirmarse contra la wiki de OpenWrt, el README de cada herramienta y el registro NVD **antes de ejecutar**.

---

## 0. Resumen ejecutivo

- Objetivo: reemplazar el firmware stock del AX3600 por OpenWrt, con respaldo completo, endurecimiento y recuperación posible.
- El plan original es buena base (respaldo de ART, partición alterna, WireGuard, segmentación IoT), pero tiene **errores que pueden causar daño real**, sobre todo en el menú de xmir-patcher, la promesa de "consolidar 256 MB", el ancho de canal/país y la verificación del respaldo.
- Recomendación de ruta: **OpenWrt oficial primero** → medir → **NSS solo si hace falta**.
- Regla de oro: **no se escribe nada en la flash hasta que el respaldo esté verificado con hash dentro del router y en la PC, y copiado en 2–3 lugares.**
- Nada puede garantizar riesgo cero. Lo que sí se garantiza es **recuperación posible**: ART respaldado, TFTP preparado, `uart_en`/`boot_wait` activos y firmware stock descargado.

---

## 1. Hardware (datos a confirmar ⚠️)

| Componente | Dato del plan original | Observación |
|---|---|---|
| SoC | Qualcomm IPQ8071A, 4× Cortex-A53 a 1.4 GHz | Plausible; confirmar en la wiki (ToH). |
| NSS | Coprocesador NSS, dual-core ~1.7 GHz | Solo útil con compilaciones NSS (comunitarias). |
| RAM | 512 MB DDR3 | OK. |
| Flash | 256 MB NAND | Ver §3.2: el particionado no se "consolida" con sysupgrade. |
| 5 GHz | QCN5054 4×4, 160 MHz, hasta 2402 Mbps | ⚠️ Confirmar en la wiki. La cifra de 2402 admite más de una lectura. |
| 2.4 GHz | QCN5024 2×2, 40 MHz, hasta 574 Mbps | Recomendado usar 20 MHz (HE20), ver §6. |
| Radio AIoT | QCA9889 1×1 (ath10k) | No asumir que `radio0/1/2` coinciden con la tabla: verificar. |
| Puertos | 4× GbE (1 WAN + 3 LAN), switch QCA8075 | Sin USB ni 2.5G. |

Afirmaciones que NO deben darse por hechas:
- "200–300 clientes activos": cifra de marketing.
- "Xiaomi usa la tabla del Redmi AX6 y deja 15 MB en /overlay": sin fuente. Borrar o citar.
- "La radio AIoT envía metadatos de red a Xiaomi Cloud": no documentado así. Tratar como **sospecha**.

---

## 2. Vulnerabilidades y problemas del firmware stock (⚠️ verificar en NVD)

- CVE-2020-14109 (inyección de comandos en `meshd`), CVE-2020-14111 (inyección en interfaz web, CVSS 7.8 según el plan), CVE-2020-14124 (desbordamiento en `librsa.so`). Revisar versiones afectadas y añadir CVE más recientes de routers Xiaomi.
- Ramas finales: Global 3.0.22 y China 1.1.19 (⚠️ confirmar). Sin actualizaciones desde entonces → equipo sin parches modernos.
- Problema de interoperabilidad con tarjetas Intel AX200/AX201/AX210 en 5 GHz (nota oficial de Intel citada en el plan; ⚠️ confirmar el enlace).
- Port forwarding con PPPoE directo: puede fallar en stock.

---

## 3. Errores críticos del plan original

### 3.1 xmir-patcher: la opción 7 probablemente NO es "parchear bdata"
Según versiones que conozco, el menú es aproximadamente: 1 IP · 2 conectar/exploit · 3 info del equipo · **4 respaldo completo** · 5 idiomas · **6 SSH permanente** · **7 instalar firmware** · 8 otras funciones.
- Elegir 7 creyendo que parchea bdata podría **instalar un firmware**.
- **Acción:** leer las opciones en pantalla; usar **4** para respaldo y **6** para SSH permanente. **No tocar bdata** (MAC y región).
- ⚠️ La numeración puede cambiar entre versiones: manda lo que muestre la pantalla.

### 3.2 La "consolidación de los 256 MB" es falsa
`sysupgrade -n` en OpenWrt oficial **no fusiona particiones**: escribe en `rootfs`/`rootfs_1` según `flag_boot_rootfs`. El overlay será de decenas de MB, **no >150 MB**. Usar toda la NAND exige cambiar la tabla de particiones/U-Boot (otro procedimiento, mucho más riesgoso).
- **Acción:** eliminar la promesa y su verificación (`df -h` > 150 MB), para no creer que algo falló cuando todo está bien.

### 3.3 Wi-Fi: país, HE160, potencia, HE40
- Para Bolivia, la regdb de Linux probablemente limita 5 GHz a **80 MHz** (⚠️ comprobar con `iw reg get`). Si es así, `HE160` no se activará.
- Poner otro país para saltar límites es ilegal; no se recomienda.
- La potencia **no se "desbloquea"**: la fijan la regdb y los datos de calibración (BDF/ART). Eliminar la verificación "Tx-Power 23–30 dBm".
- 2.4 GHz: preferir **HE20** a HE40 en zonas con muchas redes.
- No asumir `radio0 = 5 GHz`: revisar `uci show wireless` e `iw phy`.

### 3.4 Respaldo sin verificación de integridad
- El sha256 se calcula **en la PC después de copiar**: no detecta copias corruptas.
- Solo se vuelcan mtd0–mtd11: faltan **mtd12, mtd13** y cualquier otra partición de `/proc/mtd`.
- **Acción:** hash **en el router** (`md5sum`/`sha256sum` de cada `.bin`), copiar, hash en la PC y **comparar**. Guardar copias en 2–3 lugares (PC, USB, nube). El ART es único de tu unidad.

---

## 4. Problemas importantes

1. **NSS vs seguridad.** Las compilaciones de qosmio/openwrt-ipq son comunitarias: parches más tardíos y menos pruebas. Empezar con OpenWrt **oficial**; con software flow offloading se llega cerca de 1 Gbps en NAT sobre IPoE. Pasar a NSS solo si se mide falta de rendimiento (PPPoE + SQM, Wi-Fi muy cargado). Las cifras "650–750" y "940+ Mbps/CPU<5 %" son orientativas, **no criterio de aceptación**.
2. **`irqbalance` y `packet_steering` con NSS** suelen ser contraproducentes (NSS gestiona su afinidad). Activarlos solo con firmware oficial. SQM con NSS usa `nss-qdisc`.
3. **Receta de compilación frágil.**
   - Usar el **config seed del repositorio** (p. ej. `nss-setup/config-nss.seed` o equivalente actual), no un `.config` escrito a mano: `make defconfig` descarta en silencio símbolos inexistentes. Comprobar con `grep -E 'NSS|ATH11K_MEM' .config`.
   - Añadir `make download -j8` antes de compilar; ante fallos, `make -j1 V=s`.
   - Tiempo real: **1–3 horas** la primera vez (no 25 min).
   - WSL2: compilar dentro de `~` (nunca `/mnt/c`), no como root, y limpiar el PATH de rutas de Windows:
     `export PATH=$(echo $PATH | tr ':' '\n' | grep -v /mnt/ | paste -sd:)`
   - Alternativa sin compilar local: GitHub Actions con `JuliusBairaktaris/Qualcommax_NSS_Builder`.
4. **Flags de nvram.** Comparar con la wiki actual. Posible flag adicional: `nvram set flag_boot_success=1` (⚠️ confirmar). `uart_en=1` y `boot_wait=on` ayudan a la recuperación.
5. **WireGuard y CGNAT.** Muchos ISP en Bolivia usan CGNAT. Comparar la IP WAN del router con la de ifconfig.me; si difieren, el servidor WG no será accesible desde fuera → pedir IP pública/IPv6 o usar Tailscale/ZeroTier.

---

## 5. Ajustes de configuración (hardening corregido)

- **Zona IoT:** si el input está en REJECT, permitir **DHCP (UDP 67) y DNS (53)** hacia el router. Si solo hay Wi-Fi no hace falta VLAN: basta interfaz + zona separadas. Permitir salida a WAN; bloquear hacia LAN y puertos de administración (22/80/443) del router.
- **DNS:** en lugar de bloquear el 53 saliente, **redirigirlo (DNAT) al router**; muchos IoT tienen 8.8.8.8 fijo. Bloquear también DoT (853). DoH por `https-dns-proxy` a Quad9/Cloudflare.
- **SSH:** deshabilitar contraseña **solo después** de verificar acceso con llave. Dropbear solo en `lan`.
- **WPA3:** activar 802.11w (PMF), desactivar WPS; modo mixto WPA2/WPA3 si hay equipos antiguos. Si las Intel AX2xx fallan, actualizar sus drivers primero.
- **sysctl:** usar `/etc/sysctl.d/99-custom.conf` (no `sysctl.conf`); revisar el valor por defecto de `nf_conntrack_max` antes de cambiarlo.
- **banIP:** activar con listas razonables y revisar falsos positivos.
- **Mantenimiento:** `luci-app-attendedsysupgrade` (firmware oficial), `sysupgrade -b` para exportar configuración y guardar la lista de paquetes instalados.
- **Firmware stock (si se pospone la migración):** apagar AIoT/nube, desactivar UPnP y administración desde WAN, Wi-Fi de invitados para IoT, DNS Quad9 (9.9.9.9 / 149.112.112.112) o Cloudflare Security (1.1.1.2 / 1.0.0.2). Antes de actualizar el stock, comprobar en el README de xmir-patcher que el exploit siga siendo compatible.

---

## 6. Plan corregido por fases

### Fase 0 — Preparación y solo lectura
- PC conectada **por cable** a un puerto LAN. Tener a mano la contraseña del panel web.
- Descargar y guardar localmente: firmware stock `.bin` oficial y **MiWiFi Repair Tool** (recuperación TFTP).
- Descargar imagen **OpenWrt oficial** (factory `.ubi` y sysupgrade) desde el Firmware Selector, con paquetes extra (luci-ssl, wireguard, https-dns-proxy, banip, dnsmasq-full). Verificar sha256.
- Leer en la wiki (ToH AX3600) el procedimiento de instalación vigente.
- Registrar: versión de firmware actual y si el ISP da IP pública o CGNAT.

### Fase 1 — Acceso SSH
- Clonar `openwrt-xiaomi/xmir-patcher`; leer su README y versiones compatibles.
- Ejecutar `./run.sh`, **leer el menú en pantalla**, usar 2 (conectar/exploit) y 6 (SSH permanente) según lo que muestre.
- Verificar: `ssh root@192.168.31.1`.

### Fase 2 — Respaldo (puerta de seguridad)
1. `cat /proc/mtd` y guardar la salida.
2. Volcar **todas** las particiones listadas (incluidas rootfs y rootfs_1), o usar la opción 4 de xmir-patcher.
3. Calcular hash **en el router**, copiar con `scp -O`, calcular hash **en la PC**, comparar.
4. Copias en 2–3 ubicaciones. Verificar que ART (`0:ART`), `bdata`, `nvram` están presentes y no vacías.
5. **No continuar** hasta que todo coincida y se confirme expresamente.

### Fase 3 — Instalación de OpenWrt oficial
- Identificar partición activa: `nvram get flag_boot_rootfs`.
- Flashear la **alterna** con el `.ubi` (comandos exactos de la wiki vigente; los del plan original son referencia: si 0 → mtd13 y boot=1; si 1 → mtd12 y boot=0; `uart_en=1`, `boot_wait=on`, `nvram commit`).
- Mostrar comando, partición destino y valores de nvram **antes** de ejecutar; ejecutar solo con aprobación explícita.
- Reinicio (~90 s); el router responde en 192.168.1.1.
- Si el procedimiento de la wiki incluye un segundo paso con sysupgrade, seguirlo **sin** esperar que cambie el tamaño del overlay.

### Fase 4 — Wi-Fi y rendimiento
- `uci show wireless`, `iw phy`, `iw reg get` para identificar radios y país.
- País correcto, anchos soportados por la regdb (80 MHz en 5 GHz si BO no permite 160), 2.4 GHz en HE20.
- Medir NAT/Wi-Fi (iperf3). Activar software flow offloading. Solo entonces decidir si hace falta NSS.

### Fase 5 — Endurecimiento
Aplicar §5 en bloques pequeños, con `sysupgrade -b` antes de cada bloque grande y comprobando que se mantiene el acceso antes del siguiente cambio.

### Fase 6 — (Opcional) NSS
- Solo si las medidas lo justifican. Respaldar la configuración, usar el seed del repositorio, compilar o usar Actions, flashear por sysupgrade tras confirmar compatibilidad. No activar irqbalance/packet_steering sin medir.

---

## 7. Protocolo de ejecución segura con Claude Code

1. **Modo de permisos normal, nunca automático**: cada comando que toque el router se muestra y se aprueba.
2. **Dónde corre:** Claude Code instalado en tu PC (terminal/WSL2) con cable al router, o una sesión cloud conectada a tu PC mediante Remote Control (la app pide aprobación). Una sesión cloud sola **no ve** 192.168.31.1.
3. **Puertas de seguridad (stop gates):**
   - Gate A: respaldo verificado por hash + copias externas.
   - Gate B: comandos de flasheo revisados contra la wiki vigente.
   - Gate C: tú presente con acceso físico al router.
4. **Prohibido sin aprobación expresa:** `dd` hacia mtd, `ubiformat`, `nvram set/commit`, `reboot`, `sysupgrade`.
5. **Registro:** guardar la salida de cada fase en un archivo de log local.
6. **Recuperación lista antes del flasheo:** stock `.bin`, MiWiFi Repair Tool, respaldos MTD, `uart_en=1`/`boot_wait=on`.

---

## 8. Checklist de aceptación

- [ ] Versión de firmware y tipo de IP (pública/CGNAT) anotados.
- [ ] Stock `.bin` y MiWiFi Repair Tool descargados.
- [ ] Todas las particiones respaldadas, hash router = hash PC, 2–3 copias.
- [ ] Wiki y README de xmir-patcher leídos en su versión actual.
- [ ] Imagen oficial verificada por sha256.
- [ ] Partición activa identificada; comandos de flasheo confirmados.
- [ ] OpenWrt arranca; acceso por SSH con llave comprobado antes de desactivar contraseña.
- [ ] Wi-Fi con país y anchos válidos (`iw reg get`).
- [ ] Zona IoT con DHCP/DNS permitidos; DNS redirigido al router.
- [ ] Configuración exportada (`sysupgrade -b`) y lista de paquetes guardada.
- [ ] Rendimiento medido antes de considerar NSS.

---

## 9. Datos pendientes del usuario

- Versión de firmware actual del router.
- ¿IP pública o CGNAT?
- ¿Tipo de conexión WAN: IPoE/DHCP o PPPoE?
- ¿Claude Code local en la PC o sesión conectada a la PC?
- ¿Tienes adaptador USB-TTL como respaldo de recuperación? (opcional pero recomendable)
- Dispositivos con Intel AX2xx u otros clientes antiguos que condicionen WPA3.

---

## 10. Fuentes de referencia (⚠️ consultar en su versión actual)

- OpenWrt Table of Hardware — Xiaomi AX3600 (particiones MTD, instalación UBI, recuperación TFTP/UART): https://openwrt.org/toh/xiaomi/ax3600
- OpenWrt Firmware Selector: https://firmware-selector.openwrt.org
- xmir-patcher: https://github.com/openwrt-xiaomi/xmir-patcher
- qosmio/openwrt-ipq (NSS): https://github.com/qosmio/openwrt-ipq
- JuliusBairaktaris/Qualcommax_NSS_Builder: https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder
- Foro OpenWrt — hilo de soporte del Xiaomi AX3600.
- Intel Support — incompatibilidad con Xiaomi AX3600.
- NIST NVD — CVE-2020-14109, CVE-2020-14111, CVE-2020-14124.
