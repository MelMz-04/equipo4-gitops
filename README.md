# S-Patitas · repo GitOps

Lo único que lee Argo CD. En la demo nadie aplica estos archivos con `kubectl apply`: todo cambio entra por Git.

```
infra/         storageclass.yaml (nfs-csi)
apps/          Applications de Argo CD (tienda, monitoring, monitoring-config) + Ingress de Argo CD
tienda/        kustomization, ConfigMap, MongoDB (StatefulSet + 20 productos), 4 Deployments + Services, Ingress
monitoring/    values.yaml (kube-prometheus-stack), ServiceMonitors, alertas, AlertmanagerConfig, dashboards/
docs/          documentación por tema (alertas-telegram.md) e img/ con capturas
```

## Accesos

| Qué | URL |
|---|---|
| Tienda | `http://equipo4.IP_NODO.nip.io:30080` |
| Grafana | `http://grafana.equipo4.IP_NODO.nip.io:30080` |
| Argo CD | `http://argocd.equipo4.IP_NODO.nip.io:30080` |

`IP_NODO` = IP del adaptador "Solo anfitrión" de un nodo. Se entra por el NodePort 30080 de ingress-nginx.

## Antes de subir: reemplazar los marcadores

| Marcador | Dónde | Ejemplo |
|---|---|---|
| `DOCKERHUB_USUARIO` | `tienda/kustomization.yaml`, `tienda/2*.yaml` | `raulq` |
| `GITHUB_USUARIO` | `apps/*.yaml` | `melmz` |
| `IP_NODO` | `tienda/30-ingress.yaml`, `apps/argocd-ingress.yaml`, `monitoring/values.yaml` | `192.168.56.10` |
| `VERSION_DEL_CHART` | `apps/monitoring.yaml` | versión compatible con el clúster |

```bash
grep -rl DOCKERHUB_USUARIO tienda | xargs sed -i 's/DOCKERHUB_USUARIO/USUARIO_REAL/g'
grep -rl GITHUB_USUARIO apps | xargs sed -i 's/GITHUB_USUARIO/USUARIO_REAL/g'
grep -rl IP_NODO tienda apps monitoring | xargs sed -i 's/IP_NODO/192.168.56.10/g'
```

## Secrets (se crean a mano, NUNCA en Git)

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

La contraseña de Mongo tiene que ser la misma en `MONGO_ROOT_PASSWORD` y dentro de `MONGO_URI`.

## Orden de instalación

1. Clúster con 3 nodos Ready, `nfs-csi` e ingress-nginx (`infra/`).
2. Secrets de arriba.
3. Argo CD (zip tekton-argocd, paso 5) y `kubectl apply -f apps/argocd-ingress.yaml`.
4. `kubectl apply -f apps/` → el **único** apply del proyecto; desde aquí Argo CD sincroniza solo.
5. Verificar:

```bash
kubectl get applications -n argocd        # tienda, monitoring, monitoring-config: Synced / Healthy
kubectl get pods,pvc -n tienda            # mongodb-0 Running, PVC Bound
kubectl get pods,pvc -n monitoring        # prometheus, alertmanager, grafana Running
```

## Observabilidad

- **Métricas:** cada servicio expone `/metrics` (`http_requests_total` con etiqueta `code`, `http_request_duration_seconds`, métricas de negocio). Un ServiceMonitor por servicio.
- **Alertas (7):** MicroservicioCaido, PodReiniciandose, NodoNotReady, DiscoNodoAlto, VolumenNFSAlto, Errores5xxAltos y AgendaDelDiaLlena (negocio). `Errores5xxAltos` usa `for: 1m` para que la demo no tarde; en producción serían 5 minutos.
- **Telegram:** ver [docs/alertas-telegram.md](docs/alertas-telegram.md).
- **Dashboards:** `monitoring/dashboards/` (aplicación y negocio como ConfigMap + JSON; infraestructura exportado de Grafana).

## Pruebas de la rúbrica

```bash
# Persistencia: hacer un pedido, borrar el pod de la BD y ver que el pedido sigue
kubectl delete pod mongodb-0 -n tienda
kubectl exec -n tienda mongodb-0 -- mongo -u admin -p 'CAMBIAR' --authenticationDatabase admin \
  spatitas --quiet --eval 'db.ordenes.find().count()'

# Self-heal: escalar a mano y ver que Argo CD lo regresa a lo que dice Git
kubectl scale deployment frontend -n tienda --replicas=5
kubectl get deployment frontend -n tienda -w

# Demo 3: 50% de errores 5xx en productos → alerta en ~2 min
kubectl run curl --rm -it -n tienda --image=curlimages/curl:8.5.0 --restart=Never -- \
  curl -X POST 'http://svc-productos:8080/chaos?rate=0.5'
# Generar tráfico (abrir el catálogo varias veces) y para apagarlo: rate=0

# Alerta de negocio: con 3 horarios en CITAS_HORARIOS (tienda/00-configmap.yaml) se llena rápido
```

## Versiones instaladas

| Componente | Versión |
|---|---|
| Kubernetes | (llenar) |
| nfs-csi | (llenar) |
| ingress-nginx | (llenar) |
| Argo CD | (llenar) |
| Tekton Pipelines / Triggers / Interceptors | (llenar) |
| kube-prometheus-stack | (llenar) |
| MongoDB | 4.4.29 |
