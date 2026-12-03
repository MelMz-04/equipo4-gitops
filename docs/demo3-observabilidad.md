# Demo 3 · Observabilidad (4 min) · Vale (SRE)

Lo que pide el enunciado: **provocar una falla, verla en Grafana, seguir la petición fallida en las trazas
hasta su log de error y recibir la alerta en Telegram; luego el mensaje de resuelto.**

La falla elegida: **errores 5xx en `svc-productos`**. El catálogo de la tienda deja de cargar, el frontend
registra el error con su `trace_id` y la alerta `Errores5xxAltos` llega a Telegram.

## El truco del tiempo

La alerta `Errores5xxAltos` dispara con más de 5% de errores **durante 5 minutos** (lo pide el enunciado).
La Demo 3 dura 4. Por eso la falla se provoca **antes**: al terminar el bloque "Problema y marca"
(minuto 2), así a la hora de la Demo 3 (minuto 13) la alerta ya llegó a Telegram.

| Minuto | Qué pasa |
|---|---|
| Antes de empezar | Tráfico corriendo (paso 1), pestañas abiertas (paso 0) |
| 2 | Vale termina "Problema y marca" y provoca la falla (paso 2), sin explicarla todavía |
| 2–13 | Mel (plataforma), Raúl (Demo 1), Mel (Demo 2). La alerta llega a Telegram mientras tanto |
| 13–17 | **Demo 3** (pasos 3 a 7) |
| 17–20 | Cierre. Llega el mensaje de RESUELTA y se enseña |

Plan B si algo se retrasa: escalar `svc-citas` a 0 réplicas no sirve (Argo CD lo regresa), así que se usa
el mismo `/chaos` con `rate=1` en todas las réplicas; la alerta llega igual, solo tarda.

## Paso 0 · Pestañas abiertas antes de empezar

1. La tienda: `http://equipo4.192.168.89.135.nip.io:30080`
2. Grafana → dashboard **S-Patitas · Aplicación** (rango "Last 15 minutes", refresco 10 s)
3. Grafana → **Explore** (para Loki y Jaeger)
4. Prometheus → **Alerts** (opcional, para enseñar la alerta en estado Pending → Firing)
5. Telegram con el grupo **S-Patitas Alertas**
6. Una terminal en el master (Mel la presta o comparte pantalla)

## Paso 1 · Tráfico constante (antes de la presentación)

Sin tráfico no hay errores que medir. Un pod que pide el catálogo cada medio segundo:

```bash
kubectl run trafico -n tienda --image=curlimages/curl:8.5.0 --restart=Never -- \
  sh -c 'while true; do curl -s -o /dev/null http://frontend.tienda.svc:8080/; sleep 0.5; done'
```

Al terminar: `kubectl delete pod trafico -n tienda`.

## Paso 2 · Provocar la falla (minuto 2)

`/chaos` hace que el 100% de las peticiones de cada réplica de `svc-productos` respondan 500.
Se manda a **cada réplica** (son 2):

```bash
for ip in $(kubectl get pods -n tienda -l app=svc-productos -o jsonpath='{.items[*].status.podIP}'); do
  kubectl exec -n tienda deploy/frontend -- python -c \
    "import requests; print(requests.post('http://$ip:8080/chaos?rate=1').text)"
done
```

Debe imprimir dos veces `{"chaos_rate": 1.0}`.

## Paso 3 · Verlo en la tienda y en Grafana (1 min)

- **Tienda:** recargar → "El catálogo no está disponible en este momento 😿".
- **Grafana, dashboard Aplicación:** subió **% de errores 5xx** en `svc-productos` y `frontend`;
  en "Peticiones por código HTTP" aparecen los `500` y `502`.

Qué decir: *"El tablero nos dice qué servicio falla y desde cuándo, sin entrar a ningún servidor."*

## Paso 4 · De la falla a su traza (1 min)

Grafana → Explore → **Jaeger** → Service `frontend` → Tags `error=true` → abrir una traza.
Se ve el recorrido `frontend → GET /productos (svc-productos)` y el tramo de `svc-productos` en rojo, con su tiempo.

Qué decir: *"La traza muestra por dónde pasó la petición y en qué tramo se rompió."*

## Paso 5 · De la traza a su log de error (30 s)

Desde la traza, botón **Logs for this span** (abre Loki filtrado por ese `trace_id`), o al revés:

```logql
{namespace="tienda", level="ERROR"}
```

Abrir un log → el campo `trace_id` tiene el botón **TraceID** que abre la misma traza.
El log trae `level`, `service`, `message` y `trace_id`, como pide el enunciado.

## Paso 6 · La alerta en Telegram (30 s)

Enseñar el mensaje que ya llegó:

```
🔥 ALERTA: Errores5xxAltos
Severidad: critical
Namespace: tienda
Servicio: svc-productos
```

Qué decir: *"Nadie tuvo que estar mirando el tablero: el equipo se enteró por Telegram."*

## Paso 7 · Arreglar y esperar el resuelto (30 s)

```bash
for ip in $(kubectl get pods -n tienda -l app=svc-productos -o jsonpath='{.items[*].status.podIP}'); do
  kubectl exec -n tienda deploy/frontend -- python -c \
    "import requests; print(requests.post('http://$ip:8080/chaos?rate=0').text)"
done
```

La tienda vuelve a cargar. En unos minutos (durante el cierre) llega **✅ RESUELTA: Errores5xxAltos**
y se enseña al final.

## Si el profe pide otra verificación

| Pide | Dónde |
|---|---|
| Targets UP | Prometheus → Status → Targets: 4 ServiceMonitors de `tienda` en UP |
| Las 6 alertas | Prometheus → Alerts, o `kubectl get prometheusrule -n monitoring -o yaml` |
| Logs ERROR de un servicio | Loki: `{namespace="tienda", app="svc-productos", level="ERROR"}` |
| Traza de un pedido | Hacer una compra → Jaeger → service `frontend`, operación `POST /pedido`: `frontend → svc-ordenes → svc-productos → MongoDB` |
| Alerta de negocio | Cambiar `CITAS_HORARIOS` a 3 horarios en `tienda/00-configmap.yaml`, push, `rollout restart` de `svc-citas`, agendar 3 citas → `AgendaDelDiaLlena` |
| Dónde vive el token | Secret `telegram-token` en `monitoring`; en Git solo está el nombre del Secret |
| Por qué Loki y no OpenSearch | Ver la tabla de comparación en `docs/logs-y-trazas.md` |
