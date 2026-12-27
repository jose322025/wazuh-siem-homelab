# wazuh-siem-homelab
Despliegue de Wazuh SIEM sobre Docker para monitoreo y detección de intentos de fuerza bruta en Windows 11

## 🔍 Análisis del Incidente (Evidencia Forense)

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
El archivo JSON completo de este evento se encuentra disponible en este repositorio (ejemplo: `evento_4625.json`), confirmando tanto la estructura del log de Windows como las 4 ejecuciones de la regla (`"firedtimes": 4`).
