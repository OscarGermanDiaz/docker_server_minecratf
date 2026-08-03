# Minecraft Server con Docker

## Descripción

Este proyecto permite desplegar un servidor de **Minecraft Java Edition** utilizando **Docker** y **Docker Compose**, facilitando la instalación, administración y actualización del servidor sin necesidad de instalar Java directamente en el sistema operativo.

La configuración utiliza la imagen comunitaria **`itzg/minecraft-server`**, la cual descarga automáticamente el servidor oficial de Minecraft desde los servidores de Mojang cuando se ejecuta por primera vez.

---

## Requisitos

* Docker 20.10 o superior
* Docker Compose v2
* Conexión a Internet (para descargar la imagen y el servidor)
* Al menos 4 GB de RAM disponibles

Verificar la instalación:

```bash
docker --version
docker compose version
```

---

## Estructura del proyecto

```
minecraft-server/
├── docker-compose.yml
└── data/
    ├── world/
    ├── logs/
    ├── server.properties
    └── ...
```

La carpeta `data` contendrá toda la información persistente del servidor.

---

## Archivo docker-compose.yml

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:latest
    container_name: minecraft
    restart: unless-stopped

    ports:
      - "25565:25565"

    environment:
      EULA: "TRUE"
      VERSION: "LATEST"
      TYPE: "VANILLA"

      MEMORY: "6G"

      MOTD: "Servidor de Minecraft"

      MAX_PLAYERS: 20
      DIFFICULTY: normal
      MODE: survival
      VIEW_DISTANCE: 10

      ENABLE_WHITELIST: "FALSE"

    volumes:
      - ./data:/data
```

---

## Levantar el servidor

Desde la carpeta del proyecto:

```bash
docker compose up -d
```

La primera ejecución descargará:

* La imagen Docker.
* El servidor oficial de Minecraft.
* Los archivos de configuración.

---

## Ver el estado del servidor

```bash
docker ps
```

---

## Ver los registros

```bash
docker logs -f minecraft
```

Cuando aparezca un mensaje similar a:

```
Done (xx.xxxs)! For help, type "help"
```

el servidor estará listo para recibir conexiones.

---

## Detener el servidor

```bash
docker compose stop
```

---

## Reiniciar

```bash
docker compose restart
```

---

## Apagar y eliminar el contenedor

```bash
docker compose down
```

Los datos del mundo permanecerán almacenados en la carpeta `data`.

---

## Actualizar la imagen

```bash
docker compose pull
docker compose up -d
```

---

## Configuración

Las principales variables de entorno son:

| Variable           | Descripción                                                                 |
| ------------------ | --------------------------------------------------------------------------- |
| `EULA`             | Debe ser `TRUE` para aceptar la licencia de Mojang.                         |
| `VERSION`          | Versión del servidor (`LATEST`, `1.21.8`, etc.).                            |
| `TYPE`             | Tipo de servidor (`VANILLA`, `PAPER`, `FABRIC`, `FORGE`, `NEOFORGE`, etc.). |
| `MEMORY`           | Memoria asignada al servidor.                                               |
| `MAX_PLAYERS`      | Número máximo de jugadores.                                                 |
| `MOTD`             | Mensaje mostrado en la lista de servidores.                                 |
| `MODE`             | Modo de juego (`survival`, `creative`, `adventure`).                        |
| `DIFFICULTY`       | Dificultad del mundo.                                                       |
| `VIEW_DISTANCE`    | Distancia de renderizado.                                                   |
| `ENABLE_WHITELIST` | Activa o desactiva la whitelist.                                            |

---

## Acceder a la consola

```bash
docker exec -it minecraft rcon-cli
```

También es posible enviar un único comando:

```bash
docker exec -it minecraft mc-send-to-console say ¡Servidor iniciado!
```

---

## Dar permisos de administrador

```bash
docker exec -it minecraft mc-send-to-console op NombreDelJugador
```

---

## Respaldar el mundo

Todo el contenido del servidor se almacena dentro de:

```
data/
```

Para realizar un respaldo:

```bash
cp -r data backups/world-$(date +%F)
```

---

## Conectarse al servidor

### En la misma red local

Obtener la IP del servidor:

```bash
hostname -I
```

Ejemplo:

```
192.168.1.100
```

Conectarse desde Minecraft utilizando:

```
192.168.1.100:25565
```

---

## Permitir conexiones desde Internet

Para permitir conexiones externas es necesario abrir el puerto **25565/TCP** en el router y redirigirlo hacia la dirección IP del servidor.

Posteriormente, los jugadores podrán conectarse utilizando la IP pública del servidor.

---

## Cambiar el tipo de servidor

### Vanilla

```yaml
TYPE: VANILLA
```

### Paper

```yaml
TYPE: PAPER
```

### Fabric

```yaml
TYPE: FABRIC
```

### Forge

```yaml
TYPE: FORGE
```

### NeoForge

```yaml
TYPE: NEOFORGE
```

---

## Persistencia de datos

Toda la información del servidor permanece almacenada en la carpeta `data`, por lo que es posible eliminar o actualizar el contenedor sin perder:

* Mundo.
* Jugadores.
* Inventarios.
* Configuración.
* Plugins o mods (según el tipo de servidor).

---

## Notas

* La imagen Docker utilizada (`itzg/minecraft-server`) es un proyecto mantenido por la comunidad.
* El archivo del servidor (`server.jar`) se descarga desde los servidores oficiales de Mojang cuando se utiliza un servidor Vanilla.
* Es necesario aceptar la EULA de Minecraft estableciendo:

```text
EULA=TRUE
```

---

## Referencias

* Docker
* Docker Compose
* Proyecto `itzg/minecraft-server`
* Minecraft Java Edition Server (Mojang)
