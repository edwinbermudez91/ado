# PoC — GitLab como repositorio origen para Azure DevOps

## Objetivo

Demostrar cómo Azure DevOps puede consumir un repositorio alojado en GitLab
auto-hospedado (on-premise / local), usando GitLab como fuente de verdad del
código y ADO como plataforma de CI/CD.

```mermaid
flowchart LR
    DEV["👩‍💻 Desarrollador"] -->|"1. git push"| GL["🦊 GitLab CE<br/>(Contenedor Docker Local)"]
    ADO["🚀 Azure DevOps<br/>(Azure Pipelines)"] -->|"2. Checkout vía PAT"| GL
    ADO -->|"3. Ejecuta Build & Test"| CI["📦 Artefacto / Despliegue"]

    style DEV fill:#475569,color:#fff
    style GL fill:#FC6D26,color:#fff
    style ADO fill:#0078D7,color:#fff
    style CI fill:#0f766e,color:#fff
```

---

## Estructura

```text
gitlab/
├── docker-compose.yml       # Definición del servicio GitLab CE (optimizado en RAM)
├── .env.example             # Plantilla de variables de entorno (puertos y URL externa)
├── .gitignore
├── README.md                # Este archivo
└── docs/
    └── ado-integration.md   # Guía paso a paso de integración con Azure DevOps
```

---

## Requisitos previos

| Herramienta | Versión mínima |
|-------------|---------------|
| Docker      | 24.x          |
| Docker Compose | v2.x       |
| 4 GB RAM libres para el contenedor | — |

---

## Levantar GitLab

### 1. Clonar el repositorio

```bash
git clone https://github.com/edwinbermudez91/ado.git
cd ado/gitlab
```

### 2. Configurar variables de entorno

> **¿Para qué sirve `.env`?** Guarda la configuración local (puertos y URL) sin modificar `docker-compose.yml`. Si el puerto `8080` ya está ocupado en tu equipo, cambia `GITLAB_HTTP_PORT=8080` por otro libre (ej. `8081`) en `.env`.

```bash
cp .env.example .env
# Editar .env si se necesita cambiar puertos o URL
```

### 3. Iniciar el contenedor

```bash
docker compose up -d
```

> **Primera vez:** GitLab tarda entre 2 y 5 minutos en inicializar.
> Verificar el estado con:
> ```bash
> docker compose ps
> docker compose logs -f gitlab
> ```

### 4. Obtener la contraseña inicial de root

```bash
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

> Este archivo se elimina automáticamente a las 24 h del primer arranque.
> Cambiar la contraseña de `root` inmediatamente después del primer login.

### 5. Acceder a GitLab

| Protocolo | URL                        |
|-----------|----------------------------|
| HTTP      | http://localhost:8080      |
| SSH Git   | ssh://git@localhost:2222   |

---

## Detener / limpiar

```bash
# Solo detener (preserva volúmenes y datos)
docker compose down

# Detener Y eliminar todos los datos (volúmenes)
docker compose down -v
```

---

## Configuración de entrada en /etc/hosts (opcional)

Si se prefiere usar `gitlab.local` en lugar de `localhost`:

```bash
echo "127.0.0.1  gitlab.local" | sudo tee -a /etc/hosts
```

Luego acceder en: http://gitlab.local:8080

---

## Próximos pasos

Ver la guía completa de integración con Azure DevOps:
👉 [docs/ado-integration.md](docs/ado-integration.md)
