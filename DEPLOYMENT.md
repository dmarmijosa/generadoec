# Guia de Despliegue - GeneradorEC (Backend)

## Resumen
El backend se despliega con Docker usando GitHub Actions en un runner self-hosted. El workflow construye la imagen, la publica en GHCR y levanta el stack con `docker compose`.

## CI/CD (GitHub Actions)
Workflow: `.github/workflows/deploy-backend.yml`

### Requisitos
- Runner self-hosted con Docker y Docker Compose
- Acceso a GHCR habilitado
- Secret con el `.env` de produccion

### Secret requerido
- `ENV_GENERADOREC_BACKEND`: contenido completo del `.env` que se copiara en el servidor

### Variables recomendadas en `.env`
```bash
NODE_ENV=production
PORT=3000
CORS_ORIGINS=https://generadorec.dmarmijosa.com
APP_NAME=GeneradorEC Backend
APP_VERSION=1.0.0
```

## Despliegue en servidor (automatico)
1. Push a `main`
2. GitHub Actions construye y publica la imagen en `ghcr.io`
3. Se genera `.env` en el servidor y se ejecuta `docker compose up -d`

## Despliegue manual (opcional)
```bash
# Build de la imagen
DockerImage=generadorec-backend

docker build -t $DockerImage:latest .

# Ejecutar el stack (requiere .env)
DEPLOY_IMAGE=$DockerImage docker compose up -d
```

## Puertos
- API (host): 3001 -> 3000
