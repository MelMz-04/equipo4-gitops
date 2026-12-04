# S-Patitas · repo GitOps

Tienda de mascotas con estética y citas en línea (Proyecto 4, Equipo 4, DevOps 2026, FI UNAM).

Este es el único repo que lee Argo CD. Nadie aplica estos archivos con `kubectl apply` en la demo: todo cambio entra por Git. El código de los microservicios y el pipeline de Tekton están en [equipo4-app](https://github.com/MelMz-04/equipo4-app).

**Tekton construye, Argo CD despliega, Prometheus vigila y Telegram avisa.**

- Documentación completa: [docs/Documentacion_SPatitas_Equipo4.pdf](docs/Documentacion_SPatitas_Equipo4.pdf)
- Presentación: [docs/S-Patitas-presentacion.pdf](docs/S-Patitas-presentacion.pdf)

## Diagrama de arquitectura

![Arquitectura de S-Patitas](docs/img/arquitectura.png)

Arriba, el recorrido de una petición; al centro, la observabilidad; abajo, el flujo de CI/CD. El desarrollador solo hace `git push`: Tekton prueba, construye y publica la imagen con el SHA del commit, actualiza el tag en este repo, y Argo CD es el único que toca el clúster.

## Estructura

```
infra/          storageclass.yaml (nfs-csi)
apps/           Applications de Argo CD (spatitas-tienda, monitoring, monitoring-config) + Ingress de Argo CD
apps-extra/     Application observabilidad (Loki, Alloy, Jaeger)
tienda/         kustomization, ConfigMap, MongoDB (StatefulSet + 20 productos), 4 Deployments + Services, Ingress
monitoring/     values.yaml (kube-prometheus-stack), ServiceMonitors, alertas, AlertmanagerConfig, dashboards/
observabilidad/ Loki, Alloy, Jaeger y datasources de Grafana
docs/           documentación, presentación, evidencias y guías por tema
```

## Accesos

| Qué | URL |
|---|---|
| Tienda | `http://equipo4.192.168.89.135.nip.io:30080` |
| Grafana | `http://grafana.equipo4.192.168.89.135.nip.io:30080` |
| Argo CD | `http://argocd.equipo4.192.168.89.135.nip.io:30080` |
| Jaeger | `http://jaeger.equipo4.192.168.89.135.nip.io:30080` |

Se entra por el NodePort 30080 de ingress-nginx, con nip.io para tener un host por servicio sin DNS.

## Versiones instaladas

Antes de instalar revisamos la matriz de compatibilidad de Tekton, Argo CD y kube-prometheus-stack contra Kubernetes v1.31.14.

| Componente | Versión |
|---|---|
| Sistema operativo de los nodos | Rocky Linux 9 |
| Kubernetes (kubeadm, kubelet, kubectl) | v1.31.14 |
| Runtime | containerd |
| Red de pods | Flannel |
| Almacenamiento | NFS CSI, StorageClass `nfs-csi` (Retain) |
| Ingress | ingress-nginx, NodePort 30080 |
| Argo CD | v3.6.4 |
| Tekton Pipelines | v1.15.0 |
| Kaniko | v1.19.0 |
| kube-prometheus-stack (chart) | 94.4.1 |
| Loki | 3.3.2 |
| Grafana Alloy | v1.5.1 |
| Jaeger all-in-one | 1.62.0 |
| MongoDB | 4.4.29 |
| Python / Flask / gunicorn | 3.12 / 3.0.3 / 23.0.0 |
| OpenTelemetry SDK / instrumentación | 1.45.2 / 0.66b2 |

## Cómo reproducir la instalación

### 1. Clúster (opción A: VMs nuevas con kubeadm)

3 máquinas con Rocky Linux 9: `k8s-master` 192.168.89.135 (control plane y servidor NFS), `k8s-worker1` 192.168.89.137 y `k8s-worker2` 192.168.89.136. En cada nodo:

```bash
swapoff -a && sed -i '/ swap / s/^/#/' /etc/fstab
setenforce 0
modprobe overlay && modprobe br_netfilter
sysctl --system          # net.ipv4.ip_forward y bridge-nf-call-iptables = 1
dnf install -y containerd.io kubelet-1.31.14 kubeadm-1.31.14 kubectl-1.31.14
# containerd con SystemdCgroup = true
systemctl enable --now containerd kubelet
```

En el master:

```bash
kubeadm init --control-plane-endpoint=k8s-master --pod-network-cidr=10.244.0.0/16
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

En cada worker, el `kubeadm join ...` que imprime el init. Después: servidor NFS en el master exportando `/srv/nfs/k8s`, driver NFS CSI, `kubectl apply -f infra/storageclass.yaml` e ingress-nginx en el NodePort 30080.

### 2. Secrets (se crean a mano, NUNCA en Git)

```bash
kubectl create namespace tienda
kubectl create secret generic spatitas-secrets -n tienda \
  --from-literal=MONGO_ROOT_USER=admin \
  --from-literal=MONGO_ROOT_PASSWORD='CAMBIAR' \
  --from-literal=MONGO_URI='mongodb://admin:CAMBIAR@mongodb-0.mongodb.tienda.svc.cluster.local:27017/?authSource=admin' \
  --from-literal=FLASK_SECRET_KEY="$(openssl rand -hex 32)"

kubectl create namespace monitoring
kubectl create secret generic telegram-token -n monitoring --from-literal=token='TOKEN_DEL_BOT'
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin --from-literal=admin-password='CAMBIAR'
```

La contraseña de Mongo tiene que ser la misma en `MONGO_ROOT_PASSWORD` y dentro de `MONGO_URI`. Los Secrets del pipeline (`docker-credentials` y `github-token`) están en el README de equipo4-app.

### 3. Argo CD y aplicaciones

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml
kubectl apply -f apps/argocd-ingress.yaml
kubectl apply -f apps/ -f apps-extra/      # el único apply; desde aquí Argo CD sincroniza solo
```

### 4. Pipeline

Tekton Pipelines, Triggers y la carpeta `tekton/` de [equipo4-app](https://github.com/MelMz-04/equipo4-app), con el webhook de GitHub por smee.io.

### 5. Verificar

```bash
kubectl get nodes -o wide                  # 3 nodos Ready
kubectl get applications -n argocd         # todas Synced / Healthy
kubectl get pods,pvc -n tienda             # mongodb-0 Running, PVC Bound
kubectl get pods,pvc -n monitoring         # prometheus, alertmanager, grafana, loki, alloy, jaeger Running
```

## Observabilidad

- **Métricas:** cada servicio expone `/metrics` (`http_requests_total` con etiqueta `code`, `http_request_duration_seconds` y métricas de negocio). Un ServiceMonitor por servicio.
- **Dashboards:** Aplicación, Negocio e Infraestructura en `monitoring/dashboards/`, cargados por el sidecar de Grafana.
- **Alertas (7):** MicroservicioCaido, PodReiniciandose, NodoNotReady, DiscoNodoAlto, VolumenNFSAlto, Errores5xxAltos (más de 5% durante 5 minutos) y AgendaDelDiaLlena (negocio).
- **Telegram:** AlertmanagerConfig con `telegramConfigs` y `sendResolved: true`; solo manda las alertas con `equipo: spatitas`. Ver [docs/alertas-telegram.md](docs/alertas-telegram.md).
- **Logs y trazas:** Alloy (DaemonSet) → Loki, OpenTelemetry → Jaeger, enlazados por `trace_id`. Ver [docs/logs-y-trazas.md](docs/logs-y-trazas.md).

## Evidencias

| Qué | Captura |
|---|---|
| Argo CD Synced / Healthy | [01](docs/evidencias/01-argocd-synced-healthy.jpg) · [02](docs/evidencias/02-argocd-monitoring-synced.jpg) · [03](docs/evidencias/03-argocd-arbol-tienda.jpg) |
| PipelineRun exitoso lanzado por el webhook | [04](docs/evidencias/04-pipelinerun-succeeded.jpg) · [05](docs/evidencias/05-webhook-smee.png) |
| Targets UP | [06](docs/evidencias/06-targets-up.jpg) |
| Mensaje de Telegram (alerta y resuelta) | [07](docs/evidencias/07-telegram-alerta-y-resuelta.jpg) · [08](docs/evidencias/08-telegram-microservicio-caido.jpg) |
| Dashboards | [09](docs/evidencias/09-dashboard-aplicacion.jpg) · [10](docs/evidencias/10-dashboard-negocio.png) · [11](docs/evidencias/11-dashboard-infraestructura.png) |
| Trazas | [12](docs/evidencias/12-jaeger-trazas.jpg) |
| Persistencia después de borrar mongodb-0 | [13](docs/evidencias/13-persistencia-y-v12.jpg) |

![Argo CD Synced y Healthy](docs/evidencias/01-argocd-synced-healthy.jpg)
![PipelineRun exitoso](docs/evidencias/04-pipelinerun-succeeded.jpg)
![Targets UP](docs/evidencias/06-targets-up.jpg)
![Telegram](docs/evidencias/07-telegram-alerta-y-resuelta.jpg)

## Pruebas de la rúbrica

```bash
# Persistencia: borrar el pod de la BD y ver que los pedidos siguen
kubectl delete pod mongodb-0 -n tienda

# Self-heal: escalar a mano y ver que Argo CD lo regresa a lo que dice Git
kubectl scale deployment frontend -n tienda --replicas=0
kubectl get pods -n tienda -w

# Falla controlada para la Demo 3: guía en docs/demo3-observabilidad.md
```

## Equipo

| Integrante | Rol |
|---|---|
| Chavez Serna Joana Valeria | SRE / Observabilidad |
| Damián Magaña Raúl de Jesús | Desarrollo / CI |
| Matias Zavala Melissa Maruuati | Plataforma / CD |
