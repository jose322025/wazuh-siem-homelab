# Laboratorio de Ciberseguridad: Despliegue de Wazuh SIEM y Detección de Intrusiones

## 1. Resumen del Proyecto (Overview)

Este proyecto documenta el despliegue y configuración de un **SIEM (Security Information and Event Management) / XDR** de código abierto utilizando **Wazuh** sobre **Docker**. El objetivo principal es centralizar la recolección de registros (logs), monitorear endpoints en tiempo real y detectar intentos de acceso no autorizados mediante el análisis de alertas de seguridad.

## 2. Arquitectura del Laboratorio

El entorno se construyó utilizando una arquitectura de red local compuesta por los siguientes nodos:

* **Servidor de Monitoreo (Ubuntu Server - `192.168.1.6`):**
  * Motor de contenedores **Docker**.
  * **Stack de Wazuh** (Manager, Indexer y Dashboard).
  * **AdGuard Home** para la gestión y filtrado de DNS en la red.
* **Endpoint Monitoreado (Windows 11 - `192.168.1.17`):**
  * **Agente de Wazuh** instalado y reportando eventos de seguridad del sistema en tiempo real.

## 3. Notas de Configuración y Optimización de Recursos

Debido a que el servidor principal opera en una laptop con **4 GB de RAM**, se aplicaron ajustes específicos en la configuración de la Máquina Virtual de Java (JVM) para evitar errores de falta de memoria (*Out Of Memory*) y garantizar la estabilidad del sistema:

* Se limitó la memoria directa del **Wazuh Indexer** añadiendo el parámetro `-XX:MaxDirectMemorySize=512m` en las opciones de arranque.

## 4. Análisis del Incidente (Evidencia Forense)

Para validar el correcto funcionamiento de las reglas de detección y la comunicación entre el agente y el SIEM, se realizó una prueba controlada de acceso no autorizado.

### Escenario de Prueba

* **Acción:** Se ejecutaron 4 intentos fallidos consecutivos de inicio de sesión en el equipo Windows 11.
* **Objetivo:** Simular un ataque básico de fuerza bruta o adivinación de contraseñas y verificar su registro en el panel de Wazuh.

### Detección en Wazuh

El SIEM correlacionó los eventos de Windows y disparó de forma inmediata la alerta correspondiente:

* **ID de Regla:** `60122`
* **Nivel de Alerta:** Nivel 5
* **Descripción:** *Logon Failure - Unknown user or bad password*
* **Event ID de Windows:** `4625` (Error al iniciar sesión en una cuenta)

### Archivos de Evidencia

En este repositorio se adjunta el registro detallado del evento (formato `.json` / `.csv`), donde es posible auditar los metadatos técnicos completos:

* `agent.name` y `agent.ip`: Identificación del equipo origen.
* `data.win.system.eventID`: Confirmación del evento `4625`.
* `data.win.eventdata.ipAddress`: Dirección IP asociada al intento de conexión.

---

*Proyecto desarrollado como práctica de monitoreo de seguridad, gestión de SIEM y análisis forense básico.*