# 11. Fase 3 — Concurrencia, resiliencia y pruebas

Esta fase completa el sistema: el SCS atiende muchos nodos y clientes a la vez,
vigila a los nodos con temporizadores, controla los errores definidos en la
especificación y habilita los mensajes que habían quedado pendientes
(`SUBSCRIBE`/`UPDATE` y `ADMIN-CMD`/`COMMAND`). Todo se verifica con cuatro
baterías de pruebas automáticas.

## 11.1 Modelo de concurrencia del SCS

### Estrategia elegida: un hilo por conexión, con límite

```mermaid
flowchart LR
    subgraph SCS["SCS (un proceso)"]
        M["main<br/>accept()"]
        U["hilo UDP<br/>recvfrom()"]
        W["watchdog<br/>cada 1 s"]
        N["notificador<br/>UPDATE"]
        T1["hilo conexión 1<br/>nodo"]
        T2["hilo conexión 2<br/>cliente"]
        Tn["hilo conexión n"]
        S[("estado<br/>(mutex)")]
        Q[["cola de avisos"]]
    end
    M -- "pthread_create" --> T1 & T2 & Tn
    T1 & T2 & Tn & U & W --> S
    S -- "notify_push()" --> Q --> N
    N -- "UPDATE (send no bloqueante)" --> T2
    T2 -- "ADMIN-CMD → COMMAND" --> T1
```

| Hilo | Cantidad | Qué hace | Código |
|---|---|---|---|
| principal | 1 | `accept()`; si hay menos de `DMCP_MAX_CONN` conexiones crea un hilo; si no, responde `ERROR 503` y cierra | `main.c` → `main()` |
| conexión | 1 por conexión TCP | lee, interpreta y responde los mensajes de esa conexión (nodo o cliente) | `handlers.c` → `handle_tcp_connection()` |
| UDP | 1 | recibe toda la telemetría | `main.c` → `udp_loop()` |
| watchdog | 1 | cada segundo aplica los temporizadores de los nodos y vacía el búfer del log | `main.c` → `watchdog_loop()`, `state.c` → `state_watchdog()` |
| notificador | 1 | saca avisos de la cola y envía `UPDATE` a los suscriptores | `notify.c` → `notifier()` |

### Por qué esta estrategia

| Alternativa | Ventaja | Por qué no se eligió |
|---|---|---|
| Servidor iterativo | Simple | Cada nodo mantiene **abierta** su conexión de control: con un solo flujo de ejecución el segundo nodo nunca sería atendido. |
| `fork()` por conexión | Aislamiento total | El estado (registro, histórico, eventos) debe ser **compartido**; entre procesos haría falta memoria compartida o IPC. |
| `select()`/`poll()` en un hilo | Pocos recursos con miles de conexiones | Obliga a escribir cada protocolo como máquina de estados no bloqueante (lecturas parciales, envíos parciales, temporizadores por conexión). Es mucho más código para una escala (decenas de nodos y clientes) que no lo necesita. |
| *Pool* fijo de hilos | Acota los recursos | Una conexión de nodo o de suscriptor ocupa su hilo **todo el tiempo**: con un *pool* de *n* hilos, *n* nodos lo agotarían. |
| **Hilo por conexión + límite** | Código secuencial y legible (cada hilo sigue la máquina de estados de § 7), estado compartido en memoria, bloqueos de E/S aislados por conexión. El enunciado permite hilos (requisito 10). | El costo crece con las conexiones; por eso se limita con `DMCP_MAX_CONN` (128) y cada conexión tiene tiempos máximos de lectura y escritura. |

### Sincronización

| Recurso compartido | Protección | Lo usan |
|---|---|---|
| Registro de nodos, histórico, eventos | `mu` en `state.c` | hilos de conexión, UDP, watchdog |
| Archivo de logs y consola | `log_mu` en `log.c` | todos |
| Envíos por una conexión | `tx_mu` en cada `conn_t` (también protege su `Seq`) | el hilo de la conexión, el notificador (`UPDATE`) y el hilo de un administrador (`COMMAND`) |
| Suscripciones | `subs_mu` en `notify.c` | hilos de conexión, notificador |
| Cola de avisos | `q_mu` + variable de condición | quien publica, notificador |
| Comandos pendientes | `cmd_mu` + variable de condición | hilo del administrador, hilo del nodo |

Reglas que evitan interbloqueos y que un cliente lento frene al resto:

1. **Orden fijo de bloqueo:** `mu` (estado) → `tx_mu` (envío). Ningún camino toma
   `tx_mu` y luego `mu`.
2. **Con el estado bloqueado nunca se hace E/S bloqueante.** Los avisos para los
   suscriptores se copian a una cola (operación de microsegundos) y los envía el
   notificador. `notify_push()` ni siquiera toma `subs_mu`.
3. **Los envíos asíncronos no bloquean** (`MSG_DONTWAIT`): si el búfer de un
   suscriptor está lleno, se pierde ese `UPDATE` (§ 6.2: tolera pérdidas) y se
   cuenta. Si un envío no bloqueante sale a medias, se termina para no romper el
   encuadre del flujo.
4. **Todo envío bloqueante tiene plazo** (`SO_SNDTIMEO` = 5 s): un cliente que
   deja de leer no retiene un hilo indefinidamente.
5. Una conexión se da de baja de las suscripciones **antes** de liberarse, y un
   nodo deja de ser accesible para `ADMIN-CMD` (se borra su `ctrl_conn` con `mu`
   tomado) antes de cerrar su socket. Así ningún hilo usa memoria ya liberada.

### Un problema de rendimiento encontrado con la prueba de carga

La primera versión hacía `fflush()` del archivo de logs en cada línea. En la
prueba de carga (70 conexiones) todo el servidor quedaba serializado en esa
escritura a disco: 236 consultas/s, latencia p50 de 120 ms, y la telemetría se
procesaba con **7 s de atraso** (llegaba después de que el nodo se retiraba y se
descartaba). Ahora el archivo tiene un búfer de 64 KiB que el watchdog vacía cada
segundo; la consola sigue escribiéndose línea por línea. Resultado: **968
consultas/s, p50 0.5 ms**, 400/400 datagramas procesados. Si el proceso muere con
`kill -9` se puede perder como mucho el último segundo del archivo; `SIGTERM` y
`SIGINT` lo cierran ordenadamente.

## 11.2 Temporizadores

| Quién | Temporizador | Valor (variable) | Al expirar | Código |
|---|---|---|---|---|
| SCS | sin `HEARTBEAT` de un nodo | 2 × `Heartbeat-Interval` | `ACTIVO` → `SOSPECHOSO`, `UPDATE` de estado | `state_watchdog()` |
| SCS | sin `HEARTBEAT` de un nodo | 3 × `Heartbeat-Interval` | → `DESCONECTADO`, evento `connectivity-loss` (critical), `shutdown()` de la conexión de control | `mark_disconnected()` |
| SCS | retención en `DESCONECTADO` | 600 s (`DMCP_RETENTION`) | → `RETIRADO`; el hueco puede reutilizarse si el registro se llena | `state_watchdog()` |
| SCS | conexión sin `REGISTER`/`SESSION` | 30 s (`DMCP_IDENT_TIMEOUT`) | `ERROR 408` y cierre | `handle_tcp_connection()` |
| SCS | cliente inactivo o mensaje a medias | 300 s (`DMCP_CLIENT_IDLE`); sin límite mientras está suscrito | `ERROR 408` y cierre | ídem (`SO_RCVTIMEO`) |
| SCS | espera de `COMMAND-RESULT` | 5 s (`DMCP_COMMAND_TIMEOUT`) | `ERROR 408` al administrador | `handle_admin_cmd()` |
| SCS | envío a un par que no lee | 5 s (`SO_SNDTIMEO`) | se cierra la conexión | `main()` |
| Nodo | espera de `REGISTER-ACK` | 3 s, 3 intentos | *backoff* 5, 10, 20 … 60 s | `Node.register()` |
| Nodo | espera de `EVENT-ACK` | 2 s, 3 intentos (mismo `Event-Id`) | `DEGRADADO`; el evento se guarda en disco | `Node.deliver_event()` |
| Nodo | espera de `HEARTBEAT-ACK` | 2 × `Heartbeat-Interval` | `DEGRADADO` → `RECONECTANDO` | `Node.send_heartbeat()` |
| Nodo | resolución DNS / conexión fallida | *backoff* 5, 10, 20 … 60 s | reintentar; el proceso no termina | `Node.connect_and_register()` |
| Cliente | espera de `RESPONSE` | 5 s | reintento con una sesión nueva; después informa el error | `Client.query()` |
| Cliente | `401` (token expirado) / `408` (sesión cerrada por inactividad) | — | nuevo `AUTH-LOGIN` / nueva `SESSION` y repite la consulta | `Client.query()` |
| AUTH | 5 contraseñas incorrectas desde una IP | 60 s (`DMCP_AUTH_FAIL_WINDOW`) | `ERROR 429` a esa IP hasta que pase la ventana | `AuthServer.blocked()` |

## 11.3 Control de errores

Cada situación que pide el enunciado, cómo se detecta, qué hace el sistema y qué
prueba lo verifica (`P` = `prueba_protocolo.py`, `F3` = `prueba_fase3.py`,
`R` = `prueba_resiliencia.py`, `C` = `prueba_carga.py`).

| Situación | Detección | Comportamiento | Prueba |
|---|---|---|---|
| **Mensaje con formato incorrecto** (línea de inicio, cabecera común ausente o no numérica, transporte equivocado, bytes binarios) | `parse_head()` | `ERROR 400`, se descarta el mensaje y **se mantiene la conexión** | P1, F3-7 |
| Encuadre irrecuperable (cabeceras > 4096 B sin `CRLF CRLF`) | `dmcp_recv_tcp()` | `ERROR 400` y cierre | F3-7 |
| `Length` absurdo | `parse_head()` | `ERROR 400` | F3-7 |
| Par que desaparece a mitad de un mensaje | `recv()` = 0 | se libera la conexión sin afectar al resto | F3-7 |
| **Parámetros inválidos** (`Severity`, `Count`, `Filter`, `Types`, `Action`, `set-interval`, `Udp-Port`) | validación en cada `handle_*` | `ERROR 422` | P5, P7, F3-3, F3-4 |
| Telemetría con valores fuera de rango (`cpu`, `battery` ∉ [0, 1], `temp` ∉ [−100, 200], `availability` ∉ {0, 1}) | `check_metric_value()` | se descarta el datagrama completo; `ERROR 422` por UDP si pidió `ACK_REQ` | F3-1 |
| Autenticación: `Node-Key` incorrecta, token falso o expirado, `Session` ajena | `auth.c`, `dispatch()` | `ERROR 401` (y cierre en los tres primeros) | P3, P4, F3-5 |
| Perfil insuficiente | `required_profile()` | `ERROR 403` | P3, F3-3, F3-4 |
| **Desconexión ordenada de un nodo** | `DEREGISTER` | `REGISTER-ACK`, `RETIRADO` | P8, R |
| **Desconexión abrupta de un nodo** (proceso muerto, red caída) | `recv()` = 0 | `DESCONECTADO` + evento `connectivity-loss` | P8, F3-2 |
| **Nodo colgado** (proceso congelado, socket abierto pero mudo) | watchdog | `SOSPECHOSO` → `DESCONECTADO` + `connectivity-loss`; el SCS cierra la conexión | F3-2, R4 |
| **Fallas en la comunicación:** el SCS cae | el nodo ve el socket cerrado | `RECONECTANDO` → *backoff* → nuevo `REGISTER`; los eventos sin ACK se guardan en disco y se reenvían | R2, R3 |
| AUTH cae | `connect()` falla | las sesiones abiertas siguen (el SCS valida tokens localmente); un login nuevo informa el error sin romper el cliente | R7 |
| Fallo de DNS | `getaddrinfo` | se registra y se reintenta con *backoff*; el proceso no termina | R8 |
| **Nodos desconocidos** | búsqueda en el registro | consultas → `404`; `ADMIN-CMD` → `404`; `SUBSCRIBE` → `404`; datagrama de sesión desconocida → descarte silencioso | P6, P7, F3-3, F3-4 |
| Nodo existente pero no conectado | `state_with_node_conn()` | `ADMIN-CMD` → `503` | F3-4 |
| **Expiración de temporizadores** | § 11.2 | `408` / transiciones de estado / reintentos | F3-2, F3-4, F3-5 |
| **Pérdida de mensajes:** telemetría | huecos en `Seq` | se cuentan (`telemetry_lost`); no se pide retransmisión (§ 6.3) | F3-1, R5 |
| Pérdida de mensajes: eventos | sin `EVENT-ACK` | 3 retransmisiones con el mismo `Event-Id`; luego cola en disco | P5, R3 |
| **Duplicación de mensajes:** telemetría | ventana de 64 `Seq` | se descarta y se cuenta (`telemetry_dup`); con `ACK_REQ` se confirma igual | F3-1, R5 |
| Telemetría fuera de orden | `Seq` menor no visto | se descarta y se cuenta (`telemetry_late`); deja de contarse como perdida | F3-1 |
| Duplicación de eventos (retransmisión) | `Event-Id` ya guardado | se confirma otra vez pero se guarda una sola vez | P5, C |
| `COMMAND-RESULT` tardío o desconocido | `Command-Id` sin espera | se descarta y se registra | F3-4 |
| Exceso de peticiones | > `DMCP_RATE_LIMIT` (50) mensajes en 1 s por conexión | `ERROR 429` a cada mensaje sobrante; la conexión sigue | F3-6 |
| Demasiadas conexiones | > `DMCP_MAX_CONN` (128) | `ERROR 503` y cierre de la nueva conexión | F3-6 |
| Fuerza bruta contra AUTH | 5 fallos/IP en 60 s | `ERROR 429` | F3-8 |
| Ataque *slowloris* (mensaje que nunca se completa) | `SO_RCVTIMEO` | `ERROR 408` y cierre | F3-5 |
| Suscriptor que no lee | `send(MSG_DONTWAIT)` falla | se pierde ese `UPDATE`, se cuenta; nadie más se bloquea | diseño (§ 11.1) |

## 11.4 `SUBSCRIBE` / `UPDATE`

Un cliente con perfil `operator` o `admin` se suscribe en su misma sesión:

```
DMCP/1.0 SUBSCRIBE TCP            →   DMCP/1.0 RESPONSE TCP
Node-Id: sensor-bodega-01  (o all)    Ack-Seq: 7
Types: state,event         (opcional) Node-Id: sensor-bodega-01
                                      Status: 200
                                      Rows: 0
                                      Types: state,event
```

Desde ese momento el SCS envía `UPDATE` sin que se pidan, intercalados con las
respuestas normales. Un `UPDATE` **no lleva `Ack-Seq`**: así el cliente lo
distingue de una respuesta (`dmcp.Connection.request(on_async=…)`).

```
DMCP/1.0 UPDATE TCP
Seq: 12
Session: 6862
Ts: 1793749977709
Node-Id: sensor-a
Update-Type: telemetry
Length: 62

seq=14;cpu=0.51;temp=61.7;battery=0.66;status=ok;availability=1
```

| `Update-Type` | Cuándo | Cuerpo |
|---|---|---|
| `state` | cada transición de § 7.2 | `state=<nuevo>;prev=<anterior>;reason=<motivo>` |
| `telemetry` | cada `TELEMETRY` aceptado | `seq=<n>;` + las muestras |
| `event` | cada `EVENT` nuevo y cada `connectivity-loss` | `id=…;severity=…;type=…;ts=…;desc=…` |

`Types` admite cualquier combinación de `state`, `telemetry`, `event` (por defecto,
las tres). Una nueva `SUBSCRIBE` reemplaza a la anterior. `UNSUBSCRIBE` (sin
cabeceras) la cancela y responde `RESPONSE`. Cerrar la conexión también la
cancela. Mientras hay suscripción no se aplica el límite de inactividad.
Errores: `403` (perfil `viewer`), `404` (`Node-Id` inexistente), `422` (`Types`
desconocido).

## 11.5 `ADMIN-CMD` → `COMMAND` → `COMMAND-RESULT`

```mermaid
sequenceDiagram
    participant A as Cliente admin
    participant S as SCS
    participant N as Nodo
    A->>S: ADMIN-CMD (Node-Id, Action, cuerpo: parámetros)
    Note over S: valida perfil (403), Action (422),<br/>nodo existe (404) y está conectado (503)
    S->>N: COMMAND (Command-Id: cmd-7, Action) por la conexión de control
    Note over S: espera hasta DMCP_COMMAND_TIMEOUT
    N->>S: COMMAND-RESULT (Ack-Seq, Command-Id: cmd-7, Status: ok|error, cuerpo: detalle)
    S->>A: RESPONSE (Command-Id, Result: ok|error, cuerpo: detalle)
    Note over S,A: si el nodo no responde a tiempo: ERROR 408
```

| `Action` | Parámetros (cuerpo) | Efecto en el nodo |
|---|---|---|
| `set-interval` | `telemetry=<1-3600>` | cambia el periodo de `TELEMETRY` |
| `read-now` | — | envía una `TELEMETRY` de inmediato |
| `reset` | — | reinicia el sensor simulado y sus alarmas |

El nodo puede recibir un `COMMAND` en cualquier momento, incluso mientras espera
la respuesta a su propio `HEARTBEAT` o `EVENT`: `Connection.request()` lo entrega a
`Node.on_async()`, que lo atiende y sigue esperando su respuesta.

## 11.6 Cambios en el nodo y en el cliente

**Nodo** (`node/nodo.py`):
- Estado `DEGRADADO` de la [máquina § 7.1](7-Maquinas-de-estado): se entra cuando
  falta un `HEARTBEAT-ACK` o un `EVENT-ACK` y se sale con el siguiente ACK.
- **Cola de eventos en disco** (`node/cola-<id>.json`, escritura atómica): un
  evento que no se confirma tras 3 intentos, o que ocurre sin conexión, se guarda y
  se reenvía con el mismo `Event-Id` en cuanto el nodo vuelve a registrarse.
- `Event-Id` = `<node_id>-<arranque hex>-<n>`: es único aunque el proceso se
  reinicie (si no, el SCS tomaría los eventos nuevos como duplicados).
- Atiende `COMMAND`. `kill -USR1 <pid>` genera un evento manual (para pruebas).
- `--perdida P` y `--duplicar P` simulan pérdida y duplicación de telemetría.

**Cliente** (`client/cliente.py`): comandos `monitor [id|all] [s]` (suscripción en
vivo), `cmd <id> <acción> [k=v]` (admin) y `logout`; reabre la sesión ante un
`408`.

**GUI** (`client/gui.py`, tkinter): tabla de nodos con su estado en color, las
últimas 5 muestras de cada métrica del nodo seleccionado, los eventos recientes y
botones de comandos para el perfil `admin`. Se actualiza sola: un hilo abre una
segunda sesión, se suscribe a todo y cada `UPDATE` provoca un refresco; además
refresca cada 5 s.

```bash
python3 client/gui.py --auth-host auth.telematica.local --scs-host scs.telematica.local
```

**AUTH**: limita los intentos fallidos por IP (`429`) y `DMCP_TOKEN_TTL` permite
cambiar la vida del token.

## 11.7 Pruebas

```bash
bash scripts/pruebas.sh               # las cuatro baterías (≈ 2 min)
bash scripts/pruebas.sh fase3         # solo una: protocolo | fase3 | carga | resiliencia
```

Cada batería arranca su propio SCS y AUTH. Para que los temporizadores no tarden
minutos, las de protocolo y Fase 3 usan `Heartbeat-Interval` = 1 s,
identificación 2 s, inactividad 3 s, comando 2 s, retención 4 s y un máximo de 40
conexiones. El resumen queda en `logs/pruebas.txt` y cada salida en
`logs/prueba-<nombre>.txt`.

| Batería | Qué cubre | Resultado |
|---|---|---|
| `prueba_protocolo.py` | reglas de la Fase 2: formato, encuadre, autenticación, registro, eventos, telemetría, consultas, cierre | **37/37** |
| `prueba_fase3.py` | duplicados/pérdidas/desorden UDP, watchdog, `SUBSCRIBE`, `ADMIN-CMD`, temporizadores de conexión, tasa, límite de conexiones, entradas hostiles, fuerza bruta | **48/48** |
| `prueba_carga.py` | 20 nodos + 50 clientes simultáneos durante 10 s | **4/4** |
| `prueba_resiliencia.py` | procesos reales: SCS que muere y vuelve, evento sin SCS, nodo congelado, pérdidas, comandos, AUTH caído, DNS | **23/23** |

### Carga

```
20 nodos y 50 clientes concurrentes durante 10 s (70 conexiones TCP simultáneas)…

  consultas:   9713 en 10.0 s (968/s)
  latencia:    media 1.21 ms, p50 0.53 ms, p95 3.39 ms, p99 10.84 ms, máx 44.00 ms
  telemetría:  enviada 400, recibida por el SCS 400
  eventos:     enviados 82, confirmados 82, guardados 82
  errores:     0
```

Las 968 consultas/s son el máximo que piden los clientes (50 × 20/s); el SCS no
es el cuello de botella.

### Resiliencia

```
R1. Los nodos arrancan antes que el SCS
  [OK] sin SCS, los nodos siguen vivos (ESPERA_RETRY)
  [OK] al aparecer el SCS, ambos nodos se registran solos  — 4.0 s
R2. El SCS muere (kill -9) y vuelve
  [OK] los nodos no terminan al perder el SCS
R3. Evento mientras el SCS no está
  [OK] el evento se guarda en la cola en disco del nodo  — 0.3 s
  [OK] R2: con el SCS de vuelta, los nodos se registran otra vez  — 3.4 s
  [OK] R3: el evento pendiente llega al SCS tras reconectar  — 0.0 s
  [OK] R3: …y la cola en disco queda vacía
R4. Un nodo se congela (SIGSTOP)
  [OK] el SCS lo marca SOSPECHOSO  — 2.7 s
  [OK] …después DESCONECTADO  — 1.0 s
  [OK] …con evento connectivity-loss
  [OK] el otro nodo no se ve afectado
  [OK] al reanudarlo, detecta la conexión cerrada y vuelve a ACTIVO  — 0.3 s
R5. Pérdida y duplicación de telemetría
  [OK] el SCS cuenta las muestras perdidas  — perdidas=3
  [OK] el SCS descarta y cuenta los duplicados  — duplicados=1
  [OK] el histórico solo tiene muestras únicas  — rx=8
R6. ADMIN-CMD hacia un nodo real
  [OK] set-interval telemetry=3 → Result: ok  — telemetry_interval 1 → 3 s
  [OK] read-now → Result: ok  — lectura inmediata programada
R7. AUTH cae
  [OK] con AUTH arriba el cliente inicia sesión
  [OK] con AUTH caído, la sesión abierta sigue consultando (el token se valida en el SCS)
  [OK] un login nuevo falla con un mensaje claro, sin traza de error
R8. Fallo de DNS
  [OK] el nodo sigue vivo y reintenta  — 2 intentos
Cierre ordenado
  [OK] Ctrl+C en el nodo → DEREGISTER → RETIRADO  — 0.0 s
  [OK] SIGTERM al SCS → termina y lo deja en el archivoDeLogs
```

El nodo deja en su salida el recorrido por la [máquina de estados § 7.1](7-Maquinas-de-estado):

```
18:51:27.475 [estado] CONECTANDO → ESPERA_RETRY  (reintento en 5 s)
18:51:32.539 [estado] REGISTRANDO → ACTIVO  (sesión 6398)
18:51:32.592 [estado] ACTIVO → RECONECTANDO
18:51:32.626 [estado] CONECTANDO → ESPERA_RETRY  (reintento en 5 s)
18:51:34.293 evento res-sensor-1-6aea737f-1 guardado en resiliencia-cola-res-sensor-1.json (SCS no disponible)
18:51:37.693 [estado] REGISTRANDO → ACTIVO  (sesión 7857)
18:51:37.701 reenviando 1 evento(s) pendiente(s)
18:51:54.369     comando cmd-1 (set-interval): telemetry_interval 1 → 3 s
18:52:09.391 [estado] ACTIVO → DETENIENDO
```

### Limitaciones conocidas

- El estado del SCS está en memoria (decisión A9): si el SCS se reinicia, los
  nodos se vuelven a registrar solos, pero el histórico anterior se pierde.
- `AUTH-LOGOUT` revoca el token en AUTH, pero el SCS no consulta esa lista: un
  token robado sigue sirviendo en el SCS hasta que expira (15 min). Es el costo
  de validar localmente sin una llamada de red por petición (A3).
- La telemetría perdida se cuenta pero no se recupera, por diseño (§ 6.3).

## 11.8 Guía para la sustentación

| Pregunta probable | Dónde mirar |
|---|---|
| ¿Dónde se crea, enlaza y pone a escuchar el socket? | `server/src/main.c` → `open_socket()` |
| ¿Cómo atiende varios clientes sin bloquearse? | § 11.1; `main()` → `start_thread(tcp_worker)` |
| ¿Cómo se sabe dónde termina un mensaje en TCP? | `dmcp.c` → `dmcp_recv_tcp()`: `CRLF CRLF` + `Length`, el resto queda en el búfer |
| ¿Por qué UDP para la telemetría y TCP para los eventos? | [§ 6](6-Analisis-TCP-UDP) |
| ¿Qué pasa si se pierde o se duplica un datagrama? | `state.c` → `state_telemetry()` (ventana de `Seq`) |
| ¿Qué pasa si se pierde un `EVENT`? | `nodo.py` → `deliver_event()` y `EventQueue`; `state_event()` deduplica |
| ¿Cómo se detecta un nodo caído? | `state_watchdog()`, `mark_disconnected()` |
| ¿Cómo valida el SCS a un usuario sin tener los usuarios? | `auth.c` → `auth_verify_token()` (HMAC), [§ 9.6](9-Especificacion-DMCP) |
| ¿Por qué no hay interbloqueos? | § 11.1, reglas de sincronización |
| ¿Dónde está la resolución de nombres y qué pasa si falla? | `dmcp.resolve()`, `Node.connect_and_register()`; prueba R8 |
| ¿Dónde se registran las peticiones con IP y puerto? | `log.c` → `log_msg()` |

---
**Anterior:** [← 10. Implementación de la Fase 2](10-Implementacion-Fase-2) · [Inicio](Home)
