# Pregunta de examen: montar un disco virtual (VHD) en WSL

## Enunciado

Tenemos un disco virtual `.vhd` en Windows. Hay que conectarlo a WSL, montarlo en una carpeta, crear un archivo desde Linux y comprobar que se ve en Windows.

## Respuesta corta

En PowerShell **como administrador**:

```powershell
wsl.exe --mount "C:\Users\USUARIO\Desktop\kali.vhd" --vhd --partition 1
```

En WSL:

```bash
lsblk -f
mkdir -p ~/disco
sudo mount /dev/sde1 ~/disco
```

Si la partición es **NTFS**, como en esta práctica, el primer comando conecta el disco, pero no lo monta. El montaje se hace así:

```bash
sudo apt update && sudo apt install -y ntfs-3g
sudo mount -t ntfs-3g /dev/sde1 ~/disco
```

`/dev/sde1` es el nombre que salió en mi equipo. Siempre hay que mirarlo antes con `lsblk`.

## Pasos completos

### 1. Comprobar que Windows no tiene montado el disco

Si Windows u otro programa está usando el `.vhd`, WSL no puede abrirlo y da `ERROR_SHARING_VIOLATION`. En PowerShell como administrador:

```powershell
Get-DiskImage -ImagePath "C:\Users\USUARIO\Desktop\kali.vhd" | Select-Object Attached, Size
```

Si `Attached` es `True`, hay que soltarlo:

```powershell
Dismount-DiskImage -ImagePath "C:\Users\USUARIO\Desktop\kali.vhd"
```

Si el disco lo usa una máquina virtual, hay que apagarla antes.

### 2. Conectar el disco a WSL

```powershell
wsl.exe --mount "C:\Users\USUARIO\Desktop\kali.vhd" --vhd --partition 1
```

| Parte | Qué hace |
|---|---|
| `--mount` | Conecta un disco a WSL 2 |
| `--vhd` | Indica que es un archivo de disco virtual y no un disco físico |
| `--partition 1` | Intenta montar la primera partición dentro de `/mnt/wsl/` |

Con un disco NTFS sale este mensaje:

```text
El disco se conectó, pero no se pudo montar: No such device.
```

El disco queda conectado y se puede seguir. Lo que falla es el montaje automático, porque WSL no reconoce NTFS en ese paso. Para conectarlo sin que intente montarlo se usa `--bare` en lugar de `--partition 1`.

### 3. Identificar el disco en WSL

```bash
lsblk
lsblk -f
```

`lsblk` muestra el tamaño y `lsblk -f` el sistema de archivos. En la práctica salió esto:

```text
sde      8:64   0   100M  0 disk
└─sde1   8:65   0    97M  0 part

sde
└─sde1 ntfs         Nuevo vol DC1EDC211EDBF28E
```

- `sde` es el disco, de 100 MB.
- `sde1` es su primera partición. Es lo que se monta.
- `ntfs` es el sistema de archivos, y de él depende el comando del paso 4.

### 4. Montar la partición

Primero se crea la carpeta donde se verá el disco:

```bash
mkdir -p ~/disco
```

| Si `lsblk -f` dice | Comando |
|---|---|
| `ntfs` | `sudo mount -t ntfs-3g /dev/sde1 ~/disco` |
| `ext4` o `vfat` | `sudo mount /dev/sde1 ~/disco` |

Para NTFS hace falta tener instalado `ntfs-3g`:

```bash
sudo apt update && sudo apt install -y ntfs-3g
```

Si el disco es una evidencia, se monta en solo lectura para no modificarlo:

```bash
sudo mount -t ntfs-3g -o ro /dev/sde1 ~/disco
```

### 5. Comprobar que está montado

```bash
findmnt ~/disco
ls -la ~/disco
```

`findmnt` tiene que mostrar `/dev/sde1`. Con NTFS el tipo sale como `fuseblk`, que es lo normal al usar `ntfs-3g`. Si no muestra nada, no está montado.

La carpeta `System Volume Information` la crea Windows.

### 6. Crear un archivo desde Linux

```bash
echo "Hola desde WSL" | sudo tee ~/disco/prueba.txt
cat ~/disco/prueba.txt
```

### 7. Desmontar y soltar el disco

En WSL:

```bash
cd ~
sudo umount ~/disco
```

En PowerShell como administrador:

```powershell
wsl.exe --unmount "\\?\C:\Users\USUARIO\Desktop\kali.vhd"
```

Son dos pasos distintos: `umount` desmonta la partición en Linux y `wsl --unmount` desconecta el disco de WSL.

### 8. Ver el archivo en Windows

Clic derecho en `kali.vhd` → **Abrir con** → **Explorador de Windows**, o desde PowerShell como administrador:

```powershell
Mount-DiskImage -ImagePath "C:\Users\USUARIO\Desktop\kali.vhd"
```

En **Este equipo** aparece la unidad «Nuevo vol» con `prueba.txt` dentro. Al terminar, clic derecho en la unidad → **Expulsar**.

Esto funciona porque el disco es NTFS. Si fuera `ext4`, Windows no podría leerlo por sí solo.

## Para repasar

- **¿Dónde va cada comando?** Los `wsl.exe` y los `DiskImage` van en PowerShell como administrador. `lsblk`, `mount` y `umount` van en WSL.
- **¿Qué diferencia hay entre `sde` y `sde1`?** `sde` es el disco entero y `sde1` la primera partición.
- **¿Por qué no se monta siempre `/dev/sde1`?** Porque la letra depende de los discos conectados y puede cambiar.
- **¿Qué diferencia hay entre `--bare` y `--partition 1`?** `--bare` solo conecta el disco. `--partition 1` lo conecta e intenta montar la primera partición.
- **¿Y si en vez de un `.vhd` tengo un `.img`?** Se explica en [Proyecto1.md](Proyecto1.md).
