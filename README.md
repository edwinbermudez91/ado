<div align="center">

# 🚀 Azure DevOps (ADO) — Integraciones, Laboratorios y PoCs Empresariales

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)](./gitlab/docs/ado-integration.md)
[![GitLab CE](https://img.shields.io/badge/GitLab_CE-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](./gitlab/README.md)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./gitlab/docker-compose.yml)
[![Autor](https://img.shields.io/badge/Autor-Edwin_Bermúdez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/edwin-bermudez-cuervo)

**Repositorio de pruebas de concepto (PoC), arquitecturas híbridas de CI/CD y guías prácticas para integrar Azure DevOps con herramientas del ecosistema DevOps & Cloud Native.**

</div>

---

## 📂 Proyectos y PoCs Disponibles

| Carpeta / PoC | Descripción | Tecnologías | Documentación |
| :--- | :--- | :---: | :---: |
| 🦊 **[`gitlab/`](./gitlab/README.md)** | **GitLab CE como repositorio origen para Azure DevOps Pipelines.** Despliega un servidor GitLab auto-hospedado en Docker optimizado para consumo de RAM y lo integra mediante *Service Connection (`Other Git`)* y *Personal Access Tokens (PAT)* con Azure Pipelines. | `GitLab CE` `Azure Pipelines` `Docker Compose` | [📘 Guía GitLab](./gitlab/README.md)<br>[🔗 Guía Integración ADO](./gitlab/docs/ado-integration.md) |

---

## 🏗️ Arquitectura General: GitLab On-Premise + Azure DevOps CI/CD

```mermaid
flowchart LR
    Dev["👩‍💻 Desarrollador"] -- "git push (HTTP :8080 / SSH :2222)" --> GL["🦊 GitLab CE\n(Contenedor Local / On-Premise)"]
    ADO["🚀 Azure DevOps\n(Azure Pipelines)"] -- "Checkout vía Service Connection\n(Other Git + PAT)" --> GL
    ADO -- "Ejecución CI/CD" --> Build["📦 Build, Test & Deploy"]
```

---

## ⚡ Inicio Rápido (PoC GitLab → Azure DevOps)

1. **Clona este repositorio y entra a la carpeta `gitlab/`:**
   ```bash
   git clone https://github.com/edwinbermudez91/ado.git
   cd ado/gitlab
   ```
2. **Prepara las variables de entorno y levanta GitLab CE:**
   ```bash
   cp .env.example .env
   docker compose up -d
   ```
3. **Obtén la contraseña inicial de `root` una vez que el contenedor esté `healthy`:**
   ```bash
   docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
   ```
4. **Configura la integración paso a paso en Azure DevOps:**
   👉 Sigue la guía detallada en **[`gitlab/docs/ado-integration.md`](./gitlab/docs/ado-integration.md)**.

---

## 👨‍🏫 Autor

Creado y mantenido por **Edwin Bermúdez** — *Senior DevOps & SRE | Cloud Native Instructor*.

- 🔗 **LinkedIn:** [linkedin.com/in/edwin-bermudez-cuervo](https://www.linkedin.com/in/edwin-bermudez-cuervo)
- 🐙 **GitHub:** [@edwinbermudez91](https://github.com/edwinbermudez91)

