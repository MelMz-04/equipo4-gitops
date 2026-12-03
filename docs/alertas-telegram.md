# Alertas a Telegram

Las alertas de Prometheus llegan al grupo de Telegram **S-Patitas Alertas** por medio del bot
**@spatitas_alertas_bot**, incluyendo el mensaje de "resuelta".

## Cómo se conecta

```
Prometheus ── evalúa reglas ──► PrometheusRule (monitoring/alertas.yaml)
     │
     │ alerta en estado firing / resolved
     ▼
Alertmanager ── usa ──► AlertmanagerConfig (monitoring/alertmanagerconfig.yaml)
     │                         │
     │                         └─ lee el token del Secret "telegram-token" (namespace monitoring)
     ▼
API de Telegram (api.telegram.org/bot<TOKEN>/sendMessage)
     │
     ▼
Grupo "S-Patitas Alertas" (chat_id negativo)
```

| Pieza | Dónde vive | ¿Va en Git? |
|---|---|---|
| Reglas de alerta (7) | `monitoring/alertas.yaml` | Sí |
| Ruta y formato del mensaje | `monitoring/alertmanagerconfig.yaml` | Sí |
| `chat_id` del grupo | campo `chatID` del AlertmanagerConfig | Sí (no es secreto) |
| Token del bot | Secret `telegram-token`, llave `token` | **No, nunca** |

El AlertmanagerConfig se selecciona por la etiqueta `alertmanagerConfig: spatitas` y usa
`alertmanagerConfigMatcherStrategy: None` (en los values de kube-prometheus-stack) para que también
lleguen las alertas que no traen namespace, como `NodoNotReady`.

## Pasos que se hicieron

### 1. Grupo de Telegram

Se creó el grupo **S-Patitas Alertas** con los integrantes del equipo.

### 2. Bot con @BotFather

1. En Telegram, abrir **@BotFather** (cuenta verificada) y enviar `/newbot`.
2. Nombre: `S-Patitas Alertas`.
3. Usuario: `spatitas_alertas_bot` (debe terminar en `bot`).
4. BotFather devuelve el **token** del bot (formato `123456789:AA...`). Se guarda solo en el Secret.

### 3. Agregar el bot al grupo

En el grupo: *Añadir miembros* → `spatitas_alertas_bot`. Después se envía en el grupo
`/start@spatitas_alertas_bot` para que el bot reciba un mensaje del grupo.

### 4. Obtener el chat_id

```bash
curl -s "https://api.telegram.org/bot<TOKEN>/getUpdates"
```

En la respuesta se busca `"chat":{"id":-100…` y se copia ese número negativo, con todo y el signo `-`.
Si la respuesta sale vacía (`"result":[]`), se saca al bot del grupo, se vuelve a agregar y se repite el
`/start@…`.

### 5. Probar el bot sin Kubernetes

```bash
curl -s "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  -d chat_id=<CHAT_ID> -d text="Prueba S-Patitas"
```

Si el mensaje aparece en el grupo, el bot y el chat_id están bien.

### 6. Conectarlo al clúster

```bash
# Token: solo como Secret, nunca en Git
kubectl create secret generic telegram-token -n monitoring --from-literal=token='<TOKEN>'
```

El chat_id del grupo (`-5550300052`) ya está en `monitoring/alertmanagerconfig.yaml`, en el campo `chatID`.
Argo CD sincroniza el AlertmanagerConfig solo (Application `monitoring-config`).

## Verificación

```bash
# El AlertmanagerConfig existe y el Secret también
kubectl get alertmanagerconfig -n monitoring
kubectl get secret telegram-token -n monitoring

# Alertmanager cargó la configuración (debe aparecer el receiver de telegram)
kubectl port-forward -n monitoring svc/kube-prometheus-stack-alertmanager 9093:9093
# abrir http://localhost:9093/#/status

# Prueba real: provocar errores 5xx y esperar la alerta Errores5xxAltos (~5 min)
kubectl run curl --rm -it -n tienda --image=curlimages/curl:8.5.0 --restart=Never -- \
  curl -X POST 'http://svc-productos:8080/chaos?rate=0.5'
# después apagarlo con rate=0 y esperar el mensaje de RESUELTA
```

Formato del mensaje que llega:

```
🔥 ALERTA: Errores5xxAltos
Severidad: critical
Namespace: tienda
Servicio: svc-productos
svc-productos en tienda responde con 5xx el 48% de las peticiones (últimos 5 min).
```

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `getUpdates` devuelve `"result":[]` | El bot no ha recibido mensajes del grupo | Sacar y volver a agregar el bot; enviar `/start@spatitas_alertas_bot` |
| `Unauthorized` | Token mal copiado | Copiarlo de nuevo desde BotFather |
| `chat not found` | chat_id sin el `-` o bot fuera del grupo | Usar el número completo con signo |
| Alerta en Prometheus pero no llega a Telegram | Alertmanager no tomó el AlertmanagerConfig | Revisar la etiqueta `alertmanagerConfig: spatitas` y `/#/status` de Alertmanager |

## Evidencias

- `docs/img/telegram-botfather.png`: bot creado (token tapado)
- `docs/img/telegram-prueba.png`: mensaje de prueba en el grupo
- `docs/img/telegram-alerta.png`: alerta real y su mensaje de RESUELTA
