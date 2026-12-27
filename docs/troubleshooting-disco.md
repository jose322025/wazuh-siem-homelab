# Reporte Técnico: Saturación de Disco en Wazuh SIEM (Docker / LVM)

* **Fecha:** 27 de diciembre de 2026
* **Entorno:** Ubuntu Server + Docker (`single-node`)
* **Servicio afectado:** `single-node-wazuh.manager-1` y Wazuh Dashboard
* **Estado:** Resuelto

---

## 1. Síntomas

* El Dashboard de Wazuh mostraba el error `timeout of 20000ms exceeded`.
* Al intentar reiniciar los contenedores de Docker, el sistema arrojaba el error `no space left on device`.

## 2. Diagnóstico

1. **Verificación de volúmenes de Docker:**
   ```bash
   sudo bash -c "du -sh /var/lib/docker/volumes/* | sort -h"
   ```
   Se identificó que el volumen `single-node_wazuh_queue` consumía **41 GB** de espacio.

2. **Inspección de la causa raíz:**
   Dentro de `single-node_wazuh_queue/_data/vd_updater/tmp/` se habían acumulado **36 GB en archivos temporales** del actualizador de vulnerabilidades (*Vulnerability Detection*), mientras que la base de datos `rocksdb` únicamente ocupaba `4.3 MB`.

3. **Revisión de almacenamiento LVM:**
   ```bash
   lsblk
   sudo vgs
   ```
   El volumen lógico `/dev/mapper/ubuntu--vg-ubuntu--lv` estaba limitado a **54.9 GB** (al **100%** de su capacidad), pero el grupo de volúmenes `ubuntu-vg` contaba con **54.89 GB sin asignar (`VFree`)** en el disco físico (`sda3`).

![Diagnóstico de disco y LVM](../assets/01-disco-lleno.png)

## 3. Resolución Aplicada

### Paso 1: Expansión en caliente del volumen LVM y sistema de archivos
Debido a que el disco estaba al 100%, se utilizó `--autobackup n` para expandir la partición y el sistema `ext4` de ~54 GB a ~109 GB sin bloquear la operación por falta de espacio para respaldos de metadatos:

```bash
sudo lvextend --autobackup n -l +100%FREE -r /dev/mapper/ubuntu--vg-ubuntu--lv
```

### Paso 2: Purga segura de archivos temporales
Se detuvo temporalmente el manager de Wazuh, se limpió únicamente el contenido temporal de `vd_updater/tmp/` (sin tocar la base de datos ni los índices) y se reinició el contenedor:

```bash
docker stop single-node-wazuh.manager-1
sudo bash -c "rm -rf /var/lib/docker/volumes/single-node_wazuh_queue/_data/vd_updater/tmp/*"
docker start single-node-wazuh.manager-1
```

### Paso 3: Verificación final
```bash
df -h /
```

![Espacio recuperado al 18%](../assets/02-disco-resuelto-18.png)

## 4. Resultado

| Métrica | Antes | Después |
| :--- | :--- | :--- |
| **Capacidad total de `/`** | 54 GB | 108 GB |
| **Espacio usado** | 54 GB (100%) | 18 GB (18%) |
| **Espacio disponible** | 0 GB | 85 GB |
| **Pérdida de datos / agentes** | — | Ninguna |

## 5. Recomendaciones Preventivas

* Monitorear periódicamente el tamaño de `single-node_wazuh_queue/_data/vd_updater/tmp/` y configurar una alerta de uso de disco en Wazuh cuando supere el 80%.
* Validar la conectividad y estabilidad de descarga del módulo *Vulnerability Detection* para evitar que vuelva a dejar temporales incompletos.
