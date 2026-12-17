# Copiar un disco por la red y montarlo en WSL

## Objetivo

Pasar la imagen de un disco desde una máquina Kali Linux a Windows a través de la red, volcarla en un disco virtual y montarla en WSL para ver sus archivos.

El recorrido es este:

```text
Kali (disco.img)  →  SSH  →  Windows (Descargas)  →  dd  →  disco virtual (/dev/sde)  →  mount  →  /mnt/datos
```

## Entorno

| Equipo | Función |
|---|---|
| Kali Linux | Origen. Guarda la imagen en `/disco.img` (1 GB) y tiene el servidor SSH activo |
| Windows | Destino. Recibe la imagen en la carpeta Descargas |
| Ubuntu en WSL 2 | Vuelca la imagen en un disco virtual y lo monta |

En los comandos hay que cambiar `USUARIO_KALI`, `IP_KALI` y `USUARIO_WINDOWS` por los datos reales.

## Qué es una imagen de disco

Una imagen es una copia bit a bit de un disco entero: tabla de particiones, archivos, espacio libre y restos de archivos borrados. En análisis forense se trabaja sobre la imagen para no tocar el disco original.

La de esta práctica está en bruto (*raw*), sin comprimir, así que no hay que descomprimir nada antes de usarla. Si fuera un `.img.gz`, primero habría que ejecutar `gunzip`.

## Paso 1. Preparar SSH en la Kali

Comprobar que el servicio está en marcha y arrancarlo si hace falta:

```bash
sudo systemctl status ssh
sudo systemctl start ssh
```

Ver la IP de la Kali:

```bash
hostname -I
```

Para probar que SSH responde, se puede conectar la Kali consigo misma:

```bash
ssh localhost
echo $SSH_CONNECTION
```

Si el segundo comando devuelve direcciones y puertos, estamos dentro de una sesión SSH. Se sale con `exit`.

### Entrar con clave en vez de contraseña (opcional)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub usuario@IP_DESTINO
```

El primer comando crea la pareja de claves y el segundo copia la pública al equipo de destino. Si la clave tiene frase de paso, SSH la pide al conectar. Esa frase protege la clave y no es la contraseña del usuario.

## Paso 2. Pasar el disco por la red

Hay varias formas de hacerlo. En esta práctica usé `scp`; las otras dos quedan explicadas como alternativa.

### Opción A. `scp` (la que usé)

`scp` copia un archivo que ya existe y lo envía cifrado por SSH. Desde CMD en Windows:

```cmd
scp USUARIO_KALI@IP_KALI:/disco.img "%USERPROFILE%\Downloads"
```

`%USERPROFILE%` solo funciona en CMD. En PowerShell se escribe `$HOME\Downloads`.

Si da `Permission denied` después de aceptar la contraseña, el usuario no puede leer el archivo. Se arregla en la Kali con `sudo chmod a+r /disco.img`.

### Opción B. `dd` + `ssh`

`dd` lee el disco y SSH envía los datos según se leen, sin guardar antes la imagen en el equipo de origen. Si el destino es Linux:

```bash
sudo dd if=/dev/sdb bs=4M status=progress | ssh usuario@IP_DESTINO "cat > disco.img"
```

| Parte | Qué hace |
|---|---|
| `dd if=/dev/sdb` | Lee el disco completo (`if` es la entrada) |
| `bs=4M` | Lee en bloques de 4 MB para ir más rápido |
| `status=progress` | Muestra cuánto lleva copiado |
| `\|` | Pasa los datos al comando siguiente |
| `ssh ... "cat > disco.img"` | Guarda en el otro equipo lo que va llegando |

Con `ssh localhost` la copia se queda en la propia máquina, así que sirve para probar el comando, pero no para llevar el disco a otro equipo.

CMD no tiene `cat`, por lo que en Windows es más cómodo pedir la copia desde WSL:

```bash
ssh USUARIO_KALI@IP_KALI "dd if=/disco.img bs=4M" | dd of=/mnt/c/Users/USUARIO_WINDOWS/Downloads/disco.img bs=4M status=progress
```

### Opción C. `dd` + `netcat`

En la Kali, que se queda esperando la conexión:

```bash
sudo dd if=/dev/sdb bs=4M status=progress | nc -lvnp 9000 -q 1
```

En WSL:

```bash
nc IP_KALI 9000 > /mnt/c/Users/USUARIO_WINDOWS/Downloads/disco.img
```

Los datos viajan sin cifrar, así que solo conviene en una red de laboratorio.

### Comparación

| Método | Qué copia | ¿Cifrado? | Cuándo usarlo |
|---|---|---|---|
| `scp` | Un archivo que ya existe | Sí | La imagen ya está creada |
| `dd` + `ssh` | Un disco o un archivo | Sí | Hay que copiar el disco sin guardar antes la imagen en el origen |
| `dd` + `netcat` | Un disco o un archivo | No | Red aislada y no importa el cifrado |

## Paso 3. Comprobar que la copia es exacta

Se calcula el hash en los dos equipos. En la Kali:

```bash
sha256sum /disco.img
```

En Windows, desde CMD:

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\disco.img" SHA256
```

Si coinciden, la copia es idéntica. Hay que hacerlo **antes** de montar la imagen con escritura, porque cualquier cambio da un hash distinto.

## Paso 4. Pasar de imagen a disco

`disco.img` es un archivo. Para tratarlo como un disco, se vuelca en un disco virtual vacío.

**1. Crear el disco virtual.** En CMD como administrador, abrir `diskpart`:

```cmd
diskpart
```

Cuando aparezca `DISKPART>`:

```text
create vdisk file="C:\Users\USUARIO_WINDOWS\Downloads\destino.vhdx" maximum=2048 type=expandable
exit
```

**2. Conectarlo a WSL** desde el mismo CMD:

```cmd
wsl --mount --vhd "C:\Users\USUARIO_WINDOWS\Downloads\destino.vhdx" --bare
```

**3. Buscar su nombre** en WSL:

```bash
lsblk
```

En mi caso apareció como `/dev/sde`, de 2 GB.

> **Cuidado:** `dd` borra lo que haya en el destino y no pide confirmación. En mi equipo, `sda`, `sdb`, `sdc` y `sdd` eran discos internos de WSL. Hay que mirar `lsblk` cada vez, porque la letra puede cambiar.

**4. Volcar la imagen:**

```bash
sudo dd if=/mnt/c/Users/USUARIO_WINDOWS/Downloads/disco.img of=/dev/sde bs=4M status=progress conv=fsync
sudo partprobe /dev/sde
```

Ahora `of` (la salida) es el disco. `partprobe` hace que Linux vuelva a leer las particiones y aparezca `/dev/sde1`.

### Alternativa: `losetup`

También se puede presentar la imagen como si fuera un disco, sin volcarla:

```bash
sudo losetup -rfP --show /mnt/c/Users/USUARIO_WINDOWS/Downloads/disco.img
sudo mkdir -p /mnt/datos
sudo mount -o ro /dev/loop0p1 /mnt/datos
```

La opción `-r` la deja en solo lectura, que es lo adecuado si la imagen es una evidencia.

## Paso 5. Montar el disco

```bash
sudo blkid /dev/sde1
sudo mkdir -p /mnt/datos
sudo mount /dev/sde1 /mnt/datos
ls -la /mnt/datos
```

`blkid` muestra el sistema de archivos, que aquí es `ext4`. En Linux los discos no reciben una letra como en Windows: se ven dentro de la carpeta donde se montan.

En un caso forense real se montaría en solo lectura, con `sudo mount -o ro /dev/sde1 /mnt/datos`.

## Paso 6. Verlo desde Windows

Windows no lee `ext4` por sí solo, pero puede ver la carpeta a través de WSL:

```bash
cd /mnt/datos && explorer.exe .
cd ~
```

También se llega escribiendo `\\wsl$` en la barra del Explorador de archivos. Si Windows propone formatear el disco, hay que cancelar, porque se perdería la copia.

## Paso 7. Desmontar

En WSL:

```bash
sudo umount /mnt/datos
```

En CMD como administrador:

```cmd
wsl --unmount "\\?\C:\Users\USUARIO_WINDOWS\Downloads\destino.vhdx"
```

## Errores que me encontré

| Error | Causa | Solución |
|---|---|---|
| `Could not resolve hostname ip_de_kali` | Dejé el texto de ejemplo en lugar de la IP | Poner la IP real de la Kali |
| `special device /dev/sdX1 does not exist` | `sdX` era un ejemplo | Mirar el nombre real con `lsblk` |
| `"create" no se reconoce como un comando` | Lo escribí en CMD, fuera de `diskpart` | Entrar en `diskpart` y esperar a ver `DISKPART>` |

## Evidencia

![Disco montado en WSL y visto desde el Explorador de Windows](images/01-disco-montado-wsl.png)

**Figura 1.** A la izquierda, la terminal de WSL: `/dev/sde1` está montado en `/mnt/datos` con formato `ext4`. A la derecha, la misma carpeta abierta en el Explorador de Windows.

- `Hola` es el archivo que venía en el disco original. Está vacío (0 bytes).
- `lost+found` es la carpeta que crea `ext4` al formatear.
- `prueba` no estaba en el original. Lo creé desde WSL para comprobar que se podía escribir, así que esta copia ya no tiene el mismo hash que la imagen de la Kali.

## Resultado

La imagen pasó de la Kali a Windows por SSH, se volcó en un disco virtual y se montó en WSL. El archivo `Hola` se ve tanto desde Linux como desde Windows.
