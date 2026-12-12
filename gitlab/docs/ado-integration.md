# Integración GitLab → Azure DevOps

## Descripción del flujo

```mermaid
sequenceDiagram
    autonumber
    participant Dev as 👩‍💻 Desarrollador
    participant GL as 🦊 GitLab CE (Origen)
    participant ADO as 🚀 Azure DevOps (Pipelines)

    Dev->>GL: git push origin main
    Note over GL: Código fuente guardado aquí (Fuente de Verdad)
    Dev->>ADO: Ejecuta el Pipeline (o vía Webhook)
    ADO->>GL: Checkout del código usando Service Connection (Other Git + PAT)
    GL-->>ADO: Entrega archivos y azure-pipelines.yml
    ADO->>ADO: Ejecuta Build, Test y Deploy
```

ADO no clona el repo localmente de forma permanente; cada ejecución del
pipeline hace un **checkout** directo desde GitLab usando las credenciales
configuradas en el Service Connection.

---

## Paso 1 — Crear un proyecto y repositorio en GitLab

1. Iniciar sesión en `http://localhost:8080` con el usuario `root`.
2. Crear un nuevo proyecto: **New Project → Create blank project**.
   - Nombre: `poc-ado-gitlab`
   - Visibility: **Private**
3. Anotar la URL HTTP del repo:
   ```
   http://localhost:8080/root/poc-ado-gitlab.git
   ```
   > Si GitLab está en un servidor accesible desde ADO, reemplazar
   > `localhost` con la IP o FQDN del servidor.

---

## Paso 2 — Generar un Personal Access Token (PAT) en GitLab

1. En GitLab: **User menu → Edit profile → Access Tokens**.
2. Crear un token con los permisos mínimos necesarios:
   - `read_repository`
3. Copiar el token generado (solo se muestra una vez).

> **Seguridad:** usar un usuario de servicio dedicado (no `root`) en
> entornos de producción.

---

## Paso 3 — Crear el Service Connection en Azure DevOps

1. En ADO: **Project Settings → Service connections → New service connection**.
2. Seleccionar **GitHub** o **Other Git** → elegir **Other Git**.
3. Completar los campos:

   | Campo              | Valor                                              |
   |--------------------|---------------------------------------------------|
   | Connection name    | `gitlab-poc`                                      |
   | Git repository URL | `http://<IP-o-FQDN>:8080/root/poc-ado-gitlab.git` |
   | Username           | `root` (o usuario de servicio)                    |
   | Password/Token     | `<PAT generado en el paso anterior>`              |

> **Importante:** la URL debe terminar en `.git` y apuntar a la IP pública, dominio o túnel (`ngrok`) alcanzable desde Azure DevOps (no uses `localhost`, porque los agentes de Microsoft en la nube no pueden llegar a tu `localhost`).

4. Marcar **Grant access permission to all pipelines** solo para la PoC.
5. Hacer clic en **Verify and save**.

---

## Paso 4 — Crear el Pipeline en ADO apuntando a GitLab

### Opción A — Pipeline con el YAML alojado en GitLab

1. En ADO: **Pipelines → New Pipeline**.
2. Seleccionar **Other Git** como origen del código.
3. Elegir la Service Connection `gitlab-poc`.
4. Ingresar el nombre del repositorio: `root/poc-ado-gitlab`.
5. ADO buscará el archivo `azure-pipelines.yml` en la raíz del repo.

### Ejemplo de `azure-pipelines.yml` (poner en el repo de GitLab)

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - script: |
      echo "Código tomado desde GitLab"
      echo "Rama: $(Build.SourceBranchName)"
      echo "Commit: $(Build.SourceVersion)"
    displayName: "Verificar checkout"

  - script: |
      ls -la
    displayName: "Listar archivos del repositorio"
```

### Opción B — Pipeline definido en ADO, código en GitLab

Si se prefiere mantener el YAML del pipeline en ADO y solo tomar el
código de GitLab, usar el recurso `repository`:

```yaml
resources:
  repositories:
    - repository: gitlab_source
      type: git                    # 'git' = Other Git / Service Connection
      name: poc-ado-gitlab
      endpoint: gitlab-poc        # nombre del Service Connection

trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: gitlab_source

  - script: echo "Código descargado desde GitLab"
    displayName: "Verificar checkout"
```

---

## Paso 5 — Verificar la ejecución

1. Hacer un commit/push en el repositorio de GitLab:
   ```bash
   git clone http://localhost:8080/root/poc-ado-gitlab.git
   cd poc-ado-gitlab
   echo "# PoC" > README.md
   git add . && git commit -m "feat: initial commit"
   git push origin main
   ```
2. En ADO, ejecuta el pipeline manualmente desde **Pipelines → Run pipeline**.
   > **Nota para principiantes:** las conexiones de tipo **Other Git** no disparan pipelines automáticamente con cada `git push` sin configurar un *Webhook* externo en GitLab; por eso en esta PoC se lanza con **Run pipeline** (o programándolo con `schedules`).
3. Revisar los logs del pipeline para confirmar que el checkout fue exitoso.

---

## Consideraciones de red

| Escenario                        | Solución recomendada                          |
|----------------------------------|-----------------------------------------------|
| GitLab local, ADO en la nube     | Exponer GitLab vía ngrok / túnel / VPN        |
| GitLab en servidor corporativo   | Asegurar que ADO tenga acceso al puerto 8080  |
| GitLab con HTTPS                 | Cargar el certificado en el Service Connection|

### Exponer GitLab localmente con ngrok (solo para PoC)

```bash
# Instalar ngrok: https://ngrok.com/download
ngrok http 8080
# Usar la URL https://xxxx.ngrok-free.app como Server URL en el Service Connection
```

---

## Troubleshooting

| Síntoma                              | Causa probable                    | Solución                                   |
|--------------------------------------|-----------------------------------|--------------------------------------------|
| `TF401019` en ADO                    | URL del repo incorrecta           | Verificar que la URL incluya `.git`         |
| `401 Unauthorized`                   | PAT inválido o expirado           | Regenerar el PAT en GitLab                 |
| Pipeline no se dispara               | Trigger no configurado            | Revisar la sección `trigger` del YAML      |
| Checkout falla con SSL error         | Certificado autofirmado           | Deshabilitar verificación SSL en el S.C.   |
| ADO no alcanza GitLab                | Firewall / red                    | Usar ngrok o VPN para la PoC               |

---

## Diferencias clave: GitLab como origen vs ADO Repos

| Aspecto              | GitLab (origen)               | ADO Repos                    |
|----------------------|-------------------------------|------------------------------|
| Fuente de verdad     | ✅ GitLab                     | ADO                          |
| PR / Merge Request   | En GitLab                     | En ADO                       |
| CI nativa            | GitLab CI                     | Azure Pipelines              |
| Autenticación        | PAT de GitLab                 | PAT de ADO                   |
| Webhooks automáticos | Requiere configuración manual | Nativo                       |

---

## Resumen de la PoC

```
1. GitLab CE corriendo en Docker  →  http://localhost:8080
2. Repositorio creado en GitLab   →  root/poc-ado-gitlab
3. PAT generado en GitLab         →  permisos: read_repository
4. Service Connection en ADO      →  tipo: Other Git, credencial: PAT
5. Pipeline en ADO                →  checkout desde GitLab, trigger en push
```
