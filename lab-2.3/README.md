# Lab 2.3 – Configuración externa y escalamiento automático

Ángel Mauricio Flores Olivarez – Grupo 6V
Entorno: Kali Linux x86_64, Minikube v1.39.0 (driver docker), Kubernetes v1.37.0, kubectl v1.37.3, addon metrics-server v0.9.0

En este lab la configuración de `inventory-service` sale de la imagen a un **ConfigMap** y un **Secret**, se inyecta como variables de entorno y se agrega un **HPA** que escala de 2 a 6 réplicas según la CPU. Se generó carga para verlo escalar y luego regresar a 2.

Reporte completo: [`Reporte_Practica_2.3.pdf`](Reporte_Practica_2.3.pdf) · Manifiestos: [`config-secrets.yaml`](config-secrets.yaml) · [`deployment-service.yaml`](deployment-service.yaml) · [`hpa.yaml`](hpa.yaml) · [`load-generator.yaml`](load-generator.yaml)

> Los valores de `config-secrets.yaml` (`ProdSecure2026!`, `sk_live_abc123def456`) son los datos de ejemplo del manual, no credenciales reales.

## Pasos que se hicieron

**1. ConfigMap y Secret**

```bash
kubectl apply -f config-secrets.yaml
kubectl get configmap,secret
kubectl get secret inventory-secrets -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

**2 y 3. Inyectar y verificar**

```bash
kubectl apply -f deployment-service.yaml
kubectl rollout status deployment/inventory-service --timeout=180s
POD_NAME=$(kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD_NAME -- env | grep -E "APP_|LOG_|DB_"
```

**4. Metrics Server**

```bash
minikube addons enable metrics-server
kubectl top pods
```

**5. HPA**

```bash
kubectl apply -f hpa.yaml
kubectl get hpa inventory-hpa
```

**6. Carga (3 terminales)**

```bash
# T1
kubectl get hpa inventory-hpa --watch
# T2
kubectl get pods -l app=inventory-service --watch
# T3
kubectl create -f load-generator.yaml
kubectl wait --for=condition=Ready pod/inventory-load-gen --timeout=90s
kubectl logs -f inventory-load-gen
# al final
kubectl describe hpa inventory-hpa
kubectl delete pod inventory-load-gen
```

---

## Evidencias

### 0. Punto de partida (lo que quedó de la 2.2)

![inicio](00-punto-de-partida.png)

### 1. ConfigMap y Secret (Entregable 1)

![configmap y secret](01-configmap-y-secret.png)

**base64 no es cifrado:** el `describe` del Secret solo enseña el tamaño, pero con `base64 -d` sale la contraseña.

![base64](02-describe-y-base64.png)

### 2. Inyección en el Deployment

![apply](03-apply-deployment-env.png)

Los Pods se recrean (rolling update) porque las variables de entorno solo se leen al arrancar el contenedor:

![pods reinician](04-t2-pods-reinician.png)

### 3. Variables dentro del Pod (Entregable 2)

![env](05-env-inyectadas.png)

> Las `CATALOG_SERVICE_*` también coinciden con el grep (por "cata**LOG_**"): Kubernetes las inyecta solo con la IP y puerto de cada Service existente.

### 4. Metrics Server (Entregable 3)

![top pods](06-metrics-server-top-pods.png)

### 5. HPA

![hpa](07-hpa-creado.png)

El % es sobre el **request** de CPU (100m): el objetivo de 50% son 50m por Pod.
Fórmula: `réplicas = ceil(actuales × CPU actual / objetivo)`, con 10 % de tolerancia.

### 6. Escalamiento bajo carga (Entregable 4)

**T1: HPA** → `107%/50%`, réplicas **2 → 4 → 5**

![hpa escalando](08-t1-hpa-escalando.png)

**T2: Pods nuevos**

![pods escalando](09-t2-pods-escalando.png)

**Durante la carga: 5 Pods en Running**

![top durante carga](10-top-pods-durante-carga.png)

**Generador**: HTTP 200 al inicio, 52,789 peticiones en 180 s y `Carga finalizada sin errores detectados`

![t3](11-t3-logs-generador.png)

![logs completos](12-logs-generador-completo.png)

- Primero subió a 4 y no a 5 porque el HPA por defecto solo puede **duplicar** réplicas cada 15 s.
- Con 5 Pods el promedio quedó en 47–55 %, dentro de la tolerancia, así que no llegó a 6.

### 7. Reducción sin carga (Entregable 5)

La CPU cae a 1–2 % pero las réplicas se quedan en 5 unos **5 minutos** (ventana de estabilización) y luego bajan de golpe a 2.

![hpa baja](13-t1-hpa-reduce-a-2.png)

![pods bajan](14-t2-pods-reduce-a-2.png)

![describe hpa](15-describe-hpa-eventos.png)

---

## Problemas que salieron

- **Pods en `Unknown` al prender minikube:** el kubelet todavía no reportaba los contenedores detenidos; volvieron solos a `1/1 Running`.
- **El `rollout status` de metrics-server se cortó a los 180 s:** bajar su imagen tardó 3 min 49 s por la red. Después quedó `1/1` sin hacer nada.
- **`busybox:1.37` se pre-descargó** con `minikube image pull` para que el `kubectl wait --timeout=90s` no fallara por la red lenta.
- **El HPA no llegó a 6:** comportamiento esperado, con 5 Pods el promedio ya estaba cerca del 50 %.
