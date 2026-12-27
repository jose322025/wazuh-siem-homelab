# Gestión de Vulnerabilidades y Hardening: Adobe Acrobat

* **Fecha:** 27 de diciembre de 2026
* **Endpoint:** `PC-Windows-Ismael` (ID: `001` | IP: `192.168.1.17`)
* **Software:** Adobe Acrobat (*End-of-Life* / sin soporte de parches)
* **Origen del hallazgo:** Módulo *Vulnerability Detection* de Wazuh SIEM
* **Clasificación de riesgo:** **Riesgo Aceptado con Controles Compensatorios**

---

## 1. Contexto y Hallazgo

El módulo *Vulnerability Detection* de Wazuh identificó múltiples vulnerabilidades (CVEs) de severidad alta asociadas a la versión instalada de **Adobe Acrobat** en `PC-Windows-Ismael`.

## 2. Evaluación y Decisión de Negocio

* **Restricción técnica / presupuestaria:** La versión instalada se encuentra en fin de vida útil (*End-of-Life*) y no recibe actualizaciones de seguridad sin adquirir una nueva licencia comercial.
* **Necesidad operativa:** Se requiere conservar la aplicación instalada para la edición puntual de documentos PDF.
* **Decisión:** En lugar de desinstalar la herramienta o dejarla sin mitigación, se documenta formalmente la **aceptación del riesgo** aplicando **controles compensatorios** (hardening de la aplicación y política de uso restringido) para reducir al mínimo la superficie de ataque.

## 3. Controles Compensatorios Aplicados

1. **Activación de Vista Protegida (Sandbox):**
   * Ruta: *Preferencias → Seguridad (mejorada) → Protecciones de la zona de pruebas*.
   * Cambio: De *Desactivado* a **"Todos los archivos"**.
2. **Confirmación de Seguridad Mejorada:**
   * Ruta: *Preferencias → Seguridad (mejorada)*.
   * Estado: Casilla **"Activar seguridad mejorada"** confirmada como activa.
3. **Desactivación de JavaScript:**
   * Ruta: *Preferencias → JavaScript*.
   * Cambio: Desmarcar **"Activar Acrobat JavaScript"** para bloquear la ejecución de scripts embebidos en archivos PDF maliciosos.
4. **Política de uso restringido:**
   * Utilizar Adobe Acrobat **únicamente** para editar archivos PDF de origen confiable.
   * Abrir cualquier PDF descargado de internet o recibido por correo electrónico mediante navegadores modernos con sandbox y parches activos (**Microsoft Edge** o **Google Chrome**).

![Hardening de Adobe Acrobat](../assets/03-adobe-hardening.png)

## 4. Seguimiento

* Mantener el monitoreo continuo de alertas y eventos en Wazuh sobre `PC-Windows-Ismael`.
* Reevaluar la decisión en caso de adquirir una licencia vigente o adoptar una alternativa de edición PDF con soporte activo.
