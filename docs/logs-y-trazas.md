# Logs y trazas: Alloy → Loki y Jaeger

Stack del proyecto 4: **Grafana Alloy** recolecta los logs de todos los pods y los manda a **Loki**.
Las apps mandan sus **trazas** por OpenTelemetry (OTLP) a **Jaeger**. Las dos cosas se consultan en Grafana
y se puede saltar de un log de error a su traza por el `trace_id`.

```
Pods de la tienda ── stdout (JSON con trace_id) ──► /var/log/pods en cada nodo
                                                        │
                                       Alloy (DaemonSet, 1 por nodo)
                                                        │ push
                                                        ▼
                                                  Loki :3100 (PVC nfs-csi)
                                                        │
Pods de la tienda ── OTLP gRPC :4317 ──► Jaeger collector ─► Badger (PVC nfs-csi)
                                                        │
                                                        ▼
                         Grafana: data sources Loki + Jaeger (log ⇄ traza por trace_id)
```

| Archivo | Qué es |
|---|---|
| `observabilidad/loki.yaml` | Loki single binary, ConfigMap, PVC 5 Gi, Service |
| `observabilidad/alloy.yaml` | Alloy DaemonSet + RBAC + configuración (lee `/var/log/pods` de su nodo) |
| `observabilidad/jaeger.yaml` | Jaeger all-in-one v1 con Badger en PVC 3 Gi, Services e Ingress |
| `observabilidad/grafana-datasources.yaml` | Data sources Loki y Jaeger con la correlación por `trace_id` |
| `apps-extra/observabilidad.yaml` | Application de Argo CD (se activa a mano, ver abajo) |

Persistencia: Loki y Jaeger guardan en PVC sobre `nfs-csi`, como pide el enunciado.

## Activar (cuando tienda, BD, Argo CD y Prometheus ya estén firmes)

1. Permitir que Alloy lea archivos del host (si el namespace tiene PodSecurity restringido):

```bash
kubectl label namespace monitoring pod-security.kubernetes.io/enforce=privileged --overwrite
```

2. Crear la Application (Mel, una sola vez):

```bash
kubectl apply -f apps-extra/observabilidad.yaml
kubectl get pods -n monitoring -l 'app in (loki,alloy,jaeger)' -o wide
# loki 1/1 Running, alloy 1 por nodo (3), jaeger 1/1 Running
```

3. Encender las trazas en la tienda: en `tienda/00-configmap.yaml` poner

```yaml
OTEL_EXPORTER_OTLP_ENDPOINT: "http://jaeger-collector.monitoring.svc:4317"
```

Commit y push. Argo CD actualiza el ConfigMap, pero los pods leen variables solo al arrancar:

```bash
kubectl rollout restart deployment -n tienda
```

4. En Grafana → Connections → Data sources deben aparecer **Loki** y **Jaeger**.

## Probar (lo que se muestra en la Demo 3)

**Logs (Grafana → Explore → Loki):**

```logql
{namespace="tienda"}                         # todos los logs de la tienda
{namespace="tienda", level="ERROR"}          # solo errores
{namespace="tienda", app="svc-citas"}        # un servicio
{namespace="tienda"} |= "Pedido"             # buscar texto
```

**Traza de un pedido (Grafana → Explore → Jaeger, o la UI de Jaeger):**
hacer una compra en la tienda y buscar el servicio `frontend`. La traza muestra
`frontend → svc-ordenes → svc-productos → MongoDB` con el tiempo de cada paso.

**De un log a su traza:**
1. `POST /chaos?rate=0.5` a `svc-productos` y abrir el catálogo varias veces.
2. En Loki: `{namespace="tienda", level="ERROR"}`.
3. Abrir un log: junto a `trace_id` aparece el botón **TraceID** → abre la traza en Jaeger con el span en error.

## Problemas comunes

| Síntoma | Solución |
|---|---|
| Loki o Jaeger en `CrashLoopBackOff` por `permission denied` | El initContainer hace `chown`; si el NFS tiene `root_squash`, en el servidor NFS: `chown -R 10001:10001 /srv/nfs/k8s` |
| Alloy en `Pending` / error de PodSecurity | Paso 1 (label privileged) |
| No aparecen logs en Loki | `kubectl logs -n monitoring daemonset/alloy` y buscar errores de envío |
| No aparecen trazas | Revisar que el ConfigMap tenga el endpoint y que se hizo el `rollout restart` |
| El clúster se queda sin RAM | `kubectl top nodes`; bajar `retention` o apagar la Application `observabilidad` |

## Comparación con otro stack (para la presentación)

| | Nuestro stack (proyecto 4) | Alternativa (ELK / OpenSearch) |
|---|---|---|
| Logs | Loki indexa solo etiquetas, guarda el texto comprimido → poca RAM y disco | Indexa todo el texto → búsquedas más ricas, pero mucha más RAM |
| Recolector | Alloy (uno solo para logs, métricas y trazas) | Fluent Bit / Filebeat |
| Trazas | Jaeger con Badger en PVC (sin base de datos externa) | Tempo u OpenSearch como backend |
| Consulta | Todo en Grafana junto a las métricas | Kibana / OpenSearch Dashboards aparte |
