# 9. Especificación de DMCP/1.0

Esta página consolida la especificación del protocolo tal como quedó implementada
en la Fase 2. Sigue la estructura de un RFC (visión general, servicio, formato,
procedimientos, ejemplos) y completa la [sintaxis preliminar](4-Protocolo-DMCP)
con el tamaño de cada campo, el formato de cada cuerpo y el uso de cada código
de error. Con esta página debería ser posible escribir otra implementación
compatible.

Las palabras **DEBE**, **NO DEBE** y **PUEDE** tienen el sentido del RFC 2119.

## 9.1 Visión general

- **Propósito:** que nodos supervisados reporten telemetría y eventos a un
  Servidor Central de Supervisión (SCS) y que clientes autenticados consulten el
  estado de la infraestructura.
- **Modelo:** cliente-servidor. El SCS es el único servidor de DMCP; nodos y
  clientes nunca se comunican entre sí. AUTH es un servidor aparte que habla el
  mismo formato de mensajes.
- **Capa:** aplicación, sobre TCP/IP mediante la API de sockets Berkeley.
- **Transporte** (justificado en [§ 6](6-Analisis-TCP-UDP)):

| Canal | Socket | Mensajes |
|---|---|---|
| Control del nodo | TCP, persistente, `scs:<puerto>` | `REGISTER`, `HEARTBEAT`, `EVENT`, `DEREGISTER` y sus respuestas |
| Datos del nodo | UDP, `scs:<puerto>` (mismo número) | `TELEMETRY`, `TELEMETRY-ACK` |
| Sesión del cliente | TCP, `scs:<puerto>` | `SESSION`, `QUERY-*`, `RESPONSE`, `ERROR` |
| Autenticación | TCP, `auth:<puerto>` | `AUTH-LOGIN`, `AUTH-TOKEN`, `AUTH-LOGOUT`, `OK` |

El SCS distingue una conexión de nodo de una de cliente por su **primer mensaje**
(`REGISTER` o `SESSION`).

## 9.2 Especificación del servicio (primitivas)

| Usuario | Primitiva | Mensajes | Resultado |
|---|---|---|---|
| Nodo | `REGISTRAR(node_id, node_key, métricas)` | `REGISTER` → `REGISTER-ACK` | sesión e intervalos operativos |
| Nodo | `REPORTAR(muestras)` | `TELEMETRY` (sin respuesta) | — |
| Nodo | `NOTIFICAR(evento)` | `EVENT` → `EVENT-ACK` | entrega confirmada |
| Nodo | `LATIDO()` | `HEARTBEAT` → `HEARTBEAT-ACK` | el SCS sabe que el nodo vive |
| Nodo | `RETIRAR(motivo)` | `DEREGISTER` → `REGISTER-ACK` | cierre ordenado |
| Cliente | `AUTENTICAR(usuario, contraseña)` | `AUTH-LOGIN` → `AUTH-TOKEN` | token firmado |
| Cliente | `ABRIR_SESION(token)` | `SESSION` → `SESSION-ACK` | sesión con el SCS y perfil |
| Cliente | `CONSULTAR_NODOS([estado])` | `QUERY-NODES` → `RESPONSE` | estado instantáneo de cada nodo |
| Cliente | `CONSULTAR_NODO(id)` | `QUERY-NODE` → `RESPONSE` | detalle de un nodo |
| Cliente | `CONSULTAR_HISTORICO(id, métrica, n)` | `QUERY-HISTORY` → `RESPONSE` | últimas n muestras |
| Cliente | `CONSULTAR_EVENTOS([id], [severidad], [n])` | `QUERY-EVENTS` → `RESPONSE` | eventos recientes |
| Cliente | `CERRAR_SESION(token)` | `AUTH-LOGOUT` → `OK` | token revocado en AUTH |

Cualquier petición PUEDE recibir `ERROR` en lugar de su respuesta normal.

## 9.3 Formato de los mensajes

Todo mensaje es texto **UTF-8**. Las líneas terminan en `CRLF` (`\r\n`).

```
DMCP/1.0 SP <TIPO> SP <TRANSPORTE> CRLF        ← línea de inicio
Seq: <u32> CRLF                                ← cabeceras comunes (obligatorias)
Session: <u32> CRLF
Ts: <u64> CRLF
*( <Nombre>: <valor> CRLF )                    ← cabeceras específicas
Length: <n> CRLF
CRLF                                           ← fin de cabeceras
<cuerpo: exactamente n bytes>
```

- La línea de inicio tiene **exactamente tres** campos separados por un espacio.
- Las cabeceras comunes PUEDEN aparecer en cualquier orden; los emisores de
  referencia las escriben como arriba.
- Los nombres de cabecera no distinguen mayúsculas. Se ignoran los espacios
  alrededor del valor.
- Un receptor DEBE ignorar las cabeceras específicas que no conoce
  (extensibilidad).
- El cuerpo se delimita **solo** por `Length`: no termina en `CRLF` salvo que
  forme parte de los `n` bytes.

### Tamaños y valores de los campos

| Campo | Tipo | Tamaño | Valores |
|---|---|---|---|
| Versión | texto | 8 B | `DMCP/1.0` exacto |
| `TIPO` | texto | 1–31 B | mayúsculas y `-` (catálogo en § 9.4) |
| `TRANSPORTE` | texto | 3 B | `TCP` \| `UDP`; DEBE coincidir con el socket por el que llega |
| `Seq` | entero decimal | 0 – 4 294 967 295 | creciente por conexión (TCP) o por sesión (UDP) |
| `Session` | entero decimal | 0 – 4 294 967 295 | `0` = sin sesión; la asigna el SCS |
| `Ts` | entero decimal | 0 – 2⁶⁴−1 | milisegundos desde 1970-01-01 UTC, reloj del emisor |
| `Length` | entero decimal | 0 – 32 768 | bytes del cuerpo |
| Nombre de cabecera | texto | 1–31 B | `[A-Za-z0-9-]` |
| Valor de cabecera | texto | 0–255 B | sin `CR` ni `LF` |
| Cabeceras específicas | — | máx. 32 por mensaje | — |
| Bloque de cabeceras | — | máx. 4 096 B | incluye la línea de inicio y el `CRLF CRLF` |
| Cuerpo TCP | — | máx. 32 768 B | — |
| Datagrama UDP completo | — | máx. 1 400 B | cabe en una trama Ethernet sin fragmentar |

### Cabeceras específicas

| Cabecera | Tamaño | Aparece en | Significado |
|---|---|---|---|
| `Flags` | ≤ 255 B | cualquiera | lista separada por comas o espacios: `ACK_REQ`, `ACK`, `ERR` |
| `Ack-Seq` | u32 | toda respuesta | `Seq` del mensaje al que responde |
| `Node-Id` | 1–63 B, `[A-Za-z0-9._-]` | `REGISTER`, `QUERY-NODE`, `QUERY-HISTORY`, `QUERY-EVENTS` | identificador del nodo |
| `Node-Key` | 16 B hex | `REGISTER` | credencial del nodo (§ 9.6) |
| `Udp-Port` | 1–65 535 | `REGISTER` | puerto UDP de origen de la telemetría del nodo |
| `Telemetry-Interval` | entero, s | `REGISTER-ACK` | periodo de `TELEMETRY` (5) |
| `Heartbeat-Interval` | entero, s | `REGISTER-ACK` | periodo de `HEARTBEAT` (10) |
| `Udp-Endpoint` | `host:puerto` | `REGISTER-ACK` | destino de la telemetría, **por nombre** |
| `Event-Id` | 1–63 B | `EVENT`, `EVENT-ACK` | único por nodo; se repite al retransmitir |
| `Severity` | `info` \| `warning` \| `critical` | `EVENT`, `QUERY-EVENTS` | gravedad |
| `Event-Type` | 1–31 B | `EVENT` | p. ej. `threshold-exceeded`, `threshold-cleared`, `low-battery` |
| `Reason` | ≤ 255 B | `DEREGISTER` | motivo del retiro |
| `Profile` | `viewer` \| `operator` \| `admin` | `AUTH-TOKEN`, `SESSION-ACK` | perfil del usuario |
| `Expires-At` | u64, epoch s | `AUTH-TOKEN`, `SESSION-ACK` | vencimiento del token |
| `Filter` | `state=<ESTADO>` | `QUERY-NODES` | filtra por estado (§ 9.5) |
| `Metric` | 1–31 B | `QUERY-HISTORY` | nombre de la métrica |
| `Count` | entero | `QUERY-HISTORY` (1–20, por defecto 5), `QUERY-EVENTS` (1–100, por defecto 10) | número de filas pedido |
| `Status` | entero | `RESPONSE`, `OK`, `REGISTER-ACK` de cierre | `200` |
| `Rows` | entero | `RESPONSE` | número de filas del cuerpo |
| `Code` | `<n> <NOMBRE>` | `ERROR` | código de § 9.7, p. ej. `404 UNKNOWN_NODE` |
| `Types` | lista de `state`, `telemetry`, `event` | `SUBSCRIBE`, su `RESPONSE` | avisos que se quieren recibir |
| `Update-Type` | `state` \| `telemetry` \| `event` | `UPDATE` | qué cambió |
| `Command-Id` | 1–31 B | `COMMAND`, `COMMAND-RESULT`, `RESPONSE` de `ADMIN-CMD` | lo asigna el SCS (`cmd-<n>`) |
| `Action` | `set-interval` \| `read-now` \| `reset` | `ADMIN-CMD`, `COMMAND` | comando para el nodo |
| `Result` | `ok` \| `error` | `RESPONSE` de `ADMIN-CMD` | el `Status` que devolvió el nodo |

## 9.4 Catálogo de mensajes y cuerpos

| TIPO | Canal | Dirección | Cabeceras obligatorias | Cuerpo |
|---|---|---|---|---|
| `REGISTER` | TCP | nodo → SCS | `Node-Id`, `Node-Key`, `Udp-Port` | `metrics=<m1>,<m2>,…` |
| `REGISTER-ACK` | TCP | SCS → nodo | `Ack-Seq`, `Telemetry-Interval`, `Heartbeat-Interval`, `Udp-Endpoint`; `Session` = nueva sesión | vacío |
| `HEARTBEAT` | TCP | nodo → SCS | — | vacío |
| `HEARTBEAT-ACK` | TCP | SCS → nodo | `Ack-Seq` | vacío |
| `EVENT` | TCP | nodo → SCS | `Flags: ACK_REQ`, `Event-Id`, `Severity`, `Event-Type` | descripción libre, una línea (≤ 255 B) |
| `EVENT-ACK` | TCP | SCS → nodo | `Ack-Seq`, `Event-Id` | vacío |
| `DEREGISTER` | TCP | nodo → SCS | `Reason` (opcional) | vacío |
| `TELEMETRY` | UDP | nodo → SCS | `Flags: ACK_REQ` (opcional) | `<métrica>=<valor>` separados por `;` (métrica ≤ 31 B `[A-Za-z0-9_-]`, valor 1–31 B, máx. 16) |
| `TELEMETRY-ACK` | UDP | SCS → nodo | `Flags: ACK`, `Ack-Seq` | vacío; solo si se pidió `ACK_REQ` |
| `AUTH-LOGIN` | TCP | cliente → AUTH | — | `user=<u>` CRLF/LF `password=<p>` |
| `AUTH-TOKEN` | TCP | AUTH → cliente | `Ack-Seq`, `Profile`, `Expires-At` | el token (§ 9.6) |
| `AUTH-LOGOUT` | TCP | cliente → AUTH | — | el token |
| `OK` | TCP | AUTH → cliente | `Ack-Seq`, `Status: 200` | vacío |
| `SESSION` | TCP | cliente → SCS | — | el token |
| `SESSION-ACK` | TCP | SCS → cliente | `Ack-Seq`, `Profile`, `Expires-At`; `Session` = nueva sesión | vacío |
| `QUERY-NODES` | TCP | cliente → SCS | `Filter` (opcional) | vacío |
| `QUERY-NODE` | TCP | cliente → SCS | `Node-Id` | vacío |
| `QUERY-HISTORY` | TCP | cliente → SCS | `Node-Id`, `Metric`, `Count` (opcional) | vacío |
| `QUERY-EVENTS` | TCP | cliente → SCS | `Node-Id`, `Severity`, `Count` (todas opcionales) | vacío |
| `RESPONSE` | TCP | SCS → cliente | `Ack-Seq`, `Status`, `Rows` | filas (abajo) |
| `ERROR` | ambos | cualquiera | `Ack-Seq` (si se pudo leer el `Seq`), `Flags: ERR`, `Code` | descripción legible |

Mensajes añadidos en la Fase 3 (detalle en [§ 11.4 y § 11.5](11-Fase-3-Concurrencia-Resiliencia)):

| TIPO | Canal | Dirección | Cabeceras obligatorias | Cuerpo |
|---|---|---|---|---|
| `SUBSCRIBE` | TCP | cliente → SCS | `Node-Id` (o `all`, por defecto), `Types` (opcional) | vacío |
| `UNSUBSCRIBE` | TCP | cliente → SCS | — | vacío |
| `UPDATE` | TCP | SCS → cliente | `Node-Id`, `Update-Type`; **sin** `Ack-Seq` | según `Update-Type` (§ 11.4) |
| `ADMIN-CMD` | TCP | cliente → SCS | `Node-Id`, `Action` | parámetros `k=v` |
| `COMMAND` | TCP | SCS → nodo | `Command-Id`, `Action` | parámetros `k=v` |
| `COMMAND-RESULT` | TCP | nodo → SCS | `Ack-Seq`, `Command-Id`, `Status` (`ok` \| `error`) | detalle |

`SUBSCRIBE`, `UNSUBSCRIBE` y `ADMIN-CMD` se responden con `RESPONSE`; el de
`ADMIN-CMD` lleva además `Command-Id` y `Result`.

### Cuerpo de `RESPONSE`

Cada fila es una línea terminada en `LF`. Dentro de una fila los campos son
`clave=valor` separados por `;`. El campo `desc`, cuando existe, es siempre el
último y puede contener `;`.

| Consulta | Una fila por | Campos |
|---|---|---|
| `QUERY-NODES` | nodo | `node`, `state`, `addr` (IP:puerto de control), `last_seen` (ms), y `<métrica>=<último valor>` por cada métrica |
| `QUERY-NODE` | atributo | una pareja `clave=valor` por línea: `node`, `state`, `control`, `udp`, `offered`, `registered_at`, `last_heartbeat`, `last_telemetry`, `telemetry_rx`, `last_udp_seq`, `metric.<m>` |
| `QUERY-HISTORY` | muestra, de la más antigua a la más reciente | `ts` (el `Ts` del `TELEMETRY`), `value` |
| `QUERY-EVENTS` | evento, del más reciente al más antiguo | `id`, `node`, `severity`, `type`, `ts`, `desc` |

## 9.5 Reglas de procedimiento

Las reglas generales están en [§ 5](5-Reglas-de-comunicacion) y las máquinas de
estado en [§ 7](7-Maquinas-de-estado). Esta sección fija los detalles.

**Correlación.** Cada emisor numera sus mensajes con `Seq` creciente desde 1 en
cada conexión TCP. Toda respuesta lleva `Ack-Seq` = `Seq` de la petición. Un
emisor PUEDE enviar varias peticiones seguidas sin esperar; el SCS responde en
orden.

**Encuadre TCP.** El receptor acumula bytes hasta encontrar `CRLF CRLF`, analiza
las cabeceras, lee `Length` bytes de cuerpo y conserva lo que sobre como inicio
del siguiente mensaje. Un mensaje PUEDE llegar en varios segmentos y un segmento
PUEDE traer varios mensajes.

**Registro del nodo.**
1. El nodo abre la conexión de control y envía `REGISTER` con `Session: 0`.
2. El SCS verifica `Node-Key`. Si es incorrecta → `ERROR 401` y cierra.
3. Si el `Node-Id` ya tiene una sesión en estado `REGISTRADO`, `ACTIVO` o
   `SOSPECHOSO` → `ERROR 409` y cierra.
4. Si no, crea (o reutiliza, conservando el histórico) la entrada del nodo, le
   asigna una sesión nueva y responde `REGISTER-ACK`. El nodo usa esa `Session`
   en todos sus mensajes posteriores, también en los UDP.

**Telemetría.** El nodo envía `TELEMETRY` por UDP cada `Telemetry-Interval`
segundos con su propio `Seq` por sesión. El SCS:
- descarta en silencio el datagrama si la sesión no existe o el nodo está
  `DESCONECTADO`/`RETIRADO`;
- descarta (y registra) el datagrama mal formado;
- si es válido, agrega cada muestra al histórico de su métrica (búfer circular
  de 20 muestras) y pasa el nodo de `REGISTRADO` a `ACTIVO`;
- responde `TELEMETRY-ACK` solo si el datagrama trae `Flags: ACK_REQ`.

**Eventos.** El nodo envía `EVENT` con `Flags: ACK_REQ` y espera `EVENT-ACK`
2 s. Si no llega, retransmite **el mismo `Event-Id`** hasta 3 veces. El SCS
confirma todos los `EVENT` que recibe, pero guarda una sola vez cada `Event-Id`.

**Heartbeat.** Cada `Heartbeat-Interval` segundos el nodo envía `HEARTBEAT` y
espera `HEARTBEAT-ACK` hasta 2 × `Heartbeat-Interval`.

**Sesión del cliente.** El cliente obtiene un token de AUTH, abre una conexión
con el SCS y envía `SESSION` con el token en el cuerpo. Si la firma no es válida
o el token expiró → `ERROR 401` y el SCS cierra. Si no → `SESSION-ACK` con una
sesión nueva y el perfil. En cada consulta posterior el SCS comprueba que
`Session` corresponda a la conexión (`401` si no), que el token no haya
expirado (`401` y cierra) y que el perfil lo permita (`403`).

| Perfil | Puede enviar |
|---|---|
| `viewer` | `QUERY-NODES`, `QUERY-NODE` |
| `operator` | lo anterior + `QUERY-HISTORY`, `QUERY-EVENTS`, `SUBSCRIBE` |
| `admin` | lo anterior + `ADMIN-CMD` |

**Filtro de estado.** `Filter: state=<ESTADO>` acepta los nombres de
[§ 7.2](7-Maquinas-de-estado) (`REGISTRADO`, `ACTIVO`, `SOSPECHOSO`,
`DESCONECTADO`, `RETIRADO`) o sus alias en inglés (`registered`, `active`,
`suspect`, `disconnected`, `retired`), sin distinguir mayúsculas.

**Cierre.** `DEREGISTER` → `REGISTER-ACK` con `Status: 200`; el SCS marca el
nodo `RETIRADO` y cierra. Si la conexión de control se cierra sin `DEREGISTER`,
el nodo queda `DESCONECTADO` y se genera el evento `connectivity-loss`. En ambos
casos el histórico se conserva y el nodo puede volver a registrarse con el mismo
`Node-Id`.

**Temporizadores, duplicados y pérdidas** (Fase 3): ver
[§ 11.2 y § 11.3](11-Fase-3-Concurrencia-Resiliencia). En resumen, el SCS marca
`SOSPECHOSO` a un nodo tras 2 × `Heartbeat-Interval` sin `HEARTBEAT` y
`DESCONECTADO` tras 3 ×; descarta la telemetría con `Seq` ya recibido o anterior
al último, y cuenta los huecos como pérdidas.

## 9.6 Credenciales

El SCS no guarda usuarios ni claves: valida todo con un **secreto compartido con
AUTH** (variable de entorno `DMCP_SECRET` en ambos procesos).

- **Token de sesión** (emitido por AUTH, 15 minutos de vida):
  ```
  <usuario>:<perfil>:<expira_epoch_s>.<hex(HMAC-SHA256(secreto, "<usuario>:<perfil>:<expira_epoch_s>"))>
  ```
  64 caracteres hexadecimales de firma; longitud total ≤ 255 B.
- **Node-Key**: los primeros 16 caracteres de
  `hex(HMAC-SHA256(secreto, "node:" + node_id))`. Se obtiene con
  `python3 auth/usuarios.py node-key <node_id>` y se configura en el nodo.
- Las contraseñas se almacenan **solo en AUTH**, como PBKDF2-HMAC-SHA256 con
  *salt* aleatorio de 16 B y 200 000 iteraciones.

## 9.7 Códigos de error

| Código | Nombre | Cuándo lo envía el SCS | ¿Cierra la conexión? |
|---|---|---|---|
| 400 | `BAD_FORMAT` | línea de inicio inválida, cabecera común ausente o no numérica, `Length` inválido, `TRANSPORTE` que no coincide con el canal, cabecera obligatoria del TIPO ausente, TIPO no válido en el papel de la conexión | No (sí si no se puede recuperar el encuadre: cabeceras > 4 096 B sin `CRLF CRLF`) |
| 401 | `UNAUTHENTICATED` | petición antes de `REGISTER`/`SESSION`; `Node-Key` incorrecta; token inválido o expirado; `Session` que no es la de la conexión | Sí para `Node-Key` incorrecta y token inválido/expirado |
| 403 | `FORBIDDEN` | el perfil no permite la consulta | No |
| 404 | `UNKNOWN_NODE` | `Node-Id` inexistente en una consulta | No |
| 409 | `ALREADY_REGISTERED` | el `Node-Id` ya tiene una sesión viva, o `REGISTER` repetido en la misma conexión | Sí (en una conexión nueva) |
| 408 | `TIMEOUT` | *(Fase 3)* conexión que no se identifica a tiempo, cliente inactivo, mensaje que no se completa, nodo que no responde un `COMMAND` | Sí, salvo en `ADMIN-CMD` |
| 422 | `INVALID_PARAM` | valor fuera de rango: `Udp-Port`, `Node-Id`, `Severity`, `Count`, `Filter`, `Types`, `Action`, parámetros de `set-interval`, métrica que el nodo no reporta, valor de telemetría fuera de rango | No |
| 429 | `RATE_LIMITED` | *(Fase 3)* más de `DMCP_RATE_LIMIT` mensajes por segundo en una conexión; AUTH: demasiados intentos fallidos | No |
| 500 | `INTERNAL` | registro de nodos lleno (64 nodos que no están `RETIRADO`) | Sí |
| 503 | `UNAVAILABLE` | *(Fase 3)* servidor lleno (`DMCP_MAX_CONN`); `ADMIN-CMD` a un nodo que no está conectado | Sí / No |

AUTH usa `400` (mensaje mal formado o TIPO desconocido) y `401` (credenciales o
token inválidos).

## 9.8 Ejemplos

Intercambio real capturado con el SCS y AUTH de la Fase 2, ejecutando el SCS con
`DMCP_PUBLIC_HOST=scs.telematica.local` (las líneas terminan en `\r\n`).

**Registro de un nodo:**

```
DMCP/1.0 REGISTER TCP
Seq: 1
Session: 0
Ts: 1793730542879
Node-Id: sensor-bodega-01
Node-Key: aba495d7b3ef6b9f
Udp-Port: 41000
Length: 44

metrics=cpu,temp,battery,status,availability
```
```
DMCP/1.0 REGISTER-ACK TCP
Seq: 1
Session: 6341
Ts: 1793730542879
Ack-Seq: 1
Telemetry-Interval: 5
Heartbeat-Interval: 10
Udp-Endpoint: scs.telematica.local:5000
Length: 0

```

**Telemetría (UDP):**

```
DMCP/1.0 TELEMETRY UDP
Seq: 1
Session: 6341
Ts: 1793730542879
Length: 41

cpu=0.41;temp=51.3;battery=0.87;status=ok
```

**Evento crítico y su confirmación:**

```
DMCP/1.0 EVENT TCP
Seq: 3
Session: 6341
Ts: 1793730543081
Flags: ACK_REQ
Event-Id: sensor-bodega-01-000009
Severity: critical
Event-Type: threshold-exceeded
Length: 37

temp=88.1; umbral=80.0; accion=alarma
```
```
DMCP/1.0 EVENT-ACK TCP
Seq: 3
Session: 6341
Ts: 1793730543081
Ack-Seq: 3
Event-Id: sensor-bodega-01-000009
Length: 0

```

**Autenticación y apertura de sesión:**

```
DMCP/1.0 AUTH-LOGIN TCP
Seq: 1
Session: 0
Ts: 1793730543082
Length: 33

user=operador1
password=operador1
```
```
DMCP/1.0 AUTH-TOKEN TCP
Seq: 1
Session: 0
Ts: 1793730543359
Ack-Seq: 1
Profile: operator
Expires-At: 1793731443
Length: 94

operador1:operator:1793731443.d63d41490aa8e9ff9559b43b7607a558386307961f15e1d0a653b1675f1419c2
```
```
DMCP/1.0 SESSION-ACK TCP
Seq: 1
Session: 6388
Ts: 1793730543361
Ack-Seq: 1
Profile: operator
Expires-At: 1793731443
Length: 0

```

**Consulta de histórico:**

```
DMCP/1.0 QUERY-HISTORY TCP
Seq: 3
Session: 6388
Ts: 1793730543361
Node-Id: sensor-bodega-01
Metric: temp
Count: 5
Length: 0

```
```
DMCP/1.0 RESPONSE TCP
Seq: 3
Session: 6388
Ts: 1793730543361
Ack-Seq: 3
Node-Id: sensor-bodega-01
Status: 200
Rows: 5
Metric: temp
Length: 140

ts=1793730542880;value=52.0
ts=1793730542880;value=88.1
ts=1793730542880;value=79.0
ts=1793730542880;value=60.2
ts=1793730542880;value=55.1
```

**Error:**

```
DMCP/1.0 ERROR TCP
Seq: 5
Session: 6388
Ts: 1793730543362
Ack-Seq: 5
Flags: ERR
Code: 404 UNKNOWN_NODE
Length: 19

Node-Id desconocido
```

## 9.9 Cambios respecto a la sintaxis preliminar de la Fase 1

| Punto | Fase 1 | Fase 2 |
|---|---|---|
| Tamaños de campo | pendientes | fijados en § 9.3 |
| `Code` de `ERROR` | código | `<n> <NOMBRE>`, p. ej. `400 BAD_FORMAT`; además `Flags: ERR` |
| `RESPONSE` | `Ack-Seq`, `Status` | también `Rows`; formato de filas fijado en § 9.4 |
| `Udp-Port` en `REGISTER` | listado | obligatorio (1–65 535) |
| `Node-Key` | secreto precompartido | derivada del `Node-Id` con el secreto de AUTH (§ 9.6): el SCS no necesita un archivo de claves |
| `DEREGISTER` | se confirma con `REGISTER-ACK` | igual, con `Status: 200` |
| `AUTH-LOGOUT` | `OK` o `ERROR` | se define el mensaje `OK` (`Status: 200`) |
| `Count` de `QUERY-HISTORY` | "≥ 5" | 1–20, por defecto 5 (el SCS guarda 20 muestras por métrica) |
| `Filter` | `state=active` | acepta los estados de § 7.2 y sus alias en inglés |

---
**Anterior:** [← 8. Alcance y trabajo restante](8-Alcance-y-trabajo-restante) · **Siguiente:** [10. Implementación de la Fase 2 →](10-Implementacion-Fase-2) · [11. Fase 3 →](11-Fase-3-Concurrencia-Resiliencia)
