# Metodología

Procedimiento seguido para adquirir el pendrive EV-001 por dos vías independientes. Los nombres de dispositivo (`/dev/sdb`, `PHYSICALDRIVE2`) son los de mi entorno: **siempre hay que comprobarlos antes de ejecutar nada**.

Principios aplicados en todo el proceso:

- **Preservar:** bloqueo de escritura activado *antes* de conectar la evidencia y validado con un dispositivo distinto (VAL-001).
- **Verificar:** varios algoritmos de hash y verificación de cada imagen tras crearla.
- **Documentar:** sesión registrada (transcript en Windows, `script` en Linux), prompt con fecha y hora, capturas y logs de cada herramienta.
- **Reproducir:** dos sistemas y cuatro herramientas distintas deben llegar al mismo hash del medio.

---

## Fase 0 · Preparación de la evidencia (Linux)

Identificación del dispositivo comparando la salida de `lsblk` antes y después de conectarlo:

```bash
date '+%F %T %z'
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL,MOUNTPOINT
```

Formateo en NTFS y carga de los ficheros del caso simulado:

```bash
sudo umount /dev/sdb1
sudo parted -s /dev/sdb mklabel msdos mkpart primary ntfs 1MiB 100%
sudo partprobe /dev/sdb
sudo mkfs.ntfs -Q -L CASO014 /dev/sdb1
sudo mount /dev/sdb1 /mnt/caso1
# copia de los ficheros del caso (script proporcionado en el curso)
sudo sync && sudo umount /mnt/caso1
```

El dispositivo se etiqueta físicamente como **EV-001** y no se vuelve a conectar sin bloqueo de escritura.

---

## Parte A · Windows (FTK Imager)

### 1. Contexto de la sesión

```powershell
Start-Transcript -Path C:\CASO_PL-2026-014\LOGS\transcript_win.txt
function prompt { "PS $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') $($executionContext.SessionState.Path.CurrentLocation)> " }
hostname; whoami
(Get-CimInstance Win32_OperatingSystem).Caption
$PSVersionTable.PSVersion
Get-TimeZone | Select-Object Id, DisplayName
w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly
```

El prompt con fecha deja todas las capturas fechadas, y `w32tm` mide el desfase del reloj respecto a una referencia externa.

### 2. Bloqueo de escritura (antes de conectar nada)

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\StorageDevicePolicies" /v WriteProtect /t REG_DWORD /d 1 /f
reg query "HKLM\SYSTEM\CurrentControlSet\Control\StorageDevicePolicies" /v WriteProtect
```

Como trabajaba en una máquina virtual con el USB redirigido, activé la misma clave **también en el equipo anfitrión**, porque el pendrive pasa por él antes de llegar a la VM. Además desactivé la reproducción automática de Windows.

### 3. Validación con VAL-001 (nunca con la evidencia)

```powershell
Get-Volume | Where-Object DriveType -eq 'Removable' | Format-Table DriveLetter, FileSystemLabel, FileSystem, Size
Set-Content -Path E:\prueba_escritura.txt -Value "prueba"
# Resultado esperado: «El medio está protegido contra escritura»
```

### 4. Identificación de EV-001

```powershell
Get-Disk | Where-Object BusType -eq 'USB' | Format-List Number, FriendlyName, SerialNumber, Size, LogicalSectorSize, PhysicalSectorSize, PartitionStyle
Get-CimInstance Win32_DiskDrive | Where-Object InterfaceType -eq 'USB' | Format-List DeviceID, Model, SerialNumber, Size, PNPDeviceID
Get-ChildItem HKLM:\SYSTEM\CurrentControlSet\Enum\USBSTOR | ForEach-Object { Get-ChildItem $_.PSPath } | Select-Object PSChildName
```

Datos clave: `\\.\PHYSICALDRIVE2`, 15.733.161.984 bytes, sectores de 512 bytes, MBR.

### 5. Adquisición E01 y RAW con FTK Imager

*File → Create Disk Image → Physical Drive → `\\.\PHYSICALDRIVE2`*

| Parámetro | E01 | RAW |
|---|---|---|
| Destino | `D:\CASO_PL-2026-014\ADQ_WIN` | `D:\CASO_PL-2026-014\ADQ_WIN` |
| Nombre | `EV001_win_e01` | `EV001_win_raw` |
| Fragmentación | 0 (un único fichero) | 0 (un único fichero) |
| Compresión | 6 | — |
| Verificación tras crear | Sí | Sí |

Metadatos del caso (Evidence Item Information): número de caso, número de evidencia, descripción con modelo y número de serie, perito y notas con la herramienta, el bloqueo y la hora.

### 6. Hashes con PowerShell

```powershell
cd D:\CASO_PL-2026-014\ADQ_WIN
Get-Item .\EV001_win_raw.001 | Select-Object Name, Length
"MD5","SHA1","SHA256" | ForEach-Object { Get-FileHash .\EV001_win_raw.001 -Algorithm $_ }
Get-FileHash .\EV001_win_e01.E01 -Algorithm SHA256   # hash del contenedor
```

El tamaño del RAW debe ser idéntico al del disco, y su hash, igual al del medio. El hash del `.E01` es distinto porque corresponde al contenedor.

### 7. Segunda verificación y cierre

- *File → Add Evidence Item → Image File* → *Verify Drive/Image* sobre el E01 ya almacenado: **Match**.
- Expulsión segura de EV-001.
- Imágenes en solo lectura y registro de sus hashes:

```powershell
attrib +R *.E01
attrib +R *.001
Get-FileHash .\*.E01, .\*.001 -Algorithm SHA256 | Format-List | Out-File -Encoding utf8 C:\CASO_PL-2026-014\LOGS\hashes_win_sha256.txt
Stop-Transcript
```

---

## Parte B · Linux (dc3dd y ewfacquire)

### 1. Entorno

```bash
gsettings set org.gnome.desktop.media-handling automount false
gsettings set org.gnome.desktop.media-handling automount-open false
script -a ~/CASO_PL-2026-014/LOGS/sesion_linux.log
export PS1='\u@\h [\D{%F %T}] \w\$ '
date '+%F %T %z'; hostnamectl | head -n 5; uname -r
timedatectl status | grep -i -E 'synchronized|Time zone'
date -u '+%F %T UTC'; wget -qS --spider https://www.google.com 2>&1 | grep -i 'date:'
```

El reloj de la VM no se sincronizaba por NTP (la hora la da VirtualBox), así que medí el desfase contra la cabecera HTTP `Date` de un servidor externo: **0 segundos**.

### 2. Validación del bloqueo con VAL-001

```bash
sudo blockdev --setro /dev/sdb
sudo blockdev --setro /dev/sdb1
sudo blockdev --getro /dev/sdb /dev/sdb1          # 1 y 1
sudo mount -o rw /dev/sdb1 /mnt/val               # «source write-protected, mounted read-only»
findmnt -o TARGET,SOURCE,OPTIONS /mnt/val         # opción ro
sudo touch /mnt/val/prueba_escritura              # «Sistema de archivos de solo lectura»
sudo umount /mnt/val
```

### 3. Identificación de EV-001

```bash
sudo dmesg | tail -n 25
lsblk -o NAME,SIZE,TYPE,RO,TRAN,VENDOR,MODEL,SERIAL,FSTYPE,MOUNTPOINT
sudo fdisk -l /dev/sdb
udevadm info --query=property --name=/dev/sdb | grep -E 'ID_(VENDOR|MODEL|SERIAL|BUS)='
sudo blockdev --getsize64 /dev/sdb    # 15733161984, igual que en Windows
sudo blockdev --getss /dev/sdb        # 512
```

### 4. Bloqueo de EV-001

```bash
sudo blockdev --setro /dev/sdb
sudo blockdev --setro /dev/sdb1
lsblk -o NAME,RO,MOUNTPOINT /dev/sdb   # RO = 1 y sin montar
```

La adquisición solo lee `/dev/sdb`, así que no necesita el bloqueo para funcionar: está para protegerme de errores. **EV-001 no se monta en ningún momento.**

### 5. RAW con dc3dd

```bash
cd ~/CASO_PL-2026-014/ADQ_LINUX
sudo dc3dd if=/dev/sdb hof=EV001_linux.dd hash=md5 hash=sha1 hash=sha256 log=EV001_linux_dc3dd.log
stat -c '%n %s bytes' EV001_linux.dd
```

`hof=` escribe la imagen y la vuelve a leer para comprobar que sus hashes coinciden con los del origen (`[ok]`).

### 6. E01 con ewfacquire

```bash
sudo ewfacquire -u -t EV001_linux_e01 -C "PL-2026-014" -E "EV-001" -e "DGRA01" \
  -D "Pendrive USB Kingston DataTraveler 3.0 16 GB" \
  -N "Adquisicion Linux, ewfacquire, blockdev --setro" \
  -m removable -M physical -d sha256 \
  -l EV001_linux_ewfacquire.log /dev/sdb
```

### 7. Verificación y cierre

```bash
ewfverify EV001_linux_e01.E01
ewfinfo EV001_linux_e01.E01 | head -n 30
md5sum EV001_linux.dd; sha1sum EV001_linux.dd; sha256sum EV001_linux.dd
sha256sum EV001_linux.dd EV001_linux_e01.E* | tee ../LOGS/hashes_linux_sha256.txt
sudo chmod 444 ~/CASO_PL-2026-014/ADQ_LINUX/*
exit   # cierra el registro de script
```

---

## Parte C · Contraste y documentación

1. **Tabla de contraste:** los hashes del medio de las cuatro adquisiciones deben coincidir; los de los contenedores E01, no.
2. **Acta de adquisición** por sistema: dispositivo, equipo forense, herramientas y versiones, bloqueo y validación, formato, rutas, hashes, verificación e incidencias.
3. **Cadena de custodia:** cada movimiento de la evidencia y de las imágenes, con fecha y hora, quién entrega, quién recibe, ubicación y hash asociado.
4. **Coherencia:** las horas del acta y de la cadena de custodia se contrastaron con las de los logs (transcript, `script`, dc3dd, resumen de FTK).
