# Lecciones aprendidas

Lo más valioso de esta práctica no fue que los hashes coincidieran al final, sino todo lo que salió mal por el camino y cómo lo resolví.

---

## 1. Un hash que cambia es una evidencia que no se puede usar

**Qué pasó.** Con el primer pendrive (un modelo genérico identificado como «VendorCo ProductCode»), FTK Imager generó una imagen E01 con un MD5 y, minutos después, la imagen RAW del mismo dispositivo dio otro distinto. Las dos imágenes daban *Match* en su propia verificación, tenían el mismo número de sectores y no había sectores defectuosos.

**Cómo lo diagnostiqué.**

- Descarté que el problema fueran los datos del caso introducidos en FTK: los metadatos no forman parte del hash del medio.
- Comprobé que el bloqueo de escritura seguía activo en la VM y en el anfitrión.
- Hice una **tercera lectura** del dispositivo: salió un **tercer hash distinto**.

| Lectura | MD5 del medio |
|---|---|
| 1 · E01 | `aaf713f088195f66a67c944d0b3afaaa` |
| 2 · RAW | `66e45667dc9f672fd1f42ec9347ff1b4` |
| 3 · E01 | `cc7f4427c0478ccaa5b633b1f2d0740f` |

Había otras pistas que encajaban: durante la preparación, la escritura había fallado justo al final del disco, y la imagen E01 apenas se comprimía. Todo apuntaba a un dispositivo de mala calidad, posiblemente con una capacidad declarada mayor que la real, que devuelve datos distintos en cada lectura de ciertas zonas.

**Qué hice.** No elegí «el hash bueno» ni repetí hasta que cuadrara. Documenté las tres lecturas, descarté el dispositivo por **lecturas no reproducibles** y repetí todo el proceso desde la preparación con un pendrive de marca. Con él, las cuatro adquisiciones dieron exactamente el mismo hash.

**Lección.** La verificación de cada imagen por separado (*Match*) solo demuestra que la imagen es fiel a *lo que se leyó*, no que el dispositivo sea estable. Por eso hacen falta **varias adquisiciones independientes** y su contraste. Si no coinciden, no se arregla el resultado: se documenta la discrepancia y se busca la causa.

---

## 2. El USB redirigido a una máquina virtual añade riesgos

- **Desconexiones:** con el controlador USB 3.0 de VirtualBox, el pendrive se desconectó a mitad de un formateo (errores de E/S en `dmesg`). Con el controlador 2.0 y un filtro USB fue estable.
- **El anfitrión ve el dispositivo primero:** al conectarlo, el sistema anfitrión lo detecta antes de pasarlo a la VM. Por eso activé el bloqueo de escritura también en el anfitrión.
- **Filtros USB:** un filtro configurado en una VM puede «robar» el dispositivo si esa VM está encendida. Trabajé siempre con una sola VM arrancada.
- **Errores de puertos:** el error `VERR_PDM_NO_USB_PORTS` me obligó a reiniciar la VM y reanudar el registro de la sesión.

**Lección.** En un laboratorio profesional, lo correcto es un equipo físico con un **bloqueador de escritura hardware**. Si se usan VMs, hay que documentar cada capa por la que pasa el dispositivo.

---

## 3. El bloqueo de escritura se valida siempre, y nunca con la evidencia

El bloqueo por software depende del sistema operativo, así que se comprueba antes de cada uso con un dispositivo de validación:

- En Windows, `Set-Content` debe fallar con «El medio está protegido contra escritura».
- En Linux, `mount -o rw` debe acabar montando en solo lectura y `touch` debe fallar.

En una de las pruebas el error fue otro («No existe ninguna unidad con el nombre E»): el dispositivo aún no estaba montado del todo. **No lo di por válido**: reconecté y repetí la prueba hasta obtener el error de protección.

---

## 4. Un mismo dispositivo puede tener varios «números de serie»

- Windows (`Get-Disk`) mostraba `4E0F89D053C9`, el número que el pendrive comunica como **disco**.
- El registro (USBSTOR), `dmesg` y `udevadm` mostraban `408D5C162FCCEF9039C72933`, el número de serie del **dispositivo USB**.

Ambos son correctos. Para identificar inequívocamente la evidencia entre sistemas, lo fiable es combinar fabricante, modelo, número de serie USB y **tamaño exacto en bytes**, y documentar los dos números.

También aprendí que el número de `PHYSICALDRIVE` en Windows no identifica el dispositivo: cambia según los discos conectados. Al añadir un disco virtual para tener espacio, el pendrive pasó de `PHYSICALDRIVE1` a `PHYSICALDRIVE2`, así que hay que comprobarlo antes de cada adquisición.

---

## 5. Hash del medio frente a hash del contenedor

- El **RAW** es una copia bit a bit sin nada añadido: su hash coincide con el del medio.
- El **E01** guarda los mismos datos, pero añade cabeceras, metadatos del caso, sumas de control y, a veces, compresión. Su hash como fichero es distinto, y además es distinto entre FTK Imager y ewfacquire.
- **ewfacquire segmenta** la imagen por defecto (11 ficheros en mi caso), así que el hash «del contenedor» es en realidad el de cada segmento.

Para comparar adquisiciones se usa siempre el **hash del medio**, el que la herramienta calcula sobre los datos leídos.

---

## 6. Varios algoritmos, no uno

MD5 y SHA-1 tienen colisiones conocidas; SHA-256 es el recomendado hoy. Registrar los tres (dc3dd lo permite con `hash=md5 hash=sha1 hash=sha256`) da más garantías y permite comparar con herramientas que solo calculan algunos: FTK Imager da MD5 y SHA-1 en el E01, y ewfacquire, MD5 y SHA-256.

---

## 7. La documentación tiene que poder reconstruirse

- **Prompt con fecha y hora** en todas las sesiones: cada captura queda fechada sin depender del reloj del escritorio.
- **Registro de la sesión** (`Start-Transcript` y `script`): si una ventana se cuelga, se reanuda con `-Append` y queda constancia del corte.
- **Desfase horario medido** respecto a una referencia externa, en las dos estaciones.
- **Contraste final** de las horas del acta y la cadena de custodia con los logs: al revisarlo encontré pequeñas diferencias (por ejemplo, la hora real de inicio del transcript o del primer `attrib +R`) y las corregí.

Una explicación honesta de lo que salió mal vale más que una tabla perfecta.
