# Proyecto SysOps: Infraestructura y Resiliencia

## Índice

- [1. Introducción y entorno de trabajo](#1-introducción-y-entorno-de-trabajo)
- [2. Fase 1: Preparación del almacenamiento y optimización](#2-fase-1-preparación-del-almacenamiento-y-optimización)
  - [2.1 Inicialización y particionado](#21-inicialización-y-particionado)
  - [2.2 Montaje permanente](#22-montaje-permanente)
  - [2.3 Mantenimiento SSD (TRIM)](#23-mantenimiento-ssd-trim)
  - [2.4 Diagnóstico y simulación de alerta](#24-diagnóstico-y-simulación-de-alerta)
- [3. Fase 2: Auditoría, limpieza e instalación de software](#3-fase-2-auditoría-limpieza-e-instalación-de-software)
  - [3.1 Auditoría inicial](#31-auditoría-inicial)
  - [3.2 Saneamiento](#32-saneamiento)
  - [3.3 Instalación del stack](#33-instalación-del-stack)
  - [3.4 Verificación de logs](#34-verificación-de-logs)
- [4. Fase 3: Automatización y estrategia de backup inmutable](#4-fase-3-automatización-y-estrategia-de-backup-inmutable)
  - [4.1 Script de backup](#41-script-de-backup)
  - [4.2 Automatización con cron](#42-automatización-con-cron)
  - [4.3 Escalado a la regla 3-2-1-1-0 contra ransomware](#43-escalado-a-la-regla-3-2-1-1-0-contra-ransomware)
- [5. Fase 4: Hibridación cloud](#5-fase-4-hibridación-cloud)
  - [5.1 Estudio técnico: nube frente a almacenamiento local](#51-estudio-técnico-nube-frente-a-almacenamiento-local)
- [6. Entregables y conclusión](#6-entregables-y-conclusión)

## 1. Introducción y entorno de trabajo

En este proyecto he preparado el entorno de un servidor web de producción para una startup: almacenamiento dedicado, auditoría y limpieza del sistema, instalación del stack web y copias de seguridad automáticas con una copia en una nube. El enunciado plantea el trabajo en equipos de tres, pero yo lo he realizado de forma individual, así que he completado todas las fases.

| Elemento | Configuración |
| --- | --- |
| Hipervisor | Oracle VirtualBox |
| Sistema operativo | Ubuntu Server 26.10, kernel 7.3.0-15-generic |
| Servidor / usuario | sysops / ersosio |
| CPU y memoria | 2 procesadores, 2048 MB de RAM |
| Disco del sistema | 25 GB, VDI dinámico (sda) |
| Discos adicionales | 2 × 5 GB, VDI dinámicos (sdb y sdc), marcados como SSD |
| Red | NAT con reenvío de puertos 2222 → 22 (SSH) y 9001 → 9001 (consola de MinIO) |

Primero instalé Ubuntu Server con un solo disco y después añadí los dos discos de 5 GB, para no correr el riesgo de instalar el sistema en el disco equivocado.

En VirtualBox marqué los dos discos nuevos como “Unidad de estado sólido”. Esa opción solo hace que el sistema los vea como SSD, pero para que acepten órdenes TRIM también hay que activar *discard*, que no aparece en la interfaz gráfica. Por eso lo activé desde PowerShell con VBoxManage, con la máquina apagada:

```powershell
VBoxManage storageattach "SysOps" --storagectl "SATA" --port 1 --device 0 --type hdd --medium "...\SysOps_1.vdi" --nonrotational on --discard on
VBoxManage storageattach "SysOps" --storagectl "SATA" --port 2 --device 0 --type hdd --medium "...\SysOps_2.vdi" --nonrotational on --discard on
```

También configuré en la red NAT el reenvío del puerto 2222 del equipo anfitrión al puerto 22 de la máquina virtual. Así pude conectarme por SSH desde la terminal de Windows.

![Reenvío de puertos de la red NAT](capturas/01_reenvio_puertos.png)

![Conexión por SSH desde Windows](capturas/02_ssh_windows.png)

## 2. Fase 1: Preparación del almacenamiento y optimización

### 2.1 Inicialización y particionado

Con `lsblk` comprobé que el sistema detectaba los dos discos nuevos: `sda` es el disco del sistema (25 GB, con las particiones `sda1` y `sda2`), y `sdb` y `sdc` son los dos discos de 5 GB, todavía sin particiones.

![lsblk con los dos discos nuevos](capturas/03_lsblk_discos.png)

Antes de particionar comprobé con `lsblk --discard` que los dos discos nuevos admiten TRIM: las columnas DISC-GRAN (512B) y DISC-MAX (2G) tienen valores distintos de 0, gracias a la opción *discard* que activé en VirtualBox.

![lsblk --discard](capturas/04_lsblk_discard.png)

Después creé en cada disco una tabla de particiones GPT con una sola partición que ocupa todo el disco, y la formateé en ext4 con una etiqueta que indica su uso:

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo parted /dev/sdc --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L web /dev/sdb1
sudo mkfs.ext4 -L backups /dev/sdc1
```

![parted print con tabla GPT](capturas/05_parted_gpt.png)

![lsblk -f con las particiones en ext4](capturas/06_lsblk_ext4.png)

> **Justificación**
>
> - **GPT en lugar de MBR:** GPT es el estándar actual. Admite discos de más de 2 TB y más de 4 particiones primarias, y guarda una copia de la tabla de particiones al final del disco, por lo que es más fácil recuperarla si se daña.
> - **ext4:** es el sistema de archivos nativo de Linux, muy estable y con *journaling*, que permite recuperar el sistema de archivos sin corromperse si se corta la luz o la máquina se apaga de golpe. Además es compatible con TRIM.

### 2.2 Montaje permanente

Creé los puntos de montaje, hice una copia de seguridad del fichero `/etc/fstab` y añadí una línea para cada disco. El disco `web` se monta en `/var/www/html`, que es el directorio de despliegue del servidor web, y el disco `backups` en `/backups`, que reservo solo para las copias de seguridad:

```bash
sudo mkdir -p /var/www/html /backups
sudo cp /etc/fstab /etc/fstab.bak
echo "UUID=$(sudo blkid -s UUID -o value /dev/sdb1)  /var/www/html  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
echo "UUID=$(sudo blkid -s UUID -o value /dev/sdc1)  /backups       ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
```

![/etc/fstab con las dos líneas nuevas](capturas/07_fstab.png)

Antes de reiniciar comprobé la sintaxis del fichero con `findmnt --verify`, que devolvió 0 errores (los dos avisos son del fichero de swap de la instalación y de que systemd aún no había recargado el fstab). Después recargué systemd y monté todo lo que hay en el fstab con `mount -a`. En `df -h` se ve `/dev/sdb1` montado en `/var/www/html` y `/dev/sdc1` en `/backups`.

![findmnt --verify y df -h](capturas/08_findmnt_df.png)

> **Justificación**
>
> - **Montaje por UUID:** los nombres `sdb` y `sdc` pueden cambiar si se añaden o quitan discos, pero el UUID de cada partición no cambia, así que el montaje es estable.
> - **Opción nofail:** si algún día falta uno de los discos, la máquina sigue arrancando en lugar de quedarse en modo de emergencia.
> - **Último campo a 2:** el disco se comprueba con fsck al arrancar, después del disco del sistema (que tiene un 1).
> - **Verificar antes de reiniciar:** un error de sintaxis en el fstab puede impedir que el sistema arranque, por eso lo comprobé con `findmnt --verify` y `mount -a` antes del reinicio.

### 2.3 Mantenimiento SSD (TRIM)

Ejecuté TRIM a mano en los dos discos para comprobar que funciona. En cada uno se liberaron 4,8 GB, que es prácticamente todo el disco porque todavía estaba vacío.

![fstrim -v sobre los dos discos](capturas/09_fstrim.png)

Para automatizarlo activé el temporizador de systemd `fstrim.timer`, que ejecuta `fstrim` sobre todos los discos compatibles una vez por semana. En `list-timers` se ve la siguiente ejecución programada.

```bash
sudo systemctl enable --now fstrim.timer
systemctl list-timers fstrim.time
```

![fstrim.timer activo](capturas/10_fstrim_timer.png)

> **Justificación:** cuando se borra un archivo, el SSD no sabe que esos bloques han quedado libres. TRIM se lo indica, para que pueda limpiarlos y no pierda rendimiento al volver a escribir en ellos. He usado la tarea semanal en lugar de la opción `discard` en el fstab porque hacer TRIM de forma continua, cada vez que se borra algo, penaliza el rendimiento del disco. En las máquinas virtuales tiene una ventaja más: el archivo `.vdi` del equipo anfitrión también reduce su tamaño.

### 2.4 Diagnóstico y simulación de alerta

Generé un reporte del estado inicial del almacenamiento con `df`, `lsblk` y `du`, y lo guardé en `reporte_almacenamiento.txt`:

```bash
{
echo "=== REPORTE ALMACENAMIENTO $(date) ==="
df -hT -x tmpfs -x squashfs
echo; lsblk -f
echo; sudo du -sh /var/log /var/www/html /backups /home
echo; sudo du -h --max-depth=1 /var 2>/dev/null | sort -h
} | tee ~/reporte_almacenamiento.txt
```

![Reporte del estado inicial del almacenamiento](capturas/11_reporte_almacenamiento.png)

**Interpretación del reporte:**

- El disco del sistema (`/dev/sda2`, 25 GB) tiene ocupados 5,7 GB (25 %) y quedan 18 GB libres.
- Los dos discos nuevos (`/var/www/html` y `/backups`) están prácticamente vacíos: 1,3 MB usados de 4,9 GB (1 %), que corresponden a las estructuras internas de ext4.
- Dentro de `/var`, que ocupa 495 MB, lo que más espacio ocupa es `/var/lib` (319 MB, donde están las bases de datos de paquetes y los snaps) y `/var/cache` (149 MB, la caché de apt). Los logs (`/var/log`) ocupan 28 MB.

**Simulación de logs al 100 %.** Para no poner en riesgo el sistema real, creé un sistema de archivos de prueba de 50 MB dentro de un fichero, lo monté en `/mnt/logs_test` y lo llené con `dd` hasta que no cabía nada más. `dd` se detiene con el error *No space left on device* y `df` muestra el disco al 100 %.

```bash
sudo fallocate -l 50M /root/logs_test.img
sudo mkfs.ext4 -F /root/logs_test.img
sudo mkdir -p /mnt/logs_test
sudo mount -o loop /root/logs_test.img /mnt/logs_test
sudo dd if=/dev/zero of=/mnt/logs_test/relleno bs=1M
df -h /mnt/logs_test
```

![Simulación del disco lleno al 100 %](capturas/12_simulacion_dd.png)

Al terminar desmonté y borré el disco de prueba:

![Limpieza del disco de prueba](capturas/13_limpiar_logs_test.png)

Qué ocurriría si /var/log se llena al 100 %, en este servidor /var/log está en el disco del sistema. Los servicios no podrían escribir sus logs y nos quedamos sin información para diagnosticar errores. Nginx o una base de datos podrían fallar al escribir y llegar a corromper datos.

## 3. Fase 2: Auditoría, limpieza e instalación de software

### 3.1 Auditoría inicial

Antes de instalar o eliminar nada, exporté al fichero `auditoria_inicial.txt` un inventario del sistema tal como venía de fábrica: versión del sistema, paquetes apt y snap, servicios, servicios habilitados al arranque y puertos en escucha.

```bash
{
echo "===== AUDITORIA INICIAL - $(hostname) - $(date) ====="
echo; echo "### SISTEMA"; lsb_release -a 2>/dev/null; uname -r
echo; echo "### PAQUETES APT"; dpkg -l | grep '^ii'
echo; echo "### PAQUETES SNAP"; snap list
echo; echo "### SERVICIOS"; systemctl list-units --type=service --all --no-pager
echo; echo "### SERVICIOS HABILITADOS AL ARRANQUE"
systemctl list-unit-files --type=service --state=enabled --no-pager
echo; echo "### PUERTOS EN ESCUCHA"; sudo ss -tulpn
} > ~/auditoria_inicial.txt
```

El fichero tiene 1010 líneas divididas en 6 secciones, y el sistema tenía **717 paquetes apt** instalados de inicio.

![Inicio de auditoria_inicial.txt](capturas/14_auditoria_inicial.png)

### 3.2 Saneamiento

Primero busqué paquetes y servicios candidatos a eliminar: `cloud-init`, `apport`, `telnet` y `modemmanager` estaban instalados, y varios servicios de cloud-init y apport estaban habilitados al arranque.

![Paquetes y servicios candidatos a eliminar](capturas/15_candidatos.png)

Elegí eliminar estos dos:

- **cloud-init:** sirve para configurar automáticamente servidores en la nube (AWS, Azure…) durante el primer arranque, tiene 5 servicios que se ejecutan en cada arranque y lo ralentizan.
- **apport:** recoge informes de fallos de los programas y puede enviarlos a Ubuntu. En producción consume recursos y puede sacar del servidor información del sistema.

**Eliminación de cloud-init.** Al ejecutar `sudo apt purge cloud-init`, apt no solo quería eliminar cloud-init, sino también el metapaquete `ubuntu-server-minimal`. Ese paquete no contiene nada por sí mismo, solo agrupa los programas básicos del servidor.

```bash
sudo apt purge cloud-init
sudo apt autoremove --purge -s   # simulación previa
sudo apt autoremove --purge
sudo rm -rf /etc/cloud /var/lib/cloud
```

![Eliminación de cloud-init y simulación del autoremove](capturas/16_purge_cloud_init.png)

**Eliminación de apport.** Al eliminar apport también se eliminó el metapaquete `ubuntu-server`. Antes de aceptar revisé la lista: como paquetes que quedaban sin uso solo aparecían las librerías propias de apport (`apport-symptoms`, `python3-apport`, `python3-problem-report` y `python3-systemd`), así que el resto del sistema no se veía afectado. Después las eliminé con `autoremove`.

![Eliminación de apport](capturas/17_purge_apport.png)

Para terminar la limpieza de residuos vacié la caché de paquetes descargados con `sudo apt clean`. La caché de apt pasó de 107 MB a 12 KB.

![Caché de apt antes de la limpieza](capturas/18_cache_inicial.png)

![Caché de apt después de apt clean](capturas/19_cache_final.png)

Por último, comprobé que cloud-init y apport ya no estaban instalados y que el servicio de cloud-init ya no existe.

![Comprobación de la eliminación](capturas/20_comprobacion_eliminacion.png)

> **Justificación:** he usado `purge` en lugar de `remove` para borrar también los ficheros de configuración, y `autoremove --purge` para eliminar las dependencias que quedaban huérfanas. Antes de cada eliminación revisé la lista de paquetes afectados para no romper el sistema. Así es como se elimina software “de forma segura”.

### 3.3 Instalación del stack

**Con el gestor nativo (apt).** Primero actualicé el sistema y después instalé las herramientas básicas y el servidor web nginx desde los repositorios oficiales de Ubuntu:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git nginx
```

![Instalación de nginx con apt](capturas/21_instalacion_nginx.png)

Comprobé que todo funciona: las versiones de git y curl, el servicio nginx activo (*active (running)*) y habilitado al arranque.

![git, curl y nginx funcionando](capturas/22_nginx_funcionando.png)

**Con un gestor aislado (snap).** Como herramienta de desarrollo instalé Docker con snap. Además lo utilizo en la Fase 4 para ejecutar MinIO.

```bash
sudo snap install docker
snap list
sudo docker --version
sudo docker run hello-world
```

![Docker instalado con snap](capturas/23_docker_snap.png)

> **Justificación:** apt instala paquetes de los repositorios oficiales de Ubuntu, que están integrados con el sistema y comparten sus librerías. Es lo adecuado para herramientas básicas y servicios como nginx.

### 3.4 Verificación de logs

Localicé los logs de instalación y las rutas críticas de lo que he instalado. En `/var/log/apt/history.log` aparece cada comando apt que he ejecutado, con lo que hizo y la hora: los dos `autoremove`, el purge de apport, el upgrade y la instalación de nginx.

![/var/log/apt/history.log](capturas/24_apt_history_log.png)

`/var/log/dpkg.log` registra en detalle cada paquete instalado, eliminado o purgado:

![/var/log/dpkg.log](capturas/25_dpkg_log.png)

En el caso de snap, el historial se consulta con `snap changes`:

![snap changes](capturas/26_snap_changes.png)

![Rutas de nginx y docker](capturas/27_rutas_nginx_docker.png)

## 4. Fase 3: Automatización y estrategia de backup inmutable

### 4.1 Script de backup

Creé el script `/usr/local/bin/backup_web.sh`. Comprime el directorio web, le pone un nombre con la fecha del día y lo mueve al disco de backups:

![Script backup_web.sh](capturas/28_script_backup.png)

Funcionamiento del script:

1. **Configuración:** las rutas de origen y destino están en variables. Por defecto son `/var/www/html` y `/backups`, pero se pueden cambiar pasándolas como argumentos, sin tocar el código.
2. **Nombre dinámico:** `date +%F` devuelve la fecha en formato AAAA-MM-DD, así que el archivo se llama, por ejemplo, `backup_2026-12-10.tar.gz`.
3. **Comprobaciones previas:** si el directorio de origen no existe o el disco de backups no está montado, el script muestra un error y se detiene. La segunda comprobación es importante: si el disco no se montara, la copia se guardaría en la carpeta vacía `/backups` del disco del sistema y podría llenarlo.
4. **Compresión:** `tar -czf` crea el `.tar.gz` en `/tmp`.
5. **Mover:** `mv` lleva el archivo al disco secundario de backups.
6. `set -euo pipefail` hace que el script se detenga ante cualquier error en lugar de seguir ejecutándose.

Le di permisos de ejecución y lo probé. La copia se creó en `/backups` con la fecha del día, y con `tar -tzf` comprobé que contiene el directorio web:

![Ejecución del script](capturas/29_ejecucion_script.png)

También comprobé que las validaciones funcionan, pasándole una ruta de origen que no existe:

![Validación de la ruta de origen](capturas/30_validacion_error.png)

### 4.2 Automatización con cron

Antes de programarlo cambié la zona horaria del servidor, que venía en UTC, a la de España, y reinicié cron para que la aplicara. Si no, la copia de las 02:00 se ejecutaría a las 03:00 hora española. Se nota en las capturas: las de la auditoría marcan la hora en UTC y las del script ya marcan la hora española.

```bash
sudo timedatectl set-timezone Europe/Madrid
sudo systemctl restart cron
```

Para comprobar que cron ejecuta el script él solo, primero lo programé cada 2 minutos y comprobé en el log que se había ejecutado:

![Prueba de cron cada 2 minutos](capturas/31_cron_prueba.png)

Después lo dejé programado de forma definitiva todas las noches a las 02:00:

```
0 2 * * * /usr/local/bin/backup_web.sh >> /var/log/backup_web.log 2>&1
```

![Crontab definitivo](capturas/32_crontab_final.png)

> **Explicación de la línea:** los cinco campos son minuto (0), hora (2), día del mes, mes y día de la semana (los tres últimos con `*`, es decir, todos). `>> /var/log/backup_web.log` añade la salida del script al log y `2>&1` hace que los errores se guarden en el mismo fichero, así que queda constancia de cada ejecución. Lo he puesto en el crontab de root (`sudo crontab -e`) porque el script necesita permisos para leer todo el directorio web y escribir en `/backups`.

### 4.3 Escalado a la regla 3-2-1-1-0 contra ransomware

**Situación actual.** Ahora mismo hay dos copias de los datos web: el original en `/var/www/html` (disco sdb) y el backup diario en `/backups` (disco sdc), y en la Fase 4 se añade una tercera en un servidor. El problema es que los dos discos locales están en la misma máquina: un ransomware que consiguiera acceso de root cifraría el original y el backup a la vez.

**Cómo lo escalaría para cumplir la regla 3-2-1-1-0:**

| Regla | Cómo se cumpliría en este sistema |
| --- | --- |
| **3** copias | Original en `/var/www/html` + backup en `/backups` + copia en almacenamiento |
| **2** soportes distintos | Disco local (copia rápida) + almacenamiento de objetos S3 en otro equipo o en la nube |
| **1** copia fuera | Bucket en un proveedor cloud (AWS S3, Backblaze B2…) en una región de la UE, para cumplir la RGPD |
| **1** copia offline | Bucket con *Object Lock* en modo *compliance*: durante el periodo de retención (por ejemplo, 30 días) nadie puede borrar ni sobrescribir las copias, ni siquiera el administrador. Como alternativa, un disco USB o una cinta que se conecta solo para hacer la copia y se guarda desconectado (*air gap*) |
| **0** errores | Verificar cada copia (`tar -tzf` y suma `sha256sum`) y hacer pruebas de restauración periódicas en otra máquina |

**Dónde guardaría las copias inmutables.** La copia clave contra el ransomware es la inmutable. Aunque el atacante consiga las credenciales del servidor, el Object Lock impide borrar o cifrar los objetos antes de que termine su retención. Además, usaría para el servidor unas credenciales que solo permitan subir archivos, sin permiso de borrado. Así, desde un servidor infectado no se podría eliminar ninguna copia de la nube.

**Restauración.** Ante un ransomware, restauraría desde la copia local si está limpia, porque es lo más rápido.

## 5. Fase 4: Hibridación cloud

### 5.1 Estudio técnico: nube frente a almacenamiento local

**Ventajas de la nube**

- **Disponibilidad geográfica:** los proveedores replican los datos en varios centros de datos e incluso en varias regiones, así que una copia en la nube sobrevive aunque desaparezca la oficina.
- **Escalabilidad inmediata:** si necesito más espacio, no tengo que comprar ni instalar discos. Se paga por lo que se usa y crece al momento.
- **Protección contra desastres locales:** un incendio, una inundación o un robo en la oficina destruye los servidores y los discos de backup que estén allí, pero no la copia que está en la nube.

**Problemas y desafíos de la nube**

- **Costes ocultos (egress fees):** subir datos suele ser gratis, pero los proveedores cobran por descargarlos. Restaurar una copia grande puede costar bastante dinero justo cuando más se necesita.
- **Dependencia del ancho de banda:** todo pasa por internet. Si la conexión es lenta o se cae, no se pueden subir ni recuperar las copias.
- **Privacidad y RGPD:** si guardamos datos personales de clientes fuera de la Unión Europea, la empresa puede incumplir el RGPD. Hay que elegir una región de la UE y cifrar los datos antes de subirlos.

**El dilema local frente a nube**

Las dos opciones no compiten, se complementan. La copia local es mejor para restaurar rápido grandes volúmenes de datos, porque se hace por la red local (LAN). La nube, en cambio, es el lugar ideal para la copia inmutable y de contingencia a largo plazo.

He elegido la opción B: montar en local un servidor de almacenamiento compatible con S3 (MinIO), que funciona con los mismos comandos y la misma API que AWS S3 pero sin necesidad de crear una cuenta en la nube.

**Servidor MinIO en Docker.** MinIO ya no publica imágenes oficiales de su edición gratuita en Docker Hub, así que la imagen `minio/minio` no se puede descargar. He usado una copia idéntica de la última versión oficial (RELEASE.2025-09-07T16-13-09Z), indicando la versión exacta:

```bash
sudo docker run -d --name minio --restart unless-stopped \
  -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=Admin12345 \
  -v minio_data:/data \
  dappros/minio:RELEASE.2025-09-07T16-13-09Z server /data --console-address ":9001"
```

![Contenedor de MinIO en ejecución](capturas/33_minio_up.png)

- El puerto **9000** es la API S3, que es la que usa rclone, y el **9001** es la consola web.
- Con `--restart unless-stopped`, MinIO vuelve a arrancar solo si se reinicia el servidor.
- Los datos se guardan en el volumen `minio_data`, así que no se pierden si el contenedor se recrea.

**Configuración de rclone.** Instalé rclone con apt y creé un remoto llamado `minio` que apunta a la API S3. Después creé el bucket `bucket-daw` y comprobé que existe. Lo hice todo con `sudo` porque cron ejecuta el script como root, y la configuración tiene que estar en la cuenta de root (`/root/.config/rclone/rclone.conf`).

```bash
sudo apt install -y rclone
sudo rclone config create minio s3 provider=Minio access_key_id=admin secret_access_key=Admin12345 endpoint=http://127.0.0.1:9000
sudo rclone mkdir minio:bucket-daw
sudo rclone lsd minio:
```

![Configuración de rclone y bucket-daw](capturas/34_rclone_bucket.png)

**Subida automática en el script.** Añadí al final del script un tercer paso que sube el `.tar.gz` al bucket con `rclone copy`:

![Bloque de subida a la nube en el script](capturas/35_script_subida.png)

Al ejecutar el script, ahora se crea la copia local y se sube al bucket. Con `rclone ls` se ve el archivo en la nube, con el mismo tamaño (699 bytes):

![Copia local y subida a MinIO](capturas/36_rclone_ls.png)

También lo comprobé desde la consola web de MinIO, abriendo `http://127.0.0.1:9001` en el navegador de Windows gracias al reenvío del puerto 9001:

![Consola web de MinIO con el backup](capturas/37_consola_minio.png)

> **Justificación:** las credenciales de acceso a S3 están en el fichero de configuración de rclone y no dentro del script, así que el script se puede entregar o compartir sin exponer contraseñas. Como cron ya ejecuta este mismo script todas las noches a las 02:00, la subida a la nube también queda automatizada. Si en el futuro se usara una nube real (AWS S3 o Backblaze B2), bastaría con crear otro remoto en rclone y cambiar la variable `REMOTO` del script.

## 6. Entregables y conclusión

Saqué de la máquina virtual los ficheros entregables con `scp` a través del puerto SSH:

![Copia de los entregables con scp](capturas/38_scp_entregables.png)

| Entregable | Descripción |
| --- | --- |
| Memoria del proyecto | Explicación de cada fase, con capturas y justificación de las decisiones |
| `backup_web.sh` | Script de backup comentado: copia local + subida a S3 |
| `auditoria_inicial.txt` | Inventario inicial del sistema (717 paquetes, servicios y puertos) |

**Conclusión.** Al terminar el proyecto, el servidor tiene la web en un disco dedicado que se monta automáticamente, TRIM programado cada semana, menos software innecesario y un stack instalado con dos gestores de paquetes distintos. Las copias de seguridad se hacen solas cada noche en un disco local y en un almacenamiento S3. Lo que más he aprendido es a revisar siempre lo que va a hacer un comando antes de ejecutarlo: al eliminar cloud-init, apt quería quitar también un metapaquete del sistema y comprobarlo con una simulación evitó que borrara herramientas básicas. También he aprendido a adaptarme cuando una herramienta deja de estar disponible, como pasó con la imagen oficial de MinIO.
