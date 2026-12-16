# Configuración del entorno de laboratorio

Este documento describe la infraestructura sobre la que se realizan todos los ejercicios del repositorio: qué máquinas la componen, cómo están conectadas, cómo se desplegó cada componente y cómo verificar que todo funciona. Está escrito para que el entorno pueda reconstruirse desde cero siguiendo estos pasos.

**Estado:** ✅ Operativo (diciembre 2026)

---

## 1. Objetivo del entorno

Simular, a pequeña escala, la red de una organización monitoreada por un SOC:

- Un **SIEM** que centraliza y analiza eventos de seguridad.
- Un **endpoint corporativo** con telemetría avanzada, que actúa como víctima.
- Un **equipo atacante** para generar actividad maliciosa controlada.

El objetivo es practicar el ciclo completo de un analista SOC nivel 1: generar un ataque, detectarlo en el SIEM, investigarlo y documentarlo.

## 2. Equipo anfitrión (host)

| Componente | Detalle |
|---|---|
| CPU | AMD Ryzen 7 5700G (8 núcleos / 16 hilos, virtualización AMD-V habilitada) |
| RAM | 32 GB |
| Almacenamiento | SSD NVMe 1 TB |
| Hipervisor | Oracle VirtualBox 7.2.6 |
| Sistema operativo | Windows 11 |

## 3. Topología de red

```mermaid
flowchart LR
    subgraph LabSOC["Red NAT de VirtualBox: LabSOC (10.10.10.0/24)"]
        KALI["Kali Linux<br/>Atacante<br/>IP por DHCP"]
        WIN["win11-victima<br/>10.10.10.4<br/>Sysmon + agente Wazuh"]
        WAZUH["ubuntu-wazuh<br/>10.10.10.3<br/>Wazuh all-in-one"]
        KALI -. ataques controlados .-> WIN
        WIN -- "eventos (TCP 1514)" --> WAZUH
    end
    HOST["Host Windows<br/>(analista)"] -- "https://127.0.0.1:8443<br/>reenvío de puerto → 10.10.10.3:443" --> WAZUH
    LabSOC -- "salida a internet (NAT)" --> NET(("Internet"))
```

| Elemento | Valor |
|---|---|
| Tipo de red | Red NAT de VirtualBox |
| Nombre | `LabSOC` |
| Rango | `10.10.10.0/24` (254 direcciones utilizables, broadcast `10.10.10.255`) |
| DHCP | Habilitado (rango `10.10.10.3`–`10.10.10.254`), con reservas para el servidor y el endpoint |
| Reenvío de puertos | `wazuh-web`: TCP `127.0.0.1:8443` (host) → `10.10.10.3:443` (dashboard) |

**Comportamiento de la red:**

- Las máquinas de `LabSOC` se comunican entre sí directamente y pueden salir a internet (necesario para descargar paquetes y actualizaciones).
- Desde fuera de `LabSOC` no se puede iniciar ninguna conexión hacia las máquinas virtuales. La única excepción es el reenvío de puertos del dashboard.
- El reenvío está asociado a `127.0.0.1`, de modo que el dashboard solo es accesible **desde el propio host**, no desde otros dispositivos de la red doméstica.

## 4. Máquinas virtuales

| Máquina | Sistema operativo | Rol | RAM | vCPU | Disco | IP |
|---|---|---|---|---|---|---|
| `ubuntu-wazuh` | Ubuntu Server 24.04.5 LTS | SIEM (Wazuh all-in-one) | 8 GB | 4 | 60 GB | 10.10.10.3 (reserva DHCP) |
| `win11-victima` | Windows 11 Enterprise Evaluation (25H2) | Endpoint monitoreado / víctima | 6 GB | 2 | 60 GB | 10.10.10.4 (reserva DHCP) |
| `kali` | Kali Linux 2025.4 | Atacante | 2 GB | 2 | 80 GB | Dinámica (DHCP) |

## 5. Componentes de seguridad

| Componente | Versión | Ubicación | Función |
|---|---|---|---|
| Wazuh indexer | 4.14.11 | ubuntu-wazuh | Almacena e indexa alertas y eventos |
| Wazuh server (manager) | 4.14.11 | ubuntu-wazuh | Recibe eventos de los agentes, aplica reglas y genera alertas |
| Wazuh dashboard | 4.14.11 | ubuntu-wazuh | Interfaz web de análisis |
| Wazuh agent | 4.14.11 | win11-victima | Recolecta eventos del endpoint y los envía al manager |
| Sysmon | 15.30 (Sysinternals) | win11-victima | Telemetría detallada de procesos, red, archivos y registro |
| Configuración de Sysmon | [SwiftOnSecurity sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config), descargada el 2026-12-14 | win11-victima | Define qué eventos se registran y cuáles se filtran |

**Integridad de la configuración de Sysmon** (`sysmonconfig.xml`, SHA-256):

```
055FEBC600E6D7448CDF3812307275912927A62B1F94D0D933B64B294BC87162
```

La configuración se descarga de la rama principal del repositorio de SwiftOnSecurity, que puede cambiar con el tiempo. Para reproducir exactamente este entorno, verificar el hash con `Get-FileHash sysmonconfig.xml` y comparar.

## 6. Despliegue paso a paso

### 6.1 Red

1. VirtualBox → **Archivo → Herramientas → Administrador de red → Redes NAT → Crear**.
2. Nombre `LabSOC`, prefijo `10.10.10.0/24`, DHCP habilitado.
3. En la pestaña **Reenvío de puertos**, agregar la regla `wazuh-web` (TCP, `127.0.0.1:8443` → `10.10.10.3:443`).
4. Cada máquina virtual usa un único adaptador conectado a **Red NAT → LabSOC**.
5. Reservar las direcciones del servidor y del endpoint en el DHCP de `LabSOC`, para que no cambien entre reinicios (desde el host, con las máquinas apagadas):
   ```
   cd "C:\Program Files\Oracle\VirtualBox"
   VBoxManage dhcpserver modify --network=LabSOC --vm=ubuntu-wazuh --nic=1 --fixed-address=10.10.10.3
   VBoxManage dhcpserver modify --network=LabSOC --vm=win11-victima --nic=1 --fixed-address=10.10.10.4
   ```
   La reserva asocia la dirección MAC de cada máquina a una IP fija. Se eligió en lugar de una IP estática configurada dentro de cada sistema porque las direcciones `.3` y `.4` forman parte del rango que reparte el DHCP: con una IP estática, el DHCP no sabría que están ocupadas y podría asignarlas a otra máquina (conflicto de IP).

   Verificación: `VBoxManage list dhcpservers` debe mostrar ambas reservas (*Fixed Address*), asociadas a las MAC que informa `VBoxManage showvminfo <máquina> | findstr MAC`.

### 6.2 Servidor Wazuh (`ubuntu-wazuh`)

1. Instalar Ubuntu Server 24.04 LTS con el disco completo **sin LVM** (con LVM, el instalador asigna por defecto solo una parte del disco) y con OpenSSH Server.
2. Actualizar el sistema:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
3. Instalar Wazuh en modo *all-in-one* con el asistente oficial:
   ```bash
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```
4. Al finalizar, el asistente muestra la contraseña del usuario `admin` del dashboard. También puede recuperarse con:
   ```bash
   sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
   ```
   > ⚠️ `wazuh-install-files.tar` contiene las credenciales de todos los usuarios internos de Wazuh y los certificados del clúster. Debe resguardarse fuera del servidor o eliminarse después de usarlo, y nunca publicarse. Para cambiar la contraseña de `admin` se usa la herramienta oficial `wazuh-passwords-tool.sh`.

### 6.3 Endpoint víctima (`win11-victima`)

1. Crear la máquina con EFI, TPM 2.0 y Secure Boot (requisitos de Windows 11) e instalar Windows 11 Enterprise Evaluation.
2. Crear una **cuenta local** (*Sign-in options → Domain join instead*), como ocurriría en un equipo que luego se uniría a un dominio corporativo.
3. Desactivar las opciones de telemetría y publicidad en la configuración inicial, para reducir el ruido en los registros.
4. Instalar Sysmon con la configuración de SwiftOnSecurity (PowerShell como administrador):
   ```powershell
   mkdir C:\Tools\Sysmon
   cd C:\Tools\Sysmon
   Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
   Expand-Archive Sysmon.zip -DestinationPath .
   Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig.xml
   .\Sysmon64.exe -accepteula -i sysmonconfig.xml
   ```
5. Instalar el agente de Wazuh con el comando que genera el dashboard (**Agents management → Deploy new agent**, paquete Windows MSI, servidor `10.10.10.3`):
   ```powershell
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='10.10.10.3' WAZUH_AGENT_NAME='win11-victima'
   NET START WazuhSvc
   ```
6. Indicar al agente que lea el canal de Sysmon, agregando este bloque antes de `</ossec_config>` en `C:\Program Files (x86)\ossec-agent\ossec.conf`:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```
   Y reiniciar el agente:
   ```powershell
   Restart-Service WazuhSvc
   ```

### 6.4 Atacante (`kali`)

Imagen oficial de Kali Linux para VirtualBox, conectada a `LabSOC`. No tiene agente de Wazuh: representa a un actor externo.

## 7. Verificación

| Qué se verifica | Cómo | Resultado esperado |
|---|---|---|
| Sysmon en ejecución | `Get-Service Sysmon64` | `Running` |
| Sysmon registrando eventos | Visor de eventos → *Applications and Services Logs → Microsoft → Windows → Sysmon → Operational* | Eventos con ID 1, 3, 11, etc. |
| Conexión agente → manager (lado víctima) | `netstat -ano \| findstr 1514` | `10.10.10.4:<puerto efímero> → 10.10.10.3:1514 ESTABLISHED` |
| Proceso dueño de la conexión | `tasklist /FI "PID eq <PID>"` | `wazuh-agent.exe` |
| Manager escuchando (lado servidor) | `sudo ss -tlnp \| grep 1514` | `0.0.0.0:1514` en estado LISTEN |
| Agente leyendo Sysmon | `Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "Sysmon"` | `Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'` |
| Agente registrado | Dashboard → Endpoints | `win11-victima` · `10.10.10.4` · **active** |

## 8. Puntos de restauración (snapshots)

| Máquina | Snapshot | Estado que guarda |
|---|---|---|
| ubuntu-wazuh | `ubuntu limpio` | Ubuntu instalado y actualizado, sin Wazuh |
| ubuntu-wazuh | `wazuh instalado` | Wazuh all-in-one funcionando |
| ubuntu-wazuh | `wazuh + agente on` | Con el agente de la víctima registrado |
| win11-victima | `windows limpio` | Windows instalado, sin herramientas |
| win11-victima | `sysmon instalado` | Con Sysmon |
| win11-victima | `sysmon + agente on` | Con Sysmon y el agente reportando |

Después de cada ejercicio de ataque, la víctima se restaura a su último snapshot limpio, para empezar el siguiente ejercicio desde un estado conocido.

## 9. Decisiones de diseño

| Decisión | Motivo |
|---|---|
| Ubuntu 24.04 LTS en lugar de 26.04 | La versión estable de Wazuh (4.x) soporta oficialmente hasta Ubuntu 24.04 en sus componentes centrales. |
| Disco sin LVM | Con LVM, el instalador asigna por defecto solo una parte del disco, y Wazuh necesita espacio para almacenar alertas. |
| Red NAT en lugar de adaptador puente | Con el adaptador puente, las máquinas (incluido el atacante) quedarían dentro de la red doméstica. |
| Dashboard publicado solo en `127.0.0.1` | Evitar exponer la consola del SIEM a otros dispositivos de la red doméstica (principio de mínima exposición). |
| Windows 11 Enterprise con cuenta local | Representa un equipo corporativo típico; la cuenta local reemplaza a la de dominio hasta incorporar Active Directory. |
| Sistemas actuales en lugar de máquinas deliberadamente vulnerables (como Metasploitable 2) | Practicar sobre el tipo de sistemas que realmente se monitorean en un SOC. |

## 10. Problemas encontrados y cómo se resolvieron

| Problema | Causa | Solución |
|---|---|---|
| El atacante quedaba en la red doméstica | Kali tenía el adaptador en modo puente | Moverlo a la Red NAT `LabSOC` |
| No se podía escribir `&` en Ubuntu | Distribución de teclado incorrecta | `sudo dpkg-reconfigure keyboard-configuration` (Spanish, Latin American) |
| La actualización de la configuración inicial de Windows quedaba detenida | Descarga muy lenta de actualizaciones durante la configuración inicial | Elegir *Update later* y actualizar después, desde Windows Update |
| La descarga de Sysmon devolvía `BlobNotFound` | La URL estaba escrita con minúscula (`sysmon.zip`); la ruta de un archivo en una URL distingue mayúsculas | Usar `Sysmon.zip` |
| No se podía iniciar sesión en el dashboard | Error al tipear la contraseña aleatoria generada por el instalador | Restablecerla con la herramienta oficial `wazuh-passwords-tool.sh` |

## 11. Reglas de uso seguro

- Los ataques se dirigen **solo** a direcciones de `10.10.10.0/24`. Nunca a la red doméstica ni a sistemas de terceros.
- No se ejecuta malware real en `LabSOC`. Si se analizara malware, se haría en una red interna de VirtualBox sin salida a internet.
- El firewall del host permanece activo.
- Las credenciales del laboratorio no se publican en este repositorio.

## 12. Próximos pasos

- [x] Fijar las IP del servidor y del endpoint (reserva DHCP).
- [ ] Primer ejercicio: reconocimiento con Nmap desde Kali.
- [ ] Segundo ejercicio: fuerza bruta de inicio de sesión y detección de eventos 4625 en Wazuh.
- [ ] Ampliar el entorno con Windows Server y Active Directory.
