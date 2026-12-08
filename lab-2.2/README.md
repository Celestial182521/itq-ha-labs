# Lab 2.2 – Despliegue multiservicios con health checks y rolling updates

Ángel Mauricio Flores Olivarez – Grupo 6V
Entorno: Kali Linux x86_64, Docker 28.5, Minikube v1.39.0 (driver docker), Kubernetes v1.37.0, kubectl v1.37.3, Java 25, Maven 3.10, Quarkus 3.38

En este lab se crea un segundo microservicio (`inventory-service`), se despliega junto con `catalog-service`, se configuran los 3 health checks (startup, readiness y liveness), se borra un Pod para ver la autocuración, se saca la v1.1.0 con un rolling update sin cortar el tráfico y al final se hace rollback.

Reporte completo: [`Reporte_Practica_2.2.pdf`](Reporte_Practica_2.2.pdf) · Manifiesto: [`deployment-service.yaml`](deployment-service.yaml) · [`Dockerfile`](Dockerfile) · Código: [`InventoryResource.java`](InventoryResource.java) (v1.1.0)

## Pasos que se hicieron

**1. Crear inventory-service, compilar y subir la imagen**

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:3.38.0:create \
    -DprojectGroupId=com.ecom -DprojectArtifactId=inventory-service \
    -DclassName="com.ecom.inventory.InventoryResource" -Dpath="/v1/inventory" \
    -Dextensions="rest-jackson,smallrye-health,smallrye-fault-tolerance"
cd inventory-service
./mvnw clean package -DskipTests
docker build -t celestial1825/inventory-service:1.0.0 .
docker push celestial1825/inventory-service:1.0.0
```

**2. Desplegar los dos servicios**

```bash
cd ../catalog-service
sed -i 's#<tu-usuario-dockerhub>#celestial1825#' k8s/01-deployment.yaml
kubectl apply -f k8s/01-deployment.yaml -f k8s/02-service.yaml
cd ../inventory-service
kubectl apply -f k8s/deployment-service.yaml
kubectl rollout status deployment/inventory-service --timeout=180s
kubectl get pods && kubectl get svc
```

**3. Health checks**

```bash
POD_NAME=$(kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}')
kubectl describe pod $POD_NAME | grep -E "Image:|Liveness|Readiness|Startup"
kubectl exec -it $POD_NAME -- curl -s localhost:8080/health/started
kubectl exec -it $POD_NAME -- curl -s localhost:8080/health/ready
kubectl exec -it $POD_NAME -- curl -s localhost:8080/health/live
```

**4. Autocuración**

```bash
# T2
kubectl get pods -l app=inventory-service --watch
# T1
TARGET_POD=$(kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $TARGET_POD
kubectl get events --sort-by='.metadata.creationTimestamp' | tail -20
```

**5. Rolling update a v1.1.0**

```bash
./mvnw clean package -DskipTests
docker build -t celestial1825/inventory-service:1.1.0 .
docker push celestial1825/inventory-service:1.1.0
# T1: tráfico cada segundo contra el Service
kubectl run load-gen --image=busybox -- sh -c "while true; do TS=\$(date +%H:%M:%S); RESULT=\$(wget -q -O- http://inventory-service/v1/inventory 2>&1 || echo 'error'); echo \"[\$TS] \$RESULT\"; sleep 1; done"
kubectl logs -f load-gen
# T3
kubectl set image deployment/inventory-service inventory-service=celestial1825/inventory-service:1.1.0
kubectl rollout status deployment/inventory-service
kubectl rollout history deployment/inventory-service
kubectl get rs -l app=inventory-service
```

**6. Rollback**

```bash
kubectl rollout undo deployment/inventory-service
kubectl rollout status deployment/inventory-service
kubectl rollout history deployment/inventory-service
```

---

## Evidencias

### 1. inventory-service

**Proyecto generado con Maven** (`BUILD SUCCESS`)

![build](01-build-success-inventory.png)

**`docker build`** y **`docker push`** de la 1.0.0. Dos capas salen `Mounted from celestial1825/catalog-service`: Docker Hub reusó la base de Java del lab anterior.

![build](02-docker-build-1.0.0.png)

![push](03-docker-push-1.0.0.png)

### 2. Los dos servicios desplegados (Entregable 1)

![pods y svc](04-pods-y-services.png)

| Campo del YAML | Para qué sirve |
|---|---|
| `maxSurge: 1` | Puede crear 1 Pod extra mientras actualiza |
| `maxUnavailable: 0` | Nunca quita un Pod viejo hasta que el nuevo está listo (cero downtime) |
| `resources` | requests 100m / 256Mi (mínimo), limits 500m / 512Mi (máximo) |
| Service `ClusterIP` | DNS `inventory-service`, puerto 80 → 8080 |

### 3. Health checks (Entregable 2)

![probes](05-describe-tres-probes.png)

![probes up](06-probes-responden-up.png)

| Probe | Endpoint | Si falla... |
|---|---|---|
| Startup | `/health/started` | reintenta hasta 20 veces (60 s), luego reinicia |
| Readiness | `/health/ready` | lo saca del Service (deja de recibir tráfico), no lo mata |
| Liveness | `/health/live` | reinicia el contenedor |

> El check `alive` en `/health/live` es la clase de ejemplo `MyLivenessCheck` que Quarkus genera solo.

### 4. Autocuración (Entregable 3)

**T1: se borra un Pod** / **T2: el `--watch`**

![borrar](07-t1-borrar-pod.png)

![watch](08-t2-watch-autocuracion.png)

El nuevo Pod pasa `Pending → ContainerCreating → 0/1 Running → 1/1 Running` en ~16 s. El rato que está en `0/1 Running` es el readiness: el contenedor ya corre pero todavía no recibe tráfico.

**Eventos**: `Killing` → `SuccessfulCreate` (ReplicaSet) → `Scheduled` → `Pulling` → `Pulled` → `Created` → `Started`

![eventos](09-eventos-autocuracion.png)

### 5. Rolling update a v1.1.0 (Entregable 4)

![push 1.1.0](10-build-push-1.1.0.png)

**T3: `set image` + `rollout status`**

![rolled out](11-set-image-rolled-out.png)

**T2: los Pods se reemplazan de uno en uno**

![watch rolling](12-t2-watch-rolling-update.png)

**T1: el tráfico nunca se corta** (a las 13:28:35 empieza a salir `"version":"v1.1.0"`)

![trafico](13-t1-trafico-sin-cortes.png)

Resultado: **0 errores** en todo el log del `load-gen`. Unos 10 s se alternan respuestas viejas y nuevas porque el Service reparte entre todos los Pods listos.

![v1.1.0](14-pods-responden-v1.1.0.png)

![history](15-history-y-replicasets.png)

El ReplicaSet viejo se queda en 0 réplicas (no se borra) para poder hacer rollback.

### 6. Rollback

![undo](16-rollback-undo.png)

![watch rollback](17-t2-watch-rollback.png)

![sin version](18-respuesta-sin-version.png)

El historial queda con las revisiones 2 y 3: la 1 "se vuelve" la 3. La respuesta ya no trae `version`, o sea que volvimos a la v1.0.0.

---

## Problemas que salieron

- **`Readiness probe failed: 503` en catalog-service:** su código simula una base de datos con 95 % de disponibilidad, así que a veces responde `DOWN` a propósito. Como `failureThreshold` es 2, un fallo suelto no lo saca del Service; el Pod siguió `1/1` sin reinicios.
- **Los Pods viejos salen como `Error` al terminar:** la JVM termina con código 143 cuando recibe SIGTERM. Es normal.
- **`curl` con exit code 7 después del rollback (figura 16):** `items[0]` agarró un Pod que todavía se estaba terminando. Se repitió ya sin Pods viejos y filtrando con `--field-selector=status.phase=Running` (figura 18).
- **Warning en `rollout undo`:** el undo no actualiza la anotación `last-applied-configuration` de `kubectl apply`. Si después se vuelve a aplicar el YAML, ese manda (y trae la 1.0.0, así que coincide).
