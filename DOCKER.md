# Docker - Backend

## Dockerfile
El `Dockerfile` de la raiz construye **solo el backend** (`apps/backend`) en Node.js 20.

## docker-compose.yml
El compose levanta:
- `generadorec_api`: backend desde la imagen definida en `DEPLOY_IMAGE`

Ambos servicios cargan variables desde `.env`.
El backend queda disponible en `http://localhost:3001`.

## Uso local rapido
```bash
# 1) Build de la imagen del backend
DockerImage=generadorec-backend

docker build -t $DockerImage:latest .

# 2) Crear .env con las variables necesarias
# (ver ejemplo en README)

# 3) Ejecutar con compose
DEPLOY_IMAGE=$DockerImage docker compose up -d
```

## Variables recomendadas
```bash
NODE_ENV=production
PORT=3000
CORS_ORIGINS=https://generadorec.dmarmijosa.com
APP_NAME=GeneradorEC Backend
APP_VERSION=1.0.0
```

## Logs y estado
```bash
docker compose ps

docker compose logs -f generadorec_api
```
