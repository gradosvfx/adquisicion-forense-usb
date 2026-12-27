# Adquisición forense de un dispositivo USB (Windows + Linux)

Adquisición física y verificada de un pendrive USB por **dos vías independientes**, Windows (FTK Imager) y Linux (dc3dd y ewfacquire), con bloqueo de escritura validado, contraste de hashes y documentación de la cadena de custodia según las buenas prácticas de **ISO/IEC 27037**.

> Práctica realizada en el Curso de Especialización en Ciberseguridad en Entornos de las Tecnologías de la Información (módulo Análisis Forense Informático). **Todos los datos del caso son ficticios.** No se incluyen las imágenes forenses (se identifican por sus hashes) ni material del enunciado.

---

## Objetivo

Preservar y adquirir una imagen forense de un pendrive (evidencia **EV-001**) en un caso simulado de fuga de información, y demostrar que las copias obtenidas con herramientas y sistemas distintos son **bit a bit idénticas**.

## Entorno

| Elemento | Detalle |
|---|---|
| Hipervisor | VirtualBox con USB redirigido a las máquinas virtuales |
| Estación Windows | Windows 10 Pro 22H2 · PowerShell 5.1 · **FTK Imager 8.3.0.27** |
| Estación Linux | Ubuntu 22.04.5 LTS · kernel 6.8 · **dc3dd 7.2.646** · **ewf-tools 20140807** · parted 3.4 |
| Evidencia (EV-001) | Pendrive Kingston DataTraveler 3.0, 16 GB (15.733.161.984 bytes) |
| Dispositivo de validación (VAL-001) | Pendrive SanDisk 3.2Gen1, usado solo para probar el bloqueo |

## Flujo de trabajo

```mermaid
flowchart LR
    F0[Fase 0<br/>Preparar EV-001<br/>Linux] --> A1[Windows<br/>Bloqueo WriteProtect<br/>validado con VAL-001]
    A1 --> A2[FTK Imager<br/>E01 + RAW]
    A2 --> B1[Linux<br/>blockdev --setro<br/>validado con VAL-001]
    B1 --> B2[dc3dd RAW<br/>ewfacquire E01]
    B2 --> C[Contraste de hashes<br/>actas y cadena de custodia]
```

Detalle de cada paso, con los comandos: [metodologia.md](metodologia.md)

## Resultados

Los **hashes del medio coinciden en las cuatro adquisiciones**:

| Adquisición | Herramienta | MD5 | SHA-1 | SHA-256 |
|---|---|---|---|---|
| Windows · E01 | FTK Imager 8.3.0.27 | `c21f2e4d1c9a5d44ab88192fba48b10c` | `0acf9195b460f6ac217ac9325e3f7c79073b9764` | — |
| Windows · RAW | FTK Imager + Get-FileHash | `c21f2e4d1c9a5d44ab88192fba48b10c` | `0acf9195b460f6ac217ac9325e3f7c79073b9764` | `3f9b98804e6f4b456269c3601bbd3f937c86982465f10002d538f72e824990ff` |
| Linux · RAW | dc3dd 7.2.646 | `c21f2e4d1c9a5d44ab88192fba48b10c` | `0acf9195b460f6ac217ac9325e3f7c79073b9764` | `3f9b98804e6f4b456269c3601bbd3f937c86982465f10002d538f72e824990ff` |
| Linux · E01 | ewfacquire 20140807 | `c21f2e4d1c9a5d44ab88192fba48b10c` | — | `3f9b98804e6f4b456269c3601bbd3f937c86982465f10002d538f72e824990ff` |

Los hashes de los **contenedores E01** son distintos entre sí y respecto al medio, como corresponde: cada herramienta añade sus propias cabeceras, metadatos del caso y, en el caso de FTK Imager, compresión.

| Contenedor | SHA-256 del fichero |
|---|---|
| E01 de Windows (13,3 GB, comprimido) | `26361f6a250be5e2d569632a4867c24cd3933bd27e0b1c0749883d18a5a4109b` |
| E01 de Linux (segmento 1 de 11) | `21c6f4dbc912dc6a8053bcb108c21a05d1f8db899ced08ba4346e6227ddca119` |

![Verificación de la imagen E01 en FTK Imager: los hashes coinciden](capturas/05_ftk_verify_e01.png)

## Incidente destacado: un dispositivo con lecturas no reproducibles

El primer pendrive preparado como evidencia (un modelo genérico identificado como «VendorCo ProductCode») devolvió **un hash del medio distinto en cada lectura**, con el bloqueo de escritura activo y sin que las herramientas detectaran sectores defectuosos:

| Lectura | MD5 del medio |
|---|---|
| 1 · E01 | `aaf713f088195f66a67c944d0b3afaaa` |
| 2 · RAW | `66e45667dc9f672fd1f42ec9347ff1b4` |
| 3 · E01 | `cc7f4427c0478ccaa5b633b1f2d0740f` |

![Tercera lectura del dispositivo descartado, con un hash distinto a los anteriores](capturas/10_hashes_inestables.png)

En lugar de quedarme con uno de los resultados, descarté el dispositivo por **lecturas no reproducibles**, documenté la incidencia y repetí todo el proceso desde la preparación con otro pendrive. Con el nuevo dispositivo, las cuatro adquisiciones coincidieron. El análisis completo está en [lecciones.md](lecciones.md).

## Estructura del repositorio

```
.
├── README.md            ← este documento
├── metodologia.md       ← procedimiento paso a paso con comandos
├── lecciones.md         ← incidencias, diagnóstico y aprendizajes
├── capturas/            ← evidencias gráficas seleccionadas
└── logs/                ← registros de las herramientas y ficheros de hashes
```

## Capturas

| Captura | Qué muestra |
|---|---|
| `01_identificacion_linux.png` | Identificación del pendrive con `lsblk` antes de prepararlo |
| `02_bloqueo_windows.png` | `WriteProtect = 0x1` activado antes de conectar la evidencia |
| `03_validacion_windows.png` | Escritura rechazada en VAL-001 («El medio está protegido contra escritura») |
| `04_identificacion_windows.png` | Modelo, número de serie, tamaño, `PHYSICALDRIVE` y entrada en USBSTOR |
| `05_ftk_verify_e01.png` | Resultado *Match* de la imagen E01 en FTK Imager |
| `06_hashes_powershell.png` | Hashes del RAW y del contenedor E01 con `Get-FileHash` |
| `07_validacion_linux.png` | `blockdev --setro`, montaje forzado a solo lectura y `touch` rechazado |
| `08_dc3dd.png` | Resumen de dc3dd: hashes del origen y verificación `[ok]` del destino |
| `09_ewfacquire_ewfverify.png` | Hashes de ewfacquire y `ewfacquire: SUCCESS` |
| `10_hashes_inestables.png` | El *Verify Results* con un hash distinto en el dispositivo descartado |

## Logs incluidos

| Fichero | Contenido |
|---|---|
| `EV001_win_e01.E01.txt` | Resumen generado por FTK Imager: datos del caso, geometría del disco, hashes y verificaciones |
| `hashes_win_sha256.txt` | SHA-256 de las imágenes de Windows |
| `EV001_linux_dc3dd.log` | Registro completo de dc3dd con los hashes del origen y del destino |
| `EV001_linux_ewfacquire.log` | Hashes calculados por ewfacquire |
| `hashes_linux_sha256.txt` | SHA-256 del RAW y de los 11 segmentos del E01 de Linux |
| `transcript_win.txt` | Transcripción de la sesión de PowerShell (identificación, bloqueo, validación y hashes) |

## Conceptos aplicados

Adquisición física frente a lógica · formatos RAW (dd) y EWF (E01) · bloqueo de escritura por software y su validación · hash del medio frente a hash del contenedor · MD5, SHA-1 y SHA-256 · cadena de custodia · acta de adquisición · ISO/IEC 27037 · RFC 3227.
