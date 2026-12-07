# Lab 2.1 – Inspección de arquitectura y componentes de Kubernetes

Ángel Mauricio Flores Olivarez – Grupo 6V
Entorno: Kali Linux x86_64, Docker 28.5, Minikube v1.39.0 (driver docker, 4 CPU / 4 GB), Kubernetes v1.37.0, kubectl v1.37.3, CNI kindnet

En este lab se revisa qué hay dentro del clúster: los componentes del Control Plane, el recorrido de un Deployment desde el `kubectl apply` hasta que los contenedores arrancan, las IPs que reciben los Pods y la comunicación directa entre ellos sin NAT. La app es el mismo `catalog-service` del Lab 1.3, con la imagen `celestial1825/catalog-service:1.0.0` de Docker Hub.

Reporte completo: [`Reporte_Practica_2.1.pdf`](Reporte_Practica_2.1.pdf) · Manifiesto: [`demo-deployment.yaml`](demo-deployment.yaml)

## Pasos que se hicieron

**0. Clúster e imagen**

```bash
minikube start --driver=docker --cpus=4 --memory=4096
kubectl cluster-info && kubectl get nodes

cd catalog-service
./mvnw clean package -DskipTests
docker build -t celestial1825/catalog-service:1.0.0 .
docker login
docker push celestial1825/catalog-service:1.0.0
docker image rm celestial1825/catalog-service:1.0.0 && docker pull celestial1825/catalog-service:1.0.0
```

**1. Control Plane**

```bash
kubectl get pods -n kube-system -o wide
kubectl get componentstatuses
```

**2. Ciclo de vida del Deployment**

```bash
kubectl apply -f demo-deployment.yaml
kubectl rollout status deployment/core-demo-quarkus --timeout=120s
kubectl get events --sort-by='.metadata.creationTimestamp' -n default
```

**3. IPs de los Pods**

```bash
kubectl get pods -l app=core-demo -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName,STATUS:.status.phase
POD_1_NAME=$(kubectl get pods -l app=core-demo -o jsonpath='{.items[0].metadata.name}')
POD_1_IP=$(kubectl get pods -l app=core-demo -o jsonpath='{.items[0].status.podIP}')
POD_2_NAME=$(kubectl get pods -l app=core-demo -o jsonpath='{.items[1].metadata.name}')
POD_2_IP=$(kubectl get pods -l app=core-demo -o jsonpath='{.items[1].status.podIP}')
```

**4. Conectividad Pod a Pod**

```bash
kubectl exec -it $POD_2_NAME -- curl -s http://$POD_1_IP:8080/health
```

**5. ReplicaSet y jerarquía**

```bash
kubectl get replicasets -l app=core-demo
kubectl describe replicaset $(kubectl get replicasets -l app=core-demo -o jsonpath='{.items[0].metadata.name}')
kubectl get deployment,replicaset,pods -l app=core-demo
```

---

## Evidencias

### 0. Preparación

**Herramientas y clúster listo** (nodo `minikube` en `Ready`)

![cluster](01-cluster-listo.png)

**Imagen en Docker Hub**: se borra en local y se vuelve a bajar con `docker pull`

![docker hub](02-imagen-dockerhub.png)

### 1. Salida del Control Plane

**`kubectl get pods -n kube-system`**: los 8 componentes en `Running 1/1`

![kube-system](03-kube-system-pods.png)

**`kubectl get componentstatuses`**: scheduler, controller-manager y etcd en `Healthy`

![componentstatuses](04-componentstatuses.png)

| Componente | Para qué sirve |
|---|---|
| `etcd` | Base de datos del clúster: ahí se guarda todo el estado |
| `kube-apiserver` | Puerta de entrada (API REST); todo pasa por aquí |
| `kube-scheduler` | Decide en qué nodo va cada Pod |
| `kube-controller-manager` | Controladores que comparan el estado deseado con el actual y lo corrigen |
| `kube-proxy` | Reglas de red de los Services en cada nodo |
| `coredns` | DNS interno |
| `kindnet` | CNI: le da IP a cada Pod y arma la red plana |

> El `Warning` de `componentstatuses` sale porque esa API está obsoleta desde la v1.19, pero sigue respondiendo.

### 2. Eventos del Deployment

**Manifiesto usado**

![yaml](05-manifiesto-yaml.png)

**`kubectl apply` + `kubectl get events --sort-by=...`**

![eventos](06-apply-eventos.png)

Orden en que pasa todo:
1. **API Server** recibe el YAML, lo valida y lo guarda en etcd.
2. **Deployment controller** crea el ReplicaSet `core-demo-quarkus-64966899d5` y lo escala de 0 a 2 (`ScalingReplicaSet`).
3. **ReplicaSet controller** crea los 2 Pods (`SuccessfulCreate` ×2).
4. **Scheduler** asigna los Pods al nodo `minikube` (`Scheduled` ×2).
5. **Kubelet** descarga la imagen de Docker Hub (`Pulling`, luego `Pulled`): **12.2 s** el primero y **1.2 s** el segundo, porque las capas ya estaban en caché.
6. **Kubelet** crea y arranca los contenedores (`Created`, `Started`).

Los eventos de los dos Pods salen intercalados porque se procesan en paralelo. Este es el modelo declarativo: yo solo digo "quiero 2 réplicas" y los controladores hacen el resto.

### 3. Red plana

**IPs asignadas a cada Pod**

![ips](07-ips-red-plana.png)

| Pod | IP | Nodo |
|---|---|---|
| `core-demo-quarkus-64966899d5-7jnlm` (Pod 1) | 10.244.0.6 | minikube |
| `core-demo-quarkus-64966899d5-pd5fd` (Pod 2) | 10.244.0.5 | minikube |

**`curl` del Pod 2 al Pod 1 por IP directa**: responde `{"status":"UP", ...}`

![curl](08-curl-pod2-pod1.png)

El Pod 2 llegó al Pod 1 con su IP privada y el puerto del contenedor, sin Service, sin NAT y sin publicar puertos. Eso es la red plana: cualquier Pod llega a cualquier otro por su IP.

### 4. Jerarquía de objetos

**ReplicaSet**: `2 desired / 2 current / 2 ready`, `Controlled By: Deployment/core-demo-quarkus`

![replicaset](09-replicaset.png)

**`kubectl get deployment,replicaset,pods -l app=core-demo`**

![jerarquia](10-jerarquia.png)

```text
Deployment  core-demo-quarkus                    (READY 2/2)
  └─ ReplicaSet  core-demo-quarkus-64966899d5    (DESIRED 2 / CURRENT 2 / READY 2)
       ├─ Pod  core-demo-quarkus-64966899d5-7jnlm   10.244.0.6
       └─ Pod  core-demo-quarkus-64966899d5-pd5fd   10.244.0.5
```

El hash `64966899d5` (`pod-template-hash`) aparece en el nombre del ReplicaSet y en el de cada Pod; así se ve quién es dueño de quién.

---

## Problemas que salieron

- **El primer `curl` a `/health` falló con código 7 (conexión rechazada):** Quarkus tarda unos 8.6 s en arrancar y este Deployment no tiene `readinessProbe`, así que Kubernetes marca el Pod como listo antes de que la app escuche. Esperé a ver `Listening on: http://0.0.0.0:8080` en `kubectl logs` y lo repetí. Esto se arregla con las probes del Lab 2.2.
- **No había kubectl ni minikube en esta máquina:** instalé los binarios oficiales (verificados con SHA-256) en `~/.local/bin`.
