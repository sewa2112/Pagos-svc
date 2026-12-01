# Pagos — Microservicio de riesgo pagos

Microservicio correspondiente al **caso caso06 — ViajaMejor** (Reservas de viajes) para la asignatura **Ingeniería DevOps (DOY0101)** — Duoc UC.

| Dimensión | Detalle |
|---|---|
| **Asignatura** | DOY0101 — Ingeniería DevOps (Evaluación Final Transversal: Ciclo DevOps Completo) |
| **Ponderación** | 40% (20% Encargo + 80% Presentación Individual) |
| **Stack Base** | Spring Boot 3.3.5 · Java 21 · Maven · Spring Data JPA · H2 · springdoc-openapi |
| **Observabilidad y Cloud** | Spring Boot Actuator · Micrometer Prometheus · Prometheus v2.54.1 · Grafana v11.2.0 · AWS CloudWatch |
| **Orquestación y Service Mesh** | Kubernetes (`k8s/` + Kustomize) · Istio (`Gateway`, `VirtualService`, `DestinationRule`, mTLS) · HPA |
| **Tableros / Dashboards** | Dashboard Grafana (`pagos-metrics-dashboard.json`) · CloudWatch Dashboard · GitHub Step Summary |
| **Cumplimiento y Auditoría** | Script `audit/compliance-audit.sh` (14 reglas) · SonarQube/SonarCloud · Snyk · Trivy · Branch Protection |
| **Toma de Decisiones** | Matriz técnica `Panel -> Decisión -> Acción` (escalabilidad HPA, alertas y circuit breaking) |
| **Mecanismo de Bloqueo** | Quality Gates fail-fast (JaCoCo 100%, BDD Aceptación, auditoría, seguridad y Approval Gate) |
| **CI/CD Pipeline** | GitHub Actions (`.github/workflows/ci-cd.yml`) con 5 etapas integradas hacia `production` |

---

## Responsabilidad (SRP)

Administra los datos y la lógica del dominio de Pagos del caso **caso06 (ViajaMejor)**. Su base de datos es una **H2 en memoria** (un microservicio por base), cumpliendo aislamiento de datos por dominio.

## Página de presentación y Observabilidad

Al ejecutar el servicio en `http://localhost:8080/`, se dispone de la interfaz interactiva con accesos directos a:

- **Página de Bienvenida**: `/`
- **Swagger UI**: `/swagger-ui/index.html`
- **OpenAPI**: `/v3/api-docs`
- **ReDoc**: `/redoc.html`
- **H2 Console**: `/h2-console`
- **Healthcheck Actuator**: `/actuator/health` (Liveness: `/actuator/health/liveness`, Readiness: `/actuator/health/readiness`)
- **Métricas Prometheus**: `/actuator/prometheus`
- **Métricas Generales Actuator**: `/actuator/metrics`

## Endpoints REST

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/pagos` | Lista todos los pagos registrados |
| `GET` | `/api/pagos/{id}` | Obtiene un pago específico por ID |
| `POST` | `/api/pagos` | Registra un nuevo pago |
| `PUT` | `/api/pagos/{id}` | Actualiza un pago existente |
| `DELETE` | `/api/pagos/{id}` | Elimina un pago por ID |

---

## Documentación del proyecto

La documentación completa se ubica en la carpeta [`docs/`](docs/):

- [`docs/00_Resumen.md`](docs/00_Resumen.md) — Propósito, responsabilidad y tecnologías.
- [`docs/01_Arquitectura.md`](docs/01_Arquitectura.md) — Componentes, arquitectura y patrones.
- [`docs/02_API.md`](docs/02_API.md) — Contrato REST y ejemplos curl.
- [`docs/03_Pruebas.md`](docs/03_Pruebas.md) — Pruebas unitarias, cobertura JaCoCo 100% y Cucumber.
- [`docs/04_Despliegue.md`](docs/04_Despliegue.md) — Estrategias de contenerización, orquestación (Compose / K8s) y CD.
- [`docs/05_Justificacion.md`](docs/05_Justificacion.md) — Justificación técnica y arquitectura cloud.
- [`docs/06_Observabilidad.md`](docs/06_Observabilidad.md) — **Guía técnica completa de observabilidad, métricas, auditoría de cumplimiento normativo y toma de decisiones (EP3).**
- [`docs/07_Estrategia_Git_y_EFT.md`](docs/07_Estrategia_Git_y_EFT.md) — **Comparativa de modelos de ramificación, Service Mesh (Istio), AWS CloudWatch, pruebas en contenedor y gobierno EFT.**
- [`docs/diagramas/`](docs/diagramas/) — C4, diagramas de secuencia e infraestructura.

---

# Pipeline CI/CD en GitHub Actions (Evaluación Final Transversal)

El pipeline implementado en [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml) automatiza el ciclo de vida completo del microservicio en 5 etapas conectadas:

```mermaid
flowchart LR
    A["Push / PR\n(main, develop)"] --> B["Etapa 1: Calidad y Aceptación\nJUnit 5 + Cucumber BDD\nJaCoCo (100% Cobertura)"]
    B --> C["Etapa 2: Gobernanza y Seguridad\nAuditoría 14 Reglas\nSnyk + Trivy + SonarQube"]
    C --> D["Etapa 3: Contenedor Docker\nTests en Contenedor\nBuild Multi-Stage + Docker Hub"]
    D --> E["Etapa 4: Observabilidad y Cloud\nCompose + Prometheus + Grafana\nK8s + Istio + AWS CloudWatch\nPruebas Aceptación E2E"]
    E --> F["Etapa 5: Promoción Productiva\nEnvironment: production\nApproval Gate en main"]
```

### 1. Etapa de Calidad y Cobertura (`test-and-coverage`) — IE2 & IE6
- **Frameworks:** JUnit 5 y Cucumber (BDD) validando todos los flujos de negocio y endpoints.
- **Mecanismo de Interrupción (IE6):** Verificación estricta de cobertura con **JaCoCo** configurado en `pom.xml` al **100% de líneas**. Si la cobertura baja o un test falla, el pipeline aborta de inmediato.
- **Artefactos:** Publicación persistente de reportes Surefire y JaCoCo HTML.

### 2. Etapa de Cumplimiento Normativo y Seguridad (`compliance-and-security`) — IE5 & IE6
- **Auditoría Automatizada (`audit/compliance-audit.sh`):** Ejecuta 12 reglas que auditan el cumplimiento de normativas CIS Docker Benchmark, NIST SP 800-190 y OWASP (usuario no-root, sondeos de salud, límites de CPU/RAM, PodSecurityContext, ausencia de secretos en código).
- **Quality Gate Bloqueante (IE6):** Si el script de auditoría detecta violaciones críticas, finaliza con código de error 1 y detiene el pipeline protegiendo el entorno productivo.
- **Análisis Estático y Dependencias:** Configuración `sonar-project.properties` para SonarQube, escaneo Snyk/Trivy y monitoreo continuo con Dependabot.

### 3. Etapa de Construcción y Empaquetado (`docker-build`) — IE1
- **Multi-Stage Build:** Separa el entorno de compilación (Maven + Temurin 21) del runtime final.
- **Imagen Base Optimizada:** `eclipse-temurin:21-jre-alpine`, reduciendo el tamaño a <180 MB y mitigando superficie de ataque.
- **Seguridad en Runtime:** Ejecución bajo el usuario no privilegiado `appuser:appgroup` (UID/GID 10001).
- **Healthcheck Integrado:** Comprobación nativa periódica hacia `/actuator/health`.

### 4. Etapa de Despliegue Simulado y Observabilidad (`deploy-and-observability`) — IE1, IE2, IE3, IE4
- **Stack Completo de Observabilidad:** Despliegue automatizado con `docker compose up -d` levantando el microservicio, el servidor **Prometheus v2.54** y el panel **Grafana v11**.
- **Validación de Métricas en Vivo:** Verificación de `/actuator/health`, `/actuator/prometheus`, generación de tráfico sintético y comprobación del target de scrape en Prometheus.
- **Validación Kubernetes (IE2):** Verificación de sintaxis, gobernanza y anotaciones de scrape (`prometheus.io/scrape: "true"`) mediante `kubectl kustomize k8s/`.
- **Dashboard Integrado de Calidad y Despliegue (IE3):** Publicación automática en el GitHub Step Summary de las métricas clave:
  1. *Tiempo de Despliegue* (segundos totales).
  2. *Cobertura de Pruebas* (100% LINE).
  3. *Uso de CPU y Memoria JVM* (MB consumidos en Heap).
  4. *Errores Registrados* (conteo de errores HTTP 4xx/5xx).

---

# Stack de Monitoreo y Dashboards (IE1 & IE3)

### Cómo ejecutar localmente con Observabilidad completa:

```bash
# Iniciar microservicio + Prometheus + Grafana
docker compose up -d --build

# Verificar estado de los contenedores
docker compose ps
```

Acceso a las herramientas:
- **Microservicio Pagos:** `http://localhost:8080/`
- **Métricas Prometheus:** `http://localhost:8080/actuator/prometheus`
- **Servidor Prometheus:** `http://localhost:9090` (Estado de targets en `/targets`, alertas en `/alerts`)
- **Panel Grafana:** `http://localhost:3000` (Usuario: `admin` / Clave: `admin`)
  - Tablero precargado: *Microservicio Pagos - Tablero de Observabilidad y Métricas DevOps* (`pagos-observability-dashboard`).

---

# Toma de Decisiones Técnicas Informadas (IE4)

La integración de observabilidad en el ciclo de vida del software permite adoptar decisiones automatizadas y operacionales fundamentadas:

### Matriz de Decisiones Técnicas (Panel -> Decisión -> Acción):

| Panel / Métrica | Condición Observada | Decisión Técnica | Acción Operacional Ejecutada |
|---|---|---|---|
| **Tiempo de Despliegue** | Duración > 180 segundos en pipeline CI/CD. | Optimizar empaquetado y cacheo. | Habilitación de caché Maven y capas Docker optimizadas. |
| **Cobertura de Pruebas** | Cobertura JaCoCo < 100% de líneas. | Bloquear promoción a producción. | Falla de JaCoCo en `pom.xml` detiene el pipeline de inmediato. |
| **Uso de CPU y Memoria** | CPU > 70% o Memoria Heap > 80%. | Autoescalar réplicas del pod. | HPA en Kubernetes escala pods de 2 hasta 5 réplicas. |
| **Errores Registrados** | Errores HTTP 5xx > 1% o fallo en Smoke Tests. | Aislar y abortar despliegue. | Despliegue detenido y pod aislado por readinessProbe. |

---

# Políticas de Cumplimiento y Gobernanza (IE5)

### Matriz de Verificación Normativa (Política -> Herramienta -> Verificación):

| Política | Herramienta | Verificación |
|---|---|---|
| **Seguridad de Contenedores** | `audit/compliance-audit.sh` | Usuario no-root (`appuser`), HEALTHCHECK y base Alpine. |
| **Orquestación Cloud** | `kubectl kustomize k8s/` | Manifiestos K8s con requests/limits, probes, securityContext y HPA. |
| **Observabilidad** | Prometheus + Actuator | Anotaciones scrape, endpoints Actuator y reglas de alertas activas. |
| **Quality Gate Central** | SonarQube / SonarCloud | Calidad estática, cobertura, bugs y hotspots de seguridad. |
| **Protección de Ramas** | GitHub Branch Protection | Pull Requests obligatorios con aprobación y checks de estado aprobados. |
| **Protección de Secretos** | Auditoría automatizada | Escaneo regex contra tokens, credenciales y llaves privadas en repo. |

1. **Auditoría Automatizada (`audit/compliance-audit.sh`):** Ejecutable en CI/CD que valida 12 controles de seguridad y gobernanza.
2. **Políticas de Branch Protection en GitHub (`audit/branch-protection.md`):**
   - Prohibición de commits o pushes directos a `main` y `develop`.
   - Pull Requests obligatorios con aprobación de al menos 1 revisor.
   - Aprobación obligatoria de los status checks de CI/CD (`test-and-coverage`, `compliance-and-security`).
3. **Análisis Estático SonarQube (`sonar-project.properties`):** Reglas de calidad y seguridad estática integradas.

---

# Convenciones y Buenas Prácticas del Proyecto

## 1. Flujo de Trabajo y Justificación de Ramificación (Git Flow)
Comparamos **Git Flow**, **GitHub Flow** y **Trunk-Based Development** (detalle completo en [`docs/07_Estrategia_Git_y_EFT.md`](docs/07_Estrategia_Git_y_EFT.md)). Se selecciona **Git Flow** porque separa el entorno de integración continua (`develop`) del código productivo (`main`), permite aislar emergencias reales mediante ramas `hotfix/*` (ej. `hotfix/titulo-pagina`) y asegura trazabilidad mediante Pull Requests antes de cada liberación.

* **`main`:** Código productivo protegido con Branch Protection Rules y Environment `production`.
* **`develop`:** Rama base de integración continua donde convergen las nuevas funcionalidades.
* **Nomenclatura de ramas:**
  * `feature/descripcion-cambio` (desarrollo de nuevas capacidades)
  * `bugfix/ID-descripcion` (correcciones detectadas en integración)
  * `hotfix/ID-descripcion` (correcciones urgentes sobre producción)

## 2. Convenciones de Commits
Seguimos el estándar de Conventional Commits sin emojis:
* `feat:` Nueva funcionalidad o adición al proyecto.
* `fix:` Corrección del código.
* `docs:` Cambios o adiciones de la documentación.
* `chore:` Mantenimiento de configuración, dependencias o pipelines CI/CD.

---

## 3. Declaración de Uso Ético de Inteligencia Artificial (IA)

En conformidad con las políticas académicas y la guía de uso de IA de Duoc UC ([https://bibliotecas.duoc.cl/ia](https://bibliotecas.duoc.cl/ia)):

- **Herramientas utilizadas:** Asistente de IA (Gemini).
- **Alcance y aplicación:** 
  1. Apoyo en la formulación y validación de sintaxis para los flujos de trabajo de GitHub Actions (`ci-cd.yml`), configuraciones de Prometheus (`prometheus.yml`, `alerts.yml`) y tableros declarativos de Grafana (`pagos-metrics-dashboard.json`).
  2. Asistencia en la estructuración de diagramas Mermaid y tablas de trazabilidad en Markdown.
- **Validación humana:** Toda la configuración, código, lógica del microservicio, políticas de observabilidad y reglas de auditoría fueron revisadas, probadas y validadas directamente por el equipo de desarrollo, asegurando su perfecta correspondencia con los requerimientos de la evaluación.
- **Restricción estricta:** Las reflexiones individuales, análisis críticos y conclusiones fueron redactadas de manera personal y autónoma por cada integrante, sin uso de IA generativa.

---

## Reflexiones Finales e Individuales

### Evaluación Parcial N°1:
* **Sebastián Osorio:** Con esta primera entrega, en lo personal me deja con una sensación de satisfacción y optimismo, principalmente porque aprender las buenas prácticas de git, el uso correcto de las ramas y el uso de los pull request me significa una herramienta fundamental en mi repertorio para usarlo en el futuro cercano, afectando positivamente en mis futuros proyectos y en consecuencia, en la relación y convivencia con mis futuros compañeros de trabajo y mi carrera profesional.
* **Vicente Monsalves:** El proyecto está siendo interesante ya que pone a prueba lo que he aprendido en herramientas DevOps y eso representa un desafío grande al ser un nuevo proyecto, ya que pondrá a prueba qué tan bien soy capaz de ejecutar la consola de códigos y GitHub de una manera bastante distinta y más compleja a lo que anteriormente estoy acostumbrado.

### Evaluación Parcial N°2 (Encargo: Añadiéndole complejidad a nuestro pipeline):
* **Sebastián Osorio:** Bueno profe, la verdad en esta entrega reviví un miedo que no quería volver a tener: los correos y notificaciones de pipelines fallidos. Pero con la ayuda de los videos, material y por supuesto la IA no fue tan tedioso como las primeras veces que lo intenté en Introducción a DevOps. Pero también reconozco que fue gratificante una vez terminado y fue bien interesante la implementación de Snyk; es curioso la cantidad de vulnerabilidades que pueden haber, digo yo sabía que podrían haber unas cuantas, pero las más recurrentes llegaron por los lados que no me esperé. Así que, en resumen, esta entrega reforzó el conocimiento aprendido de pipelines y lo complementó con la detección de vulnerabilidades, lo que potenciará mi desempeño y capacidad laboral y profesional.
* **Vicente Monsalves:** En lo personal, durante el desarrollo de esta segunda evaluación mi trabajo estuvo enfocado principalmente en el área de pruebas automatizadas y la seguridad del microservicio. Me concentré en estructurar los casos de prueba unitarios para validar tanto las operaciones principales del servicio de pagos como las respuestas de error ante datos inválidos, asegurando que se cumpliera con el porcentaje de cobertura exigido en el pipeline. Asimismo, apoyé en la configuración y revisión del escaneo de dependencias, lo que nos permitió entender cómo se detectan alertas de seguridad y cómo las reglas de bloqueo impiden que código vulnerable pase a la etapa de despliegue. Así que, para ser más específicos, esta unidad me permitió ver la otra cara de la industria: no solo la de armar un sistema, sino la de mantenerlo en base a la constante búsqueda de vulnerabilidades o fallos de diseño antes o después de la puesta en marcha.

### Evaluación Parcial N°3 (Encargo: Observabilidad y entornos reales en DevOps):
* **Sebastián Osorio:** En esta tercera evaluación sobre observabilidad y gobernanza, el mayor aprendizaje consistió en entender que un sistema no termina cuando se despliega, sino cuando somos capaces de medir en tiempo real lo que está ocurriendo internamente. La integración de Spring Boot Actuator con Prometheus y Grafana me demostró cómo métricas como el consumo de memoria heap o la latencia en percentil 95 permiten tomar decisiones operacionales preventivas antes de que los usuarios sufran caídas. Además, la implementación del script de auditoría y las compuertas de bloqueo (Quality Gates) me reforzó la importancia de la gobernanza normativa dentro del pipeline, garantizando que ninguna versión sin límites de recursos o con configuraciones inseguras pueda llegar a producción.
* **Vicente Monsalves:** Durante esta última entrega, el foco en observabilidad y cumplimiento normativo representó una etapa fundamental para consolidar todo el flujo DevOps. Trabajar en la configuración de tableros de control con las cuatro métricas clave (tiempo de despliegue, cobertura JaCoCo, uso de CPU/RAM y tasa de errores) me permitió ver con claridad cómo la telemetría se conecta directamente con el pipeline de entrega continua. Comprobar que el pipeline es capaz de detenerse automáticamente ante fallas de cobertura o no conformidades de seguridad me dio una comprensión práctica de cómo las grandes organizaciones garantizan la resiliencia y estabilidad de sus microservicios nativos en nube.
