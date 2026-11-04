# 10. Implementación de la Fase 2 — comunicación básica

En esta fase se implementó la comunicación entre todas las entidades de la
[arquitectura](2-Arquitectura) con la API de sockets Berkeley, siguiendo la
[especificación de DMCP/1.0](9-Especificacion-DMCP).

| Componente | Lenguaje | Ubicación |
|---|---|---|
| SCS — Servidor Central de Supervisión | C (POSIX, sockets Berkeley, pthreads) | `server/` |
| Nodo | Python 3 | `node/nodo.py` |
| Cliente de administración | Python 3 | `client/cliente.py` |
| AUTH — Servicio de autenticación | Python 3 | `auth/` |
| Implementación de DMCP en Python | Python 3 | `common/dmcp.py`, `common/tokens.py` |
| Pruebas y demostración | Python 3 / bash | `scripts/` |

## 10.1 Lo que pide la fase y dónde está

| Requisito de la Fase 2 | Dónde se ve |
|---|---|
| Creación y configuración de los sockets | `server/src/main.c` → `open_socket()`: `getaddrinfo(AI_PASSIVE)`, `socket()`, `setsockopt(SO_REUSEADDR, IPV6_V6ONLY=0)`, `bind()`, `listen()`. Un socket `SOCK_STREAM` y uno `SOCK_DGRAM` en el mismo puerto (decisión A6). Nodo: un socket TCP y uno UDP (`nodo.py` → `register()`). |
| Establecimiento de la comunicación | SCS: `accept()` en `main()` y un hilo por conexión. Nodo y cliente: `dmcp.connect_tcp()` resuelve el nombre y prueba cada dirección. |
| Envío de mensajes | SCS: `dmcp_serialize()` + `dmcp_send_all()` (TCP, maneja escrituras parciales) y `sendto()` (UDP). Python: `Message.encode()`, `Connection.send()`, `sendto()`. |
| Recepción de mensajes | SCS: `dmcp_recv_tcp()` (encuadre sobre el flujo TCP) y `recvfrom()` en `udp_loop()`. Python: `Connection.recv()`, `dmcp.decode()`. |
| Interpretación de mensajes | `server/src/dmcp.c` → `parse_head()` / `dmcp_parse()`; `common/dmcp.py` → `_parse_head()`. Validan versión, TIPO, TRANSPORTE, cabeceras comunes y límites de § 9.3. |
| Construcción de respuestas | `server/src/handlers.c`: una función `handle_*` por mensaje del catálogo; `reply_init()` agrega `Ack-Seq`, `send_error()` construye `ERROR` con `Code`. |
| Reglas básicas del protocolo | `dispatch()` en `handlers.c`: papel de la conexión según el primer mensaje, verificación de `Session`, del token, del perfil y de la `Node-Key`, idempotencia de `EVENT`, máquina de estados del nodo en el SCS (`state.c`). |

## 10.2 Correspondencia especificación ↔ código

| Especificación | Código del SCS (C) | Código Python |
|---|---|---|
| Formato y límites (§ 9.3) | `dmcp.h` (constantes `DMCP_MAX_*`), `dmcp.c` | `common/dmcp.py` (`MAX_*`, `Message`) |
| Códigos de error (§ 9.7) | `dmcp.h` (`DMCP_E_*`), `dmcp_error_name()` | `dmcp.ERRORS`, `RemoteError` |
| `REGISTER` / `REGISTER-ACK` | `handle_register()` | `Node.register()` |
| `HEARTBEAT` / `HEARTBEAT-ACK` | `handle_heartbeat()` | `Node.send_heartbeat()` |
| `EVENT` / `EVENT-ACK` y retransmisión (§ 9.5) | `handle_event()`, `state_event()` (deduplica por `Event-Id`) | `Node.send_event()` (2 s, 3 intentos, mismo `Event-Id`) |
| `TELEMETRY` (UDP) | `handle_udp_datagram()`, `state_telemetry()` | `Node.send_telemetry()` |
| `DEREGISTER` | `handle_deregister()` | `Node.shutdown()` |
| `SESSION` / `SESSION-ACK` | `handle_session()` | `Client.open_session()` |
| `QUERY-*` / `RESPONSE` | `handle_query()`, `state_dump_*()` | `Client.cmd_*()`, `Message.rows()` |
| `AUTH-LOGIN` / `AUTH-TOKEN` / `AUTH-LOGOUT` | — | `auth/auth_server.py` → `Handler.dispatch()` |
| Token y `Node-Key` (§ 9.6) | `auth.c` (`auth_verify_token()`, `auth_verify_node_key()`), `sha256.c` | `common/tokens.py` |
| Estados del nodo en el SCS (§ 7.2) | `state.h` (`node_state_t`), transiciones en `state.c` | — |
| Estados del nodo (§ 7.1) | — | `Node.goto()`: `INIT → RESOLVIENDO → CONECTANDO → REGISTRANDO → ACTIVO → DETENIENDO`, `ESPERA_RETRY`, `RECONECTANDO` |
| Estados del cliente (§ 7.3) | — | `Client.goto()`, reautenticación ante `401` en `Client.query()` |
| *Logging* (§ 5.7) | `log.c` | — |
| Resolución de nombres (requisito 4) | `getaddrinfo` en `open_socket()`; `Udp-Endpoint` se anuncia por nombre | `dmcp.resolve()`, reintento con *backoff* ante `socket.gaierror` |

## 10.3 Compilación y ejecución

El SCS es C POSIX: se compila en Linux (o WSL en Windows) con `gcc` y `make`.

```bash
cd server && make          # genera build/scs y el enlace ./scs
```

Todos los procesos que validan credenciales usan el mismo secreto:

```bash
export DMCP_SECRET='<secreto del despliegue>'
```

Ningún componente usa direcciones IP; todos reciben **nombres de dominio**. Para
pruebas en una sola máquina se agregan los nombres a `/etc/hosts`:

```
127.0.0.1  scs.telematica.local auth.telematica.local
```

Orden de arranque (cada uno en su terminal):

```bash
# 1. AUTH: usuarios de demostración viewer1, operador1 y admin1 (contraseña = usuario)
python3 auth/usuarios.py init-demo
python3 auth/auth_server.py 6000 --log logs/auth.log

# 2. SCS: ./scs <puerto> <archivoDeLogs>
DMCP_PUBLIC_HOST=scs.telematica.local ./server/scs 5000 logs/scs.log

# 3. Nodos (al menos dos)
python3 node/nodo.py --id sensor-bodega-01 --key $(python3 auth/usuarios.py node-key sensor-bodega-01) \
    --scs-host scs.telematica.local --scs-port 5000
python3 node/nodo.py --id router-piso-2 --key $(python3 auth/usuarios.py node-key router-piso-2) \
    --scs-host scs.telematica.local --scs-port 5000

# 4. Cliente (interactivo; -v muestra los mensajes DMCP)
python3 client/cliente.py --user operador1 --password operador1
```

| Variable | Usada por | Significado |
|---|---|---|
| `DMCP_SECRET` | SCS, AUTH, `usuarios.py node-key` | secreto HMAC compartido. Si falta, se usa uno de desarrollo y se avisa en el log |
| `DMCP_PUBLIC_HOST` | SCS | nombre que el SCS anuncia en `Udp-Endpoint`. Si falta, usa `gethostname()` |

Comandos del cliente: `nodos [ESTADO]`, `nodo <id>`, `historico <id> <métrica> [n]`,
`eventos [id] [n]`, `tablero` (estado instantáneo de cada nodo y sus últimas 5
muestras por métrica), `ayuda`, `salir`.

`scripts/demo.sh` levanta todo (AUTH, SCS, dos nodos) en una máquina y, tras 25 s,
abre un cliente que muestra el tablero y los eventos.

## 10.4 Concurrencia en esta fase

Para que dos nodos mantengan su conexión de control abierta mientras un cliente
consulta, el SCS ya no puede ser iterativo. En esta fase usa:

- el hilo principal en `accept()`, que crea **un hilo por conexión TCP**
  (`tcp_worker`), y
- **un hilo** dedicado al socket UDP (`udp_loop`).

El estado compartido (`state.c`) y el log (`log.c`) se protegen con un mutex. La
estrategia definitiva, su justificación y los temporizadores del servidor
(detección de nodos caídos) son el objetivo de la Fase 3.

## 10.5 Pruebas

### Reglas del protocolo

`scripts/prueba_protocolo.py` envía mensajes construidos a mano, incluidos
mensajes inválidos, y comprueba la respuesta que exige la especificación:

```
1. Formato de mensajes (§ 5.5: 400, descartar y mantener la conexión)
  [OK] línea de inicio inválida → ERROR 400  — línea de inicio inválida
  [OK] Seq no numérico → ERROR 400  — Seq inválido
  [OK] falta Ts → ERROR 400  — falta la cabecera obligatoria Ts
  [OK] TRANSPORTE UDP por el canal TCP → ERROR 400  — mensaje UDP recibido por el canal TCP
  [OK] la conexión sigue viva tras los errores (SESSION-ACK)
2. Encuadre sobre TCP (flujo de bytes)
  [OK] mensaje fragmentado byte a byte → SESSION-ACK
  [OK] dos mensajes en un mismo segmento → dos RESPONSE en orden
3. Autenticación de clientes
  [OK] consulta sin SESSION → ERROR 401  — primero REGISTER (nodo) o SESSION (cliente)
  [OK] token con firma falsa → ERROR 401  — firma del token inválida
  [OK] …y el SCS cierra la conexión (§ 7.4)
  [OK] perfil viewer pide QUERY-EVENTS → ERROR 403  — el perfil viewer no permite QUERY-EVENTS
  [OK] Session ajena a la conexión → ERROR 401  — Session no corresponde a esta conexión
4. Registro de nodos
  [OK] Node-Key incorrecta → ERROR 401  — Node-Key incorrecta para este Node-Id
  [OK] …y el SCS cierra la conexión (§ 7.2)
  [OK] REGISTER sin Udp-Port → ERROR 400  — REGISTER requiere Node-Id, Node-Key y Udp-Port
  [OK] REGISTER válido → REGISTER-ACK con Session e intervalos
  [OK] segundo REGISTER del mismo Node-Id → ERROR 409  — el nodo ya tiene una sesión activa
  [OK] HEARTBEAT → HEARTBEAT-ACK con Ack-Seq
5. Eventos (TCP con confirmación)
  [OK] EVENT → EVENT-ACK con el Event-Id
  [OK] EVENT retransmitido (mismo Event-Id) → se confirma otra vez
  [OK] Severity fuera del vocabulario → ERROR 422  — Severity debe ser info, warning o critical
  [OK] EVENT sin Severity/Event-Type → ERROR 400  — EVENT requiere Event-Id, Severity y Event-Type
6. Telemetría (UDP)
  [OK] TELEMETRY con ACK_REQ → TELEMETRY-ACK
  [OK] TELEMETRY de sesión desconocida → se descarta en silencio
7. Consultas
  [OK] QUERY-HISTORY Count=5 → 5 muestras en orden  — ['53.0', '54.0', '55.0', '56.0', '57.0']
  [OK] el evento retransmitido aparece una sola vez  — 1
  [OK] QUERY-NODE de un nodo inexistente → ERROR 404  — Node-Id desconocido
  [OK] Count fuera de rango → ERROR 422  — Count debe estar entre 1 y 20
  [OK] métrica que el nodo no reporta → ERROR 422  — el nodo no reporta esa métrica
  [OK] QUERY-NODES Filter: state=active → solo nodos ACTIVO
  [OK] SUBSCRIBE (pendiente de la Fase 3) → ERROR 503  — SUBSCRIBE aún no está disponible en esta versión del SCS
8. Cierre
  [OK] DEREGISTER → REGISTER-ACK
  [OK] …y el SCS cierra la conexión
  [OK] el nodo queda RETIRADO  — RETIRADO
  [OK] un nodo RETIRADO puede volver a registrarse
  [OK] …y conserva su histórico
  [OK] cierre abrupto del socket → DESCONECTADO  — DESCONECTADO

37/37 casos correctos
```

### Sistema completo: dos nodos y tres clientes

Con AUTH, el SCS y dos nodos en ejecución, un cliente `operador1` ve el tablero:

```
> tablero
NODO                 ESTADO        VISTO       CPU   TEMP   BAT STATUS  DIRECCIÓN
router-piso-2        ACTIVO        13:26:01   0.46   66.0  0.75 ok      127.0.0.1:37530
sensor-bodega-01     ACTIVO        13:26:01   0.53   81.7  0.67 alarm   127.0.0.1:37542

== router-piso-2 [ACTIVO] — últimas 5 muestras
  cpu        0.40    0.42    0.47    0.52    0.46
  temp       49.1    50.0    82.8    73.3    66.0
  battery    0.77    0.77    0.76    0.75    0.75
  status       ok      ok   alarm      ok      ok

== sensor-bodega-01 [ACTIVO] — últimas 5 muestras
  cpu        0.57    0.60    0.55    0.60    0.53
  temp       52.3    52.4    52.0    94.5    81.7
  battery    0.69    0.69    0.68    0.67    0.67
  status       ok      ok      ok   alarm   alarm

> eventos
  13:25:56  critical sensor-bodega-01     threshold-exceeded   temp=94.5; umbral=80.0; accion=alarma
  13:25:56  info     router-piso-2        threshold-cleared    temp=73.3; umbral=80.0
  13:25:51  critical router-piso-2        threshold-exceeded   temp=82.8; umbral=80.0; accion=alarma
```

Un cliente `viewer1` puede ver los nodos, pero no el histórico:

```
> historico router-piso-2 cpu
ERROR 403 FORBIDDEN: el perfil viewer no permite QUERY-HISTORY
```

Después de detener `sensor-bodega-01` con Ctrl+C (envía `DEREGISTER`) y matar
`router-piso-2` con `kill -9` (sin `DEREGISTER`), un cliente `admin1` ve:

```
NODO                 ESTADO        VISTO       CPU   TEMP   BAT STATUS  DIRECCIÓN
router-piso-2        DESCONECTADO  13:26:01   0.46   66.0  0.75 ok      127.0.0.1:37530
sensor-bodega-01     RETIRADO      13:26:01   0.53   81.7  0.67 alarm   127.0.0.1:37542
```

### Salida del nodo

```
13:25:36.666 [estado] INIT → RESOLVIENDO  (localhost:5000)
13:25:36.673 [estado] RESOLVIENDO → CONECTANDO  (1 dirección(es))
13:25:36.673 [estado] CONECTANDO → REGISTRANDO  (TCP establecida con 127.0.0.1:5000)
13:25:36.673 TX  REGISTER       seq=1 session=0 Node-Id=sensor-bodega-01 Udp-Port=60353
13:25:36.674 RX  REGISTER-ACK   seq=1 session=4579 Ack-Seq=1 Telemetry-Interval=5 Heartbeat-Interval=10 Udp-Endpoint=…:5000
13:25:36.675 [estado] REGISTRANDO → ACTIVO  (sesión 4579)
13:25:36.675 TX  TELEMETRY      seq=1 session=4579 (UDP, 136 bytes)  cpu=0.54;temp=52.8;battery=0.70;status=ok;availability=1
13:25:46.676 TX  HEARTBEAT      seq=2 session=4579
13:25:46.677 RX  HEARTBEAT-ACK  seq=2 session=4579 Ack-Seq=2
13:25:56.676 TX  TELEMETRY      seq=5 session=4579 (UDP, 139 bytes)  cpu=0.60;temp=94.5;battery=0.67;status=alarm;availability=1
13:25:56.676 TX  EVENT          seq=3 session=4579 Flags=ACK_REQ Event-Id=sensor-bodega-01-000001 Severity=critical Event-Type=threshold-exceeded
13:25:56.677 RX  EVENT-ACK      seq=3 session=4579 Ack-Seq=3 Event-Id=sensor-bodega-01-000001
13:26:05.166 [estado] ACTIVO → DETENIENDO
13:26:05.167 TX  DEREGISTER     seq=5 session=4579 Reason=apagado
13:26:05.167 RX  REGISTER-ACK   seq=5 session=4579 Ack-Seq=5 Status=200
```

### Fallo de resolución de nombres

El nodo no termina: registra el error y reintenta con *backoff* (5 s, 10 s, …):

```
13:27:36.953 [estado] INIT → RESOLVIENDO  (no-existe.telematica.invalid:5000)
13:27:37.037 fallo de resolución DNS de no-existe.telematica.invalid: [Errno -2] Name or service not known
13:27:37.037 [estado] RESOLVIENDO → ESPERA_RETRY  (reintento en 5 s)
13:27:42.037 [estado] ESPERA_RETRY → RESOLVIENDO  (no-existe.telematica.invalid:5000)
13:27:42.135 fallo de resolución DNS de no-existe.telematica.invalid: [Errno -2] Name or service not known
13:27:42.135 [estado] RESOLVIENDO → ESPERA_RETRY  (reintento en 10 s)
```

### Log del SCS (`archivoDeLogs`)

Cada petición (`RX`) y respuesta (`TX`) queda en consola y en el archivo, con el
IP:puerto de origen. Las credenciales no se escriben.

```
2026-11-03T18:29:02.879Z  RX  127.0.0.1:55564        REGISTER         seq=1 session=0 len=44  Node-Id=sensor-bodega-01 Node-Key=*** Udp-Port=41000
2026-11-03T18:29:02.879Z  TX  127.0.0.1:55564        REGISTER-ACK     seq=1 session=6341 len=0  status=200 node=sensor-bodega-01 nueva_sesion=6341 metrics=cpu,temp,battery,status,availability
2026-11-03T18:29:02.880Z  RX  127.0.0.1:35650        TELEMETRY        seq=1 session=6341 len=41  node=sensor-bodega-01 cpu=0.41;temp=51.3;battery=0.87;status=ok
2026-11-03T18:29:03.081Z  RX  127.0.0.1:55564        EVENT            seq=3 session=6341 len=37  Flags=ACK_REQ Event-Id=sensor-bodega-01-000009 Severity=critical Event-Type=threshold-exceeded "temp=88.1; umbral=80.0; accion=alarma"
2026-11-03T18:29:03.082Z  TX  127.0.0.1:55564        EVENT-ACK        seq=3 session=6341 len=0  status=200 event=sensor-bodega-01-000009 severity=critical type=threshold-exceeded
2026-11-03T18:29:03.361Z  TX  127.0.0.1:55570        SESSION-ACK      seq=1 session=6388 len=0  status=200 user=operador1 profile=operator nueva_sesion=6388
2026-11-03T18:29:03.361Z  RX  127.0.0.1:55570        QUERY-HISTORY    seq=3 session=6388 len=0  Node-Id=sensor-bodega-01 Metric=temp Count=5
2026-11-03T18:29:03.362Z  TX  127.0.0.1:55570        RESPONSE         seq=3 session=6388 len=140  status=200 rows=5 node=sensor-bodega-01 metric=temp count=5
2026-11-03T18:29:03.362Z  RX  127.0.0.1:55570        QUERY-NODE       seq=5 session=6388 len=0  Node-Id=no-existe
2026-11-03T18:29:03.362Z  TX  127.0.0.1:55570        ERROR            seq=5 session=6388 len=19  code=404 UNKNOWN_NODE "Node-Id desconocido"
2026-11-03T18:27:33.347Z  RX  127.0.0.1:34068        ?                seq=0 session=0 len=0  MAL FORMADO: línea de inicio inválida
```

## 10.6 Pendiente para la Fase 3

> Todo lo de esta lista quedó resuelto en la [Fase 3](11-Fase-3-Concurrencia-Resiliencia).

- Definir y justificar el modelo de concurrencia definitivo del SCS.
- Temporizadores del SCS: `SOSPECHOSO` tras 2 × `Heartbeat-Interval` sin
  `HEARTBEAT`, `DESCONECTADO` tras 3 ×, y evento `connectivity-loss`.
- Deduplicación y conteo de pérdidas de la telemetría por `Seq`.
- `SUBSCRIBE`/`UPDATE` y `ADMIN-CMD`/`COMMAND`/`COMMAND-RESULT`.
- Cola persistente de eventos no confirmados en el nodo.
- `429 RATE_LIMITED`, tiempo máximo de inactividad de las conexiones.
- Interfaz gráfica del cliente.

---
**Anterior:** [← 9. Especificación de DMCP/1.0](9-Especificacion-DMCP) · **Siguiente:** [11. Fase 3 →](11-Fase-3-Concurrencia-Resiliencia)
