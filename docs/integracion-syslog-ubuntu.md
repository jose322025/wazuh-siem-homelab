# Wazuh SIEM Home Lab

Repositorio de documentación de prácticas de ciberseguridad defensiva utilizando **Wazuh SIEM (Docker)** en un entorno de laboratorio local.

## 1. Integración Agentless: Syslog desde Ubuntu Server (`ubuservb`) y Detección SSH

Este laboratorio documenta la integración de un servidor **Ubuntu (`ubuservb`)** hacia **Wazuh SIEM (Docker)** mediante **Syslog (`514/udp`)** sin instalar un agente de Wazuh, junto con la simulación y detección de intentos de inicio de sesión SSH con un usuario inexistente.

### Arquitectura del Laboratorio

| Componente | Hostname / Contenedor | IP / Puerto | Rol |
| :--- | :--- | :--- | :--- |
| **SIEM Server** | `ubuntuserver` (`single-node-wazuh.manager-1`) | `192.168.1.6` (`514/udp`) | Wazuh Manager 4.11.2 en Docker recibiendo logs vía Syslog |
| **Endpoint Linux (Agentless)** | `ubuservb` (VirtualBox - modo puente) | `192.168.1.18` | Ubuntu Server 26.04.1 LTS reenviando logs con `rsyslog` |

### Configuración Aplicada

1. **Reenvío de Syslog en `ubuservb` (`192.168.1.18`):**
   Se creó una regla en `rsyslog` para enviar todos los registros del sistema al puerto `514/udp` del servidor Wazuh:
   `echo "*.* @192.168.1.6:514" | sudo tee /etc/rsyslog.d/50-wazuh.conf`
   `sudo systemctl restart rsyslog`
   `sudo systemctl status rsyslog --no-pager`

2. **Recepción de Syslog en Wazuh Manager (`192.168.1.6`):**
   Dado que la imagen oficial de Docker `wazuh/wazuh-manager:4.11.2` ya expone el puerto `514/udp`, se extrajo `/var/ossec/etc/ossec.conf` para agregar el bloque `<remote>` justo antes de `</ossec_config>`:
   `<remote><connection>syslog</connection><port>514</port><protocol>udp</protocol><allowed-ips>192.168.1.0/24</allowed-ips><local_ip>0.0.0.0</local_ip></remote>`

   Después se devolvió el archivo al contenedor, se ajustó el propietario y se reinició el servicio:
   `sudo docker cp /home/ismael/ossec.conf single-node-wazuh.manager-1:/var/ossec/etc/ossec.conf`
   `sudo docker exec single-node-wazuh.manager-1 chown root:wazuh /var/ossec/etc/ossec.conf`
   `sudo docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control restart`

### Simulación de Intento de Acceso SSH

Desde `ubuservb` (`192.168.1.18`) se generaron múltiples intentos fallidos de autenticación SSH utilizando el usuario inexistente `atacante_lab`:
`for i in {1..6}; do ssh -o BatchMode=yes -o ConnectTimeout=2 -o StrictHostKeyChecking=no atacante_lab@localhost 2>/dev/null; done`

### Detección y Evidencia en Wazuh Dashboard

En **Threat Hunting → Events**, filtrando con la consulta `predecoder.hostname: ubuservb AND rule.groups: sshd`, se registraron **19 eventos** correspondientes a la alerta nativa de Wazuh:
* **Regla:** `5710` — *sshd: Attempt to login using a non-existent user*
* **Nivel de severidad:** `5`
* **Origen del log:** `192.168.1.18` (`ubuservb`) vía `wazuh.manager`

1. **Tabla de alertas generadas (Regla `5710`):**
   ![Alertas SSH 5710 en Wazuh Dashboard](docs/images/01-syslog-ssh-5710-events.png)

2. **Detalle del evento (`Document Details`):**
   ![Detalle de evento SSH 5710 en Wazuh](docs/images/02-syslog-ssh-5710-details.png)

### Aprendizajes Clave
* Configuración de recolección de logs **sin agente (agentless)** mediante `rsyslog` y Syslog UDP/514 hacia Wazuh en Docker.
* Administración de `ossec.conf` en contenedores minimalistas de Wazuh usando `docker cp` y ajuste de permisos (`root:wazuh`).
* Validación de alertas en tiempo real en el Dashboard de Wazuh mediante simulación controlada de intentos de intrusión SSH.
