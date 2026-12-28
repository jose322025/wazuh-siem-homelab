# wazuh-siem-homelab

Despliegue de **Wazuh SIEM** sobre **Docker** (Ubuntu Server) para monitoreo de seguridad, detección de intentos de fuerza bruta en **Windows 11**, gestión de vulnerabilidades, hardening de endpoints y mantenimiento de infraestructura.

---

## 🏗️ Arquitectura del Laboratorio

* **SIEM / Manager:** Wazuh (Single-Node) desplegado en contenedores Docker sobre **Ubuntu Server**.
* **Endpoint Monitoreado:** `PC-Windows-Ismael` (ID: `001` | IP: `192.168.1.17`) con Windows 11 y agente Wazuh activo.
* **Canales y Módulos Activos:** `EventChannel` (Security), *Vulnerability Detection* y *Security Configuration Assessment (SCA)*.

---

## 📁 Estructura del Repositorio

```text
```text
wazuh-siem-homelab/
├── assets/
│   ├── 01-disco-lleno.png
│   ├── 02-disco-resuelto-18.png
│   ├── 03-adobe-hardening.png
│   ├── 04-sca-antes-25.png
│   └── 05-sca-despues-26.png
├── docs/
│   ├── troubleshooting-disco.md
│   ├── hardening-adobe-acrobat.md
│   └── sca-cis-windows11.md
├── documentación-del-laboratorio-wazuh-siem.md
├── evento_4625.json
└── README.md
```
## 🔍 1. Análisis del Incidente: Fuerza Bruta en Windows 11

Para validar la capacidad de detección del SIEM, se simularon **4 intentos fallidos de inicio de sesión** en el agente de Windows 11. Wazuh recolectó los registros a través del canal `EventChannel` y disparó la alerta de seguridad correspondiente.

### Resumen de la Alerta

| Campo | Valor |
| :--- | :--- |
| **Timestamp (UTC)** | `2026-12-27T05:22:38.706Z` |
| **Agente** | `PC-Windows-Ismael` (ID: `001`) |
| **IP del Agente** | `192.168.1.17` |
| **Regla de Wazuh** | `60122` - *Logon Failure - Unknown user or bad password* |
| **Nivel de Severidad** | `5` (`AUDIT_FAILURE`) |
| **Repeticiones (`firedtimes`)** | `4` |
| **Windows Event ID** | `4625` (Canal: `Security`) |
| **Tipo de Logon** | `2` (Interactivo) |
| **IP de Origen** | `127.0.0.1` |
| **Proceso Involucrado** | `C:\Windows\System32\svchost.exe` (`User32`) |
| **Estado / Subestado** | `0xc000006d` / `0xc0000380` |

### Mapeo de Cumplimiento y Marcos de Referencia
La regla `60122` asocia automáticamente el evento con los siguientes controles de seguridad:
* **MITRE ATT&CK:** `T1531` - *Account Access Removal* (Táctica: *Impact*)
* **NIST 800-53:** `AU.14`, `AC.7`
* **PCI-DSS:** `10.2.4`, `10.2.5`
* **HIPAA:** `164.312.b`
* **GDPR:** `IV_35.7.d`, `IV_32.2`
* **TSC:** `CC6.1`, `CC6.8`, `CC7.2`, `CC7.3`
* **GPG13:** `7.1`

### Evidencia en Crudo (JSON)
El archivo JSON completo de este evento se encuentra disponible en este repositorio (`evento_4625.json`), confirmando tanto la estructura del log de Windows como las 4 ejecuciones de la regla (`"firedtimes": 4`).

---

## 🛠️ 2. Mantenimiento de Infraestructura: Saturación de Disco en Docker

* **Síntoma:** Error `timeout of 20000ms exceeded` en el Dashboard de Wazuh y fallo al reiniciar contenedores (`no space left on device`).
* **Diagnóstico:**
  * El volumen lógico LVM (`/dev/mapper/ubuntu--vg-ubuntu--lv`) estaba limitado a **54 GB** y alcanzó el **100%** de uso, dejando **54.89 GB sin asignar** (`VFree`) en el disco físico (`ubuntu-vg`).
  * La causa raíz fue la acumulación de **36 GB de archivos temporales** en `single-node_wazuh_queue/_data/vd_updater/tmp/` (mientras `rocksdb` solo ocupaba `4.3 MB`).
* **Acciones realizadas:**
  1. Expansión en caliente de la partición LVM y del sistema de archivos `ext4` de ~54 GB a ~109 GB sin respaldo automático (debido al disco al 100%):
     ```bash
     sudo lvextend --autobackup n -l +100%FREE -r /dev/mapper/ubuntu--vg-ubuntu--lv
     ```
  2. Detención temporal de `single-node-wazuh.manager-1`, purga segura del contenido de `vd_updater/tmp/` y reinicio de servicios:
     ```bash
     docker stop single-node-wazuh.manager-1
     sudo bash -c "rm -rf /var/lib/docker/volumes/single-node_wazuh_queue/_data/vd_updater/tmp/*"
     docker start single-node-wazuh.manager-1
     ```
* **Resultado:** Uso de disco reducido del **100% (54/54 GB)** al **18% (18/108 GB)**, liberando **85 GB disponibles** sin pérdida de agentes ni alertas.

| Antes (100% lleno) | Después (18% usado) |
| :---: | :---: |
| ![Antes](assets/01-disco-lleno.png) | ![Después](assets/02-disco-resuelto-18.png) |

---

## 🛡️ 3. Gestión de Vulnerabilidades y Hardening: Adobe Acrobat

* **Hallazgo:** El módulo *Vulnerability Detection* de Wazuh reportó múltiples CVEs de severidad alta en **Adobe Acrobat** instalado en `PC-Windows-Ismael`.
* **Restricción:** La versión instalada no cuenta con actualizaciones de seguridad disponibles sin adquirir una nueva licencia comercial (*End-of-Life*), y se requiere conservar la herramienta para edición de documentos PDF.
* **Decisión (Gestión de Riesgo):** Clasificado como **Riesgo Aceptado con Controles Compensatorios**.
* **Medidas de Hardening aplicadas:**
  * **Vista protegida (Sandbox):** Cambiada de *Desactivado* a **"Todos los archivos"** (*Preferencias → Seguridad (mejorada)*).
  * **Seguridad mejorada:** Confirmada como activa.
  * **JavaScript:** Desactivado (*Preferencias → JavaScript → Desmarcar "Activar Acrobat JavaScript"*).
  * **Política de uso:** Restringir Adobe Acrobat exclusivamente a la edición de archivos confiables; abrir cualquier PDF de origen externo en navegadores con sandbox actualizado (Microsoft Edge / Google Chrome).
![Hardening de Adobe Acrobat](assets/03-adobe-hardening.png)
---
## 🛡️ Evaluación de Cumplimiento (SCA) — CIS Windows 11

Se evaluó el endpoint **`PC-Windows-Ismael`** con la política **`CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0`** en el módulo *Security Configuration Assessment (SCA)* de Wazuh.

| Métrica | Línea Base (Antes) | Después de Remediación | Cambio |
| :--- | :---: | :---: | :---: |
| **Passed** | `121` | **`126`** | **+5 controles** |
| **Failed** | `357` | **`352`** | **-5 controles** |
| **Not applicable** | `4` | `4` | — |
| **Score** | `25%` | **`26%`** | **+1%** |

* **Controles remediados y aprobados en Wazuh (Registro de Windows):** `26004` (*Relax minimum password length limits*), `26013` (*Force audit policy subcategory settings*), `26015` (*Prevent users from installing printer drivers*), `26024` (*Machine account lockout threshold*) y `26025` (*Machine inactivity limit*).
* **Hallazgo documentado:** Los controles de `net.exe accounts` (`26000–26003`, `26005–26007`) y `Invitado` (`26009`) fueron aplicados y verificados localmente, pero Wazuh los reporta como *Failed* debido a un **falso positivo por localización** (la política oficial evalúa salidas en inglés en un Windows 11 en español).

📄 **Reporte completo:** [docs/sca-cis-windows11.md](docs/sca-cis-windows11.md)

| Antes (`25%`) | Después (`26%`) |
| :---: | :---: |
| ![SCA Antes 25%](assets/04-sca-antes-25.png) | ![SCA Después 26%](assets/05-sca-despues-26.png) |

## 📚 Documentación Técnica

* [Troubleshooting: Saturación de disco en Wazuh (Docker / LVM)](docs/troubleshooting-disco.md)
* [Gestión de vulnerabilidades y hardening: Adobe Acrobat](docs/hardening-adobe-acrobat.md)
* [Evaluación SCA y remediación CIS Benchmark: Windows 11](docs/sca-cis-windows11.md)
* [Evidencia JSON de alerta de fuerza bruta (Event ID 4625)](evento_4625.json)



