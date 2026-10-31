<div align="center">

# 🚀 Capacitación y Laboratorios Prácticos — Azure DevOps (ADO)

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)](./Sesion1/README.md)
[![Azure Boards](https://img.shields.io/badge/Azure_Boards-0078D7?style=for-the-badge&logo=microsoft-azure&logoColor=white)](./Sesion1/Laboratorios/Lab2_Gestion_Agil_Azure_Boards.md)
[![GitLab CE Integration](https://img.shields.io/badge/GitLab_CE_+_ADO_Pipelines-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](./gitlab/README.md)
[![Instructor](https://img.shields.io/badge/Instructor-Edwin_Bermúdez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/edwin-bermudez-cuervo)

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
    Dev["👩‍💻 Desarrollador"] -- "git push (HTTP :8080 / SSH :2222)" --> GL["🦊 GitLab CE\n(Contenedor Local / On-Premise)"]
    ADO["🚀 Azure DevOps\n(Azure Pipelines)"] -- "Checkout vía Service Connection\n(Other Git + PAT)" --> GL
    ADO -- "Ejecución CI/CD" --> Build["📦 Build, Test & Deploy"]
```

| Guía / Archivo | Descripción | Enlace Directo |
| :--- | :--- | :---: |
| **Despliegue de GitLab CE en Docker** | Levanta una instancia de GitLab CE (`17.11.1-ce.0`) optimizada en RAM con variables parametrizadas en `.env`. | [🐳 Guía Docker GitLab](./gitlab/README.md) |
| **Integración GitLab → Azure Pipelines** | Creación de PAT en GitLab, configuración de *Service Connection (`Other Git`)* en ADO y ejemplos de `azure-pipelines.yml`. | [🔗 Guía Integración ADO](./gitlab/docs/ado-integration.md) |

---

## 👨‍🏫 Autor

Material diseñado y mantenido por **Edwin Bermúdez** — *Senior DevOps & SRE | Cloud Native Instructor*.

- 🔗 **LinkedIn:** [linkedin.com/in/edwin-bermudez-cuervo](https://www.linkedin.com/in/edwin-bermudez-cuervo)
- 🐙 **GitHub:** [@edwinbermudez91](https://github.com/edwinbermudez91)
