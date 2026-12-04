# Nexolag

Base de datos de investigación: fichas de personas con familia, domicilios, apodos, antecedentes y fotos.

- Funciona en la red local: un servidor en una PC y la app en la PC del administrador y en los celulares. No usa internet ni la nube.
- Base cifrada, usuarios con roles, doble autenticación, cada celular se vincula con un QR y lo aprueba el administrador, auditoría que no se puede alterar sin que se note.

Descargas en [Releases](../../releases): Windows, Linux y Android. Las huellas SHA-256 de cada archivo están en `SHA256SUMS.txt`.

## Qué trae cada descarga

| Descarga | Contenido |
|---|---|
| Windows (`.zip`) | `servidor\nexolag_server.exe` y `app\nexolag.exe` |
| Linux (`.tar.gz`) | `servidor/nexolag_server` y `app/nexolag` |
| Android (`.apk`) | Solo la app; se conecta al servidor por el WiFi |

El **servidor** guarda la base cifrada y corre en una sola PC de la red. La **app** de esa PC es la del administrador.

> **Windows:** el servidor todavía no restringe solo los permisos de su carpeta de datos y de la clave. Por ahora usalo para probar, no con datos reales.

## Instalar el servidor

**1. Primera vez.** Definí tres variables y creá el administrador:

Windows (cmd, en la carpeta `servidor`):
```
set NEXOLAG_DATA_DIR=C:\Nexolag\datos
set NEXOLAG_KEY_FILE=E:\nexolag-clave\db.key
set NEXOLAG_BIND=0.0.0.0:8443
nexolag_server init admin "Tu nombre"
```

Linux (en la carpeta `servidor`):
```
export NEXOLAG_DATA_DIR=$HOME/nexolag-datos
export NEXOLAG_KEY_FILE=/media/USB/nexolag-clave/db.key
export NEXOLAG_BIND=0.0.0.0:8443
./nexolag_server init admin "Tu nombre"
```

- `NEXOLAG_KEY_FILE` es la clave de la base: mejor en otro disco o un USB, fuera de la carpeta de datos. **Guardá una copia: sin ese archivo la base no se abre nunca más.**
- `init` pide la contraseña del administrador (mínimo 10 caracteres).

**2. Cada vez que se usa**, con las mismas variables: `nexolag_server serve` (en Linux `./nexolag_server serve`) y dejá la ventana abierta.
En Windows, cuando pregunte el firewall, permitilo **solo en redes privadas**. En Linux con ufw, solo para tu red: `sudo ufw allow from 192.168.1.0/24 to any port 8443 proto tcp`.

**3. La app del administrador:** abrí `app/nexolag`, tocá **«Este equipo es el servidor»** y entrá con el administrador.

## Vincular un celular

1. Instalá el APK en el celular (tiene que estar en el mismo WiFi que la PC).
2. En la PC: **Ajustes › Administración › Usuarios › Nuevo usuario**. Aparece un código QR.
3. En el celular: escaneá el QR. Queda pendiente.
4. En la PC: aprobalo (en **Inicio** o en **Usuarios**).

## Otros comandos (con el servidor apagado)

- `nexolag_server verificar-auditoria`: comprueba que la auditoría no fue alterada.
- `nexolag_server restaurar <respaldo.db>`: restaura un respaldo; la base actual queda guardada aparte.

El código no es público por ahora. Errores y pedidos: [Issues](../../issues).

Más herramientas en https://joel96inge.github.io
