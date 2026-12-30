# Integración Agentless con Wazuh SIEM: Syslog desde Ubuntu Server y Detección SSH

Este laboratorio documenta la integración de un servidor **Ubuntu (`ubuservb`)** hacia **Wazuh SIEM (Docker)** mediante **Syslog (`514/udp`)** sin instalar un agente de Wazuh, junto con la simulación y detección de intentos de inicio de sesión SSH con un usuario inexistente.

---

## 🏗️ Arquitectura del Laboratorio

| Componente | Hostname / Contenedor | IP / Puerto | Rol |
| :--- | :--- | :--- | :--- |
| **SIEM Server** | `ubuntuserver` (`single-node-wazuh.manager-1`) | `192.168.1.6` (`514/udp`) | Wazuh Manager 4.11.2 en Docker recibiendo logs vía Syslog |
| **Endpoint Linux (Agentless)** | `ubuservb` (VirtualBox - modo puente) | `192.168.1.18` | Ubuntu Server 26.04.1 LTS reenviando logs con `rsyslog` |

---

## ⚙️ Configuración Aplicada

### 1. Reenvío de Syslog en `ubuservb` (`192.168.1.18`)
Se creó una regla en `rsyslog` para enviar todos los registros del sistema al puerto `514/udp` del servidor Wazuh:

```bash
echo "*.* @192.168.1.6:514" | sudo tee /etc/rsyslog.d/50-wazuh.conf
sudo systemctl restart rsyslog
sudo systemctl status rsyslog --no-pager
