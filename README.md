<div align="center">

# 🚀 Capacitación y Laboratorios Prácticos — Azure DevOps (ADO)

[![Azure DevOps](./assets/badge-ado.svg)](./Sesion1/README.md)
[![Azure Boards](./assets/badge-boards.svg)](./Sesion1/Laboratorios/Lab2_Gestion_Agil_Azure_Boards.md)
[![GitLab CE Integration](./assets/badge-gitlab.svg)](./gitlab/README.md)
[![Instructor](./assets/badge-instructor.svg)](https://www.linkedin.com/in/edwin-bermudez-cuervo)

**Repositorio oficial de capacitación empresarial, laboratorios guiados y pruebas de concepto (PoC) sobre arquitectura, gobernanza, gestión ágil (Azure Boards) e integración híbrida de CI/CD con Azure DevOps y GitLab.**

</div>

---

## 🗺️ Estructura del Repositorio

```text
ado/
├── 📚 Sesion1/                                              # Sesión 1: Arquitectura, Gobernanza, Permisos y Azure Boards
│   ├── README.md                                            # Guía teórica y cronograma de la Sesión 1 (4 horas)
│   └── Laboratorios/
│       ├── Lab1_Navegacion_Habilitacion.md                  # Lab 1: Habilitación de Organización y Navegación Inicial
│       ├── Lab2_Gestion_Agil_Azure_Boards.md                # Lab 2: Gestión Ágil con Azure Boards
│       ├── Lab3_Parametrizacion_Usuarios_Roles.md           # Lab 3: Usuarios, Roles, Permisos y Aislamiento
│       └── import-work-items.csv                            # Plantilla CSV para importación masiva de Work Items
└── 🦊 gitlab/                                               # PoC: GitLab CE como repositorio origen para Azure Pipelines
    ├── README.md                                            # Guía de despliegue de GitLab CE en Docker Compose
    ├── docker-compose.yml                                   # Servicio GitLab CE optimizado en consumo de RAM
    ├── .env.example                                         # Plantilla de variables de entorno (puertos y URL)
    └── docs/
        └── ado-integration.md                               # Guía paso a paso: Service Connection (Other Git) + Pipelines
```

---

## 📚 Módulos, Sesiones y Laboratorios

### 1️⃣ Sesión 1: Conocimiento General, Gobernanza y Gestión Ágil
👉 **[Ir al Contenido Teórico de la Sesión 1 (`Sesion1/README.md`)](./Sesion1/README.md)**

| Laboratorio / Recurso | Objetivo Práctico | Enlace Directo |
| :--- | :--- | :---: |
| **Lab 1: Habilitación y Navegación** | Creación/validación de Organización y Proyecto, configuración regional y activación modular de servicios en ADO. | [📘 Abrir Lab 1](./Sesion1/Laboratorios/Lab1_Navegacion_Habilitacion.md) |
| **Lab 2: Gestión Ágil con Azure Boards** | Configuración de procesos ágiles, Sprints, Backlogs, tableros Kanban e importación masiva desde [`import-work-items.csv`](./Sesion1/Laboratorios/import-work-items.csv). | [📋 Abrir Lab 2](./Sesion1/Laboratorios/Lab2_Gestion_Agil_Azure_Boards.md) |
| **Lab 3: Usuarios, Roles y Aislamiento** | Aplicación del principio de privilegio mínimo, niveles de acceso (*Stakeholder / Basic*), grupos de seguridad y *Branch Policies*. | [🔐 Abrir Lab 3](./Sesion1/Laboratorios/Lab3_Parametrizacion_Usuarios_Roles.md) |

---

### 2️⃣ Arquitectura Híbrida: GitLab CE (Origen) + Azure DevOps (CI/CD)
👉 **[Ir a la PoC de GitLab + Azure DevOps (`gitlab/README.md`)](./gitlab/README.md)**

```mermaid
flowchart LR
    Dev["👩‍💻 Desarrollador"] -- "git push (HTTP :8080 / SSH :2222)" --> GL["🦊 GitLab CE<br/>(Contenedor Local / On-Premise)"]
    ADO["🚀 Azure DevOps<br/>(Azure Pipelines)"] -- "Checkout vía Service Connection<br/>(Other Git + PAT)" --> GL
    ADO -- "Ejecución CI/CD" --> Build["📦 Build, Test & Deploy"]

    style Dev fill:#475569,color:#fff
    style GL fill:#FC6D26,color:#fff
    style ADO fill:#0078D7,color:#fff
    style Build fill:#0f766e,color:#fff
```

| Guía / Archivo | Descripción | Enlace Directo |
| :--- | :--- | :---: |
| **Despliegue de GitLab CE en Docker** | Levanta una instancia de GitLab CE (`17.11.1-ce.0`) optimizada en RAM con variables parametrizadas en `.env`. | [🐳 Guía Docker GitLab](./gitlab/README.md) |
| **Integración GitLab → Azure Pipelines** | Creación de PAT en GitLab, configuración de *Service Connection (`Other Git`)* en ADO y ejemplos de `azure-pipelines.yml`. | [🔗 Guía Integración ADO](./gitlab/docs/ado-integration.md) |

---

## 🛠️ Requisitos Previos & Checklist

- **Sesión 1 (ADO):** Cuenta u organización en [Azure DevOps](https://dev.azure.com/) (plan gratuito) y navegador moderno.
- **PoC GitLab CE:** Docker Engine / Docker Desktop, Docker Compose v2 y al menos **4 GB de RAM** libres para el contenedor.

<details>
<summary>✅ <strong>Checklist de Progreso del Taller</strong></summary>

- [ ] **Lab 1:** Crear/validar Organización, Proyecto y módulos en Azure DevOps.
- [ ] **Lab 2:** Configurar Sprints, Backlogs e importar `import-work-items.csv` en Azure Boards.
- [ ] **Lab 3:** Aplicar grupos de seguridad, permisos de repositorio y *Branch Policies* en `main`.
- [ ] **PoC GitLab CE:** Levantar `gitlab/docker-compose.yml`, generar PAT y conectar *Service Connection (`Other Git`)* en Azure Pipelines.

</details>

---

## 👨‍🏫 Autor

Material diseñado y mantenido por **Edwin Bermúdez** — *DevOps & SRE · Kubernetes & Open Source | Cloud Native Instructor*.

- 🔗 **LinkedIn:** [linkedin.com/in/edwin-bermudez-cuervo](https://www.linkedin.com/in/edwin-bermudez-cuervo)
- 🐙 **GitHub:** [@edwinbermudez91](https://github.com/edwinbermudez91)
