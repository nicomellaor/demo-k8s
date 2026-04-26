# Demo App — Laboratorio Kubernetes (k8s)

## Descripción

Este proyecto muestra el ciclo de vida completo con Kubernetes de una aplicación web simple: desde el desarrollo local hasta la contenerización y el despliegue en un clúster Kubernetes local.

---

## Flujo Completo

```
App local (Node.js + Express)
        |
   Imagen Docker (demo-app:1.0)
        |
   Registro de Minikube
        |
   Deployment de Kubernetes (2-4 replicas)
        |
   Service de Kubernetes (NodePort)
        |
   Acceso HTTP vía minikube service
```

1. **Construir la app** — Una API mínima con Express que responde en el puerto 3000.
2. **Dockerizar** — Empaquetar la app en una imagen inmutable usando un `Dockerfile`. La imagen se construye dentro del contexto Docker de Minikube para que el clúster pueda acceder a ella.
3. **Desplegar en Kubernetes** — Un manifiesto `Deployment` define cuantas replicas ejecutar y qué imagen usar. Un manifiesto `Service` expone el deployment vía HTTP.
4. **Acceder** — `minikube service demo-service` abre la app en el navegador.

---

## Qué hace Kubernetes

- **Scheduling**: Ubica los contenedores (pods) en los nodos disponibles de forma automática.
- **Replicación**: Mantiene el número deseado de replicas en ejecución en todo momento.
- **Autocuración**: Si un pod falla o se elimina, Kubernetes crea uno nuevo para restaurar el estado deseado.
- **Balanceo de carga**: El tráfico hacia el Service se distribuye entre todos los pods disponibles.
- **Escalamiento**: Las replicas pueden aumentarse o reducirse con un solo comando.

```bash
kubectl scale deployment demo-app --replicas=4
```

---

## Qué cambia en la nube

| Componente          | Local (Minikube)              | Nube (AWS / GCP / Azure)          |
|---------------------|-------------------------------|-----------------------------------|
| Registro de imágenes | Docker local en Minikube     | Docker Hub, ECR, GCR, ACR        |
| Clúster             | Minikube (nodo único)         | Clúster gestionado (EKS, GKE, AKS)|
| Tipo de Service     | NodePort                      | LoadBalancer                      |
| Ingress             | Manual / ninguno              | Load balancer, DNS y TLS en la nube|

Lo que NO cambia: el `Dockerfile`, los manifiestos YAML de Kubernetes y los comandos de `kubectl` son idénticos independientemente de dónde corra el clúster.

El único cambio necesario en el manifiesto del Service:

```yaml
type: LoadBalancer
```

El proveedor de nube provisiona automáticamente una IP pública, una entrada DNS y un balanceador de carga real.

---

## Requisitos Previos (Linux)

- Docker
- kubectl
- Minikube
- Node.js
- Git

## Inicio Rápido

```bash
# Iniciar el clúster
minikube start
eval $(minikube docker-env)

# Construir la imagen dentro de Minikube
docker build -t demo-app:1.0 .

# Desplegar
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Acceder
minikube service demo-service
```