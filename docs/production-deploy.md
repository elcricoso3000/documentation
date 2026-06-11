# Deploy de produccion

El manual de usuario se publica en:

```txt
https://doc.paxapos.com
```

## Flujo automatico

El deploy esta configurado en `.github/workflows/docker-build.yml`.

Cuando se hace push a `main`:

1. GitHub Actions valida la aplicacion.
2. Ejecuta los tests.
3. Construye y publica la imagen Docker `yoalevilar/paxapos-docs:latest`.
4. Se conecta por SSH al servidor de produccion.
5. Ejecuta Docker Compose con `docker-compose.production.yml`.

El comando remoto que usa la Action es equivalente a:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d --remove-orphans
docker compose -f docker-compose.production.yml ps
```

## Configuracion de GitHub

Secrets requeridos:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `PRODUCTION_HOST`
- `PRODUCTION_USER`
- `PRODUCTION_SSH_KEY`

Secret opcional:

- `PRODUCTION_PORT`: si no se define, usa `22`.

Variables opcionales:

- `PRODUCTION_PATH`: ruta del proyecto en el servidor. Si no se define, usa `/opt/paxapos/documentation`.
- `PRODUCTION_COMPOSE_FILE`: archivo compose para produccion. Si no se define, usa `docker-compose.production.yml`.

## Configuracion del servidor

El servidor necesita:

- Docker y Docker Compose instalados.
- Traefik corriendo.
- Red externa de Docker llamada `web`.
- EntryPoint de Traefik llamado `websecure`.
- CertResolver de Traefik llamado `letsencrypt`.
- El repositorio disponible en la ruta configurada por `PRODUCTION_PATH`.

## DNS

Crear un registro DNS para:

```txt
doc.paxapos.com
```

Debe apuntar al servidor de produccion donde corre Traefik.

## Compose de produccion

El archivo `docker-compose.production.yml` publica solo el manual de PaxaPOS y usa esta regla de Traefik:

```txt
Host(`doc.paxapos.com`)
```

El compose tiene nombre de proyecto propio (`paxapos-documentation`) para evitar interferir con otros servicios Docker Compose que existan en el mismo servidor.
