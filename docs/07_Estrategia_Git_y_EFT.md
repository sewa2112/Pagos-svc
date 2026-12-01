# Estrategia de Ramificacion, Service Mesh (Istio), AWS CloudWatch y Gobierno de Despliegue (EFT)

Este documento consolida los componentes arquitectonicos, de gobernanza y de control de versiones exigidos para la **Evaluacion Final Transversal (EFT — DOY0101 Ingenieria DevOps)**.

---

## 1. Modelos de Ramificacion y Justificacion Tecnica (IE1, IE2, IE5)

En entornos colaborativos en la nube existen tres modelos principales de ramificacion sobre Git:

| Modelo | Estructura de Ramas | Ventajas en Cloud / CI-CD | Desventajas / Riesgos | Escenario Recomendado |
|---|---|---|---|---|
| **Git Flow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Aisla desarrollo continuo (`develop`) de codigo productivo (`main`); soporta correcciones de emergencia (`hotfix/*`) y trazabilidad formal por entregas. | Mayor cantidad de ramas activas y merges que gestionar frente a flujos lineales. | Proyectos con entregas planificadas, multiples entornos y controles estrictos de calidad antes de produccion. |
| **GitHub Flow** | `main` + ramas efimeras `feature/*` con Pull Requests | Flujo simple y rapido; despliega continuamente cada PR aprobado hacia `main`. | No separa integracion previa (`develop`) de produccion; requiere cobertura de rollback muy madura. | Equipos con despliegue continuo puro (Continuous Deployment) varias veces al dia. |
| **Trunk-Based Development (TBD)** | Rama unica `main` (trunk) con commits pequenos o ramas de horas | Integracion continua real, minimos conflictos de merge, ideal para *feature flags*. | Alto riesgo si faltan pruebas automatizadas exhaustivas o si hay desarrolladores con distinta experiencia. | Equipos senior con alta automatizacion de *feature toggles* y suites de tests instantaneas. |

### Por que el proyecto `Pagos-svc` adopta Git Flow:
1. **Aislamiento entre integracion y produccion:** `develop` recibe la integracion continua de las distintas funcionalidades (`feature/*`), mientras `main` representa exclusivamente codigo verificado y listo para produccion.
2. **Respuesta controlada ante incidentes (`hotfix/*`):** Permite corregir fallas en produccion sin arrastrar codigo inacabado desde `develop` (evidenciado en el flujo `hotfix/titulo-pagina`).
3. **Trazabilidad normativa:** Para un microservicio financiero (Pagos — ViajaMejor), cada promocion hacia `main` exige Pull Request, validacion automatizada de CI/CD, analisis de seguridad y aprobacion explicita antes del despliegue productivo.

---

## 2. Service Mesh con Istio (`k8s/istio.yaml`) — IE12

Para gobernar el trafico de red, la seguridad entre microservicios y la telemetria sin modificar la logica Java de negocio, se incorporan los recursos declarativos de **Istio**:

1. **`Gateway` (`pagos-gateway`):** Punto de entrada gestionado en el borde del namespace `pagos-system` por el `istio-ingressgateway`.
2. **`VirtualService` (`pagos-virtualservice`):**
   - Enruta las rutas `/api/pagos`, `/actuator`, `/swagger-ui` y `/v3/api-docs` hacia el servicio `pagos-svc` (subset `v1`).
   - Implementa **resiliencia de red**: `timeout: 5s` y reintentos automaticos (`attempts: 3`, `perTryTimeout: 2s`) ante errores `5xx` o fallos de conexion.
3. **`DestinationRule` (`pagos-destinationrule`):**
   - Balanceo `ROUND_ROBIN` sobre las replicas del despliegue.
   - **mTLS (`ISTIO_MUTUAL`):** Cifrado y autenticacion mutua entre proxies Envoy del mesh.
   - **Circuit Breaker (`outlierDetection`):** Expulsa temporalmente del balanceo durante `30s` a cualquier pod que acumule 5 errores `5xx` consecutivos.
4. **`PeerAuthentication` & `Telemetry`:** Define politica `PERMISSIVE` para compatibilidad con el scrape de Prometheus y exporta metricas `REQUEST_COUNT` y `REQUEST_DURATION` etiquetadas por servicio.

---

## 3. Integracion con AWS CloudWatch (`monitoring/cloudwatch/`) — IE12

Para complementar la observabilidad en entornos cloud de AWS (ECS/EKS), el proyecto incluye artefactos declarativos en `monitoring/cloudwatch/`:

1. **`cloudwatch-agent-config.json`:**
   - Recoleccion de metricas de infraestructura (CPU, memoria) cada 60 segundos bajo el namespace `ViajaMejor/Pagos`.
   - Integracion **Embedded Metric Format (EMF)** para ingestar metricas Prometheus (`http_server_requests_seconds_count`, `jvm_memory_used_bytes`, `process_cpu_usage`) desde `/actuator/prometheus`.
   - Envio centralizado de logs estructurados (incluyendo `traceId` y `spanId`) hacia el Log Group `/viajamejor/pagos-svc/application`.
2. **`cloudwatch-dashboard.json`:** Tablero JSON como codigo con graficos de CPU/Heap JVM, errores HTTP 500 vs HTTP 200 y consultas de **CloudWatch Logs Insights**.
3. **`cloudwatch-alarms.json`:** Definicion de alarmas `ViajaMejor-Pagos-HighCPU` (> 70% promedio) y `ViajaMejor-Pagos-HTTP5xxErrors` (>= 1 error 500 en 60s).

---

## 4. Pruebas en Contenedor, Aceptacion y Gobierno en GitHub (IE7, IE8, IE13)

1. **Pruebas Unitarias dentro del Contenedor (`Dockerfile`):**
   - Se incorpora la etapa `FROM build AS test` ejecutando `mvn -B test` dentro del entorno contenedorizado, validada explicitamente mediante `docker build --target test` en la Etapa 3 del pipeline.
2. **Publicacion en Docker Hub (`ci-cd.yml`):**
   - El pipeline autentica mediante `docker/login-action@v3` y publica la imagen versionada cuando `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` estan definidos en GitHub Secrets.
3. **SonarQube / SonarCloud (`ci-cd.yml` + `sonar-project.properties`):**
   - En Etapa 2 se integra `SonarSource/sonarcloud-github-action@master` activado mediante `SONAR_TOKEN`.
4. **Pruebas de Aceptacion antes de Produccion:**
   - **BDD (Cucumber):** Ejecucion explicita de `CucumberRunnerTest` validando escenarios funcionales en lenguaje Gherkin (`pagos.feature`).
   - **Aceptacion E2E en Contenedor:** Pruebas HTTP CRUD completas (`GET`, `POST`, `PUT`, `DELETE`) sobre `/api/pagos` y verificacion `/actuator/health` antes de promover.
5. **Aprobaciones de Despliegue (`environment: production`):**
   - La Etapa 5 (`promote-production`) se ejecuta unicamente sobre `main` y esta vinculada al entorno `production` de GitHub.
   - Configuracion recomendada en GitHub web: `Settings -> Environments -> production -> Required reviewers` (minimo 1 aprobador) y `Settings -> Branches -> Branch protection rules` para `main`.
