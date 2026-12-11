# ITQ – Alta Disponibilidad: Laboratorios Unidades 1 y 2

Alumno: celestial1825 · Entorno: Raspberry Pi 5 (Ubuntu 24.04, ARM64), Java 25, Quarkus 3.38

## Lab 1.1 – Medir baseline (sin resiliencia) → [`lab-1.1/`](lab-1.1/)

| Archivo | Contenido |
|---|---|
| `01-resumen-disponibilidad.png` | Resumen de las 200 solicitudes |
| `02-health-checks.png` | `/health`, `/ready`, `/live` validados a mano con curl |
| `03-respuestas-lentas.png` | Respuestas lentas (> 2.5 s) |
| `availability-baseline.txt` | Salida completa de `test-availability.sh` |
| `interpretacion.txt` | Interpretación de resultados |
| `Reporte_Practica_1.1.pdf` | Reporte completo |

Disponibilidad baseline: **0.68** (136 OK / 64 HTTP 500).

## Lab 1.2 – Patrones de resiliencia → [`lab-1.2/`](lab-1.2/)

`CatalogResource.java` con `@Timeout(800)`, `@Retry(maxRetries=2, delay=150)`,
`@CircuitBreaker(requestVolumeThreshold=10, failureRatio=0.7, delay=5000)` y `@Fallback(getCatalogFallback)`.

| Archivo | Contenido |
|---|---|
| `01-compilacion-mvnw.png` | `./mvnw compile` → BUILD SUCCESS |
| `02-prueba-degraded-cache.png` | Respuestas `DEGRADED_CACHE` / `SUCCESS` |
| `03-resumen-disponibilidad.png` | 200/200 HTTP 200, disponibilidad 1.0 |
| `04-analisis-1.1-vs-1.2.png` | Comparación Lab 1.1 vs Lab 1.2 |
| `diff-catalog.txt` | Diff de `CatalogResource.java` |
| `resilience-sample.txt` | Salida de `test-availability.sh` con patrones |
| `availability-baseline.txt` | Baseline de 1.1 usado para comparar |
| `Reporte_Practica_1.2.pdf` | Reporte completo |

| Métrica | Lab 1.1 | Lab 1.2 |
|---|---|---|
| Disponibilidad | 0.68 | **1.00** |
| Errores HTTP 500 | 64 | 0 |
| Latencia máx. | 3.03 s | 1.43 s |
| Latencia promedio | 0.574 s | 0.358 s |

## Lab 1.3 – De Docker a Kubernetes local → [`lab-1.3/`](lab-1.3/)

Imagen `celestial1825/catalog-service:1.0.0` publicada en Docker Hub y desplegada en Minikube
con `k8s/01-deployment.yaml` (readiness `/ready`, liveness `/live`) y `k8s/02-service.yaml`.
Script del flujo completo: `catalog-service/lab-1.3.sh {build|deploy|check|clean}`.
Evidencias y explicación técnica en [`lab-1.3/README.md`](lab-1.3/README.md).
Reporte completo: [`lab-1.3/Reporte_Practica_1.3.pdf`](lab-1.3/Reporte_Practica_1.3.pdf).

## Lab 2.1 – Arquitectura y componentes de Kubernetes → [`lab-2.1/`](lab-2.1/)

Entorno: Kali Linux x86_64, Minikube v1.39.0, Kubernetes v1.37.0. Deployment `core-demo-quarkus` (2 réplicas)
con la imagen `celestial1825/catalog-service:1.0.0` ([`demo-deployment.yaml`](lab-2.1/demo-deployment.yaml)).

| Archivo | Contenido |
|---|---|
| `03-kube-system-pods.png` | Componentes del Control Plane en `Running` |
| `04-componentstatuses.png` | scheduler, controller-manager y etcd en `Healthy` |
| `06-apply-eventos.png` | Eventos: ScalingReplicaSet → SuccessfulCreate → Scheduled → Pulling → Created → Started |
| `07-ips-red-plana.png` | IPs de los Pods (10.244.0.5 / 10.244.0.6) |
| `08-curl-pod2-pod1.png` | `curl` Pod 2 → Pod 1 por IP directa: `{"status":"UP"}` |
| `10-jerarquia.png` | Deployment → ReplicaSet → Pods |
| `Reporte_Practica_2.1.pdf` | Reporte completo |

Explicación y resto de capturas en [`lab-2.1/README.md`](lab-2.1/README.md).

## Lab 2.2 – Multiservicios, health checks y rolling updates → [`lab-2.2/`](lab-2.2/)

Nuevo microservicio `inventory-service` (imagen `celestial1825/inventory-service:1.0.0` y `:1.1.0`) desplegado
junto a `catalog-service`, con startup/readiness/liveness probes y estrategia `RollingUpdate`
(`maxSurge: 1`, `maxUnavailable: 0`) ([`deployment-service.yaml`](lab-2.2/deployment-service.yaml)).

| Archivo | Contenido |
|---|---|
| `04-pods-y-services.png` | catalog-service + inventory-service (x2) en `Running` con sus Services |
| `05-describe-tres-probes.png` | Startup, Readiness y Liveness en el `describe` del Pod |
| `09-eventos-autocuracion.png` | Pod borrado → Killing → SuccessfulCreate → Scheduled → Started |
| `11-set-image-rolled-out.png` | Rolling update a v1.1.0: `successfully rolled out` |
| `13-t1-trafico-sin-cortes.png` | Tráfico cada segundo durante el update: 0 errores |
| `16-rollback-undo.png` | `rollout undo` de regreso a v1.0.0 |
| `Reporte_Practica_2.2.pdf` | Reporte completo |

Explicación y resto de capturas en [`lab-2.2/README.md`](lab-2.2/README.md).

## Lab 2.3 – Configuración externa y escalamiento automático → [`lab-2.3/`](lab-2.3/)

ConfigMap `inventory-config` y Secret `inventory-secrets` inyectados como variables de entorno en `inventory-service`,
addon `metrics-server` y HPA `inventory-hpa` (2 a 6 réplicas, objetivo 50 % de CPU) ([`hpa.yaml`](lab-2.3/hpa.yaml)).

| Archivo | Contenido |
|---|---|
| `01-configmap-y-secret.png` | `kubectl get configmap,secret` |
| `05-env-inyectadas.png` | Variables del ConfigMap y Secret dentro del Pod |
| `06-metrics-server-top-pods.png` | `kubectl top pods` con CPU y memoria |
| `08-t1-hpa-escalando.png` | HPA en 107 %/50 %: réplicas 2 → 4 → 5 |
| `12-logs-generador-completo.png` | Generador: HTTP 200 y 52,789 peticiones sin errores |
| `13-t1-hpa-reduce-a-2.png` | Sin carga: regreso a 2 réplicas tras la estabilización |
| `Reporte_Practica_2.3.pdf` | Reporte completo |

Explicación y resto de capturas en [`lab-2.3/README.md`](lab-2.3/README.md).

## Código → [`catalog-service/`](catalog-service/)

Código fuente del servicio con los patrones de resiliencia aplicados
(ver `src/main/java/com/ecom/catalog/CatalogResource.java`).
