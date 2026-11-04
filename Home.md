# Sistema de Monitoreo Distribuido y Control

Proyecto del curso Internet: Arquitectura y Protocolos (Telemática), 2026-2.

Una organización tiene una infraestructura distribuida de nodos (sensores,
equipos de red, dispositivos IoT) que hay que supervisar de forma remota. Cada
nodo reporta su estado de forma periódica y avisa de los eventos críticos que
ocurren. Un servidor central reúne toda esa información, mantiene el estado de la
infraestructura y responde las consultas de los clientes de administración.

La comunicación se hace con **DMCP** (*Distributed Monitoring and Control
Protocol*), un protocolo de capa de aplicación diseñado para el proyecto sobre un
transporte híbrido: UDP para la telemetría periódica y TCP para el registro, la
autenticación, los eventos críticos y las consultas.

## Componentes

| Componente | Lenguaje | Rol |
|---|---|---|
| SCS — Servidor Central de Supervisión | C (sockets Berkeley) | Recibe telemetría y eventos, mantiene el estado, responde consultas y atiende varios clientes a la vez |
| Nodo | Python | Reporta telemetría por UDP y eventos por TCP |
| Cliente de Administración | Python | Autentica, consulta el estado instantáneo y el histórico |
| AUTH — Servicio de Autenticación | Python | Gestiona usuarios y perfiles, emite tokens de sesión firmados |

## Fase 1 — Diseño y arquitectura

La sintaxis del protocolo y las máquinas de estado de esta fase son una primera
versión; se afinan durante la implementación en las fases siguientes.

| # | Página | Contenido |
|---|---|---|
| 1 | [Descripción del problema](1-Descripcion-del-problema) | Qué resuelve el sistema, objetivos y alcance de la fase |
| 2 | [Arquitectura](2-Arquitectura) | Composición mínima, componentes, decisiones de diseño y configuración |
| 3 | [Entidades participantes](3-Entidades-participantes) | Nodo, SCS, Cliente, AUTH y DNS |
| 4 | [Protocolo DMCP](4-Protocolo-DMCP) | Formato de mensajes, catálogo, sintaxis y ejemplos |
| 5 | [Reglas de comunicación](5-Reglas-de-comunicacion) | Establecimiento, confirmaciones, temporizadores y manejo de excepciones |
| 6 | [Análisis TCP vs UDP](6-Analisis-TCP-UDP) | La decisión de transporte, justificada mensaje a mensaje |
| 7 | [Máquinas de estado](7-Maquinas-de-estado) | Nodo, cliente y las sesiones correspondientes en el SCS |
| 8 | [Alcance y trabajo restante](8-Alcance-y-trabajo-restante) | Qué queda para las Fases 2 y 3 |
|   | [Glosario](Glosario) | Términos |

## Fase 2 — Implementación de la comunicación básica

| # | Página | Contenido |
|---|---|---|
| 9 | [Especificación de DMCP/1.0](9-Especificacion-DMCP) | Especificación consolidada tipo RFC: primitivas, tamaños de campo, cuerpos, procedimientos, códigos y ejemplos reales |
| 10 | [Implementación de la Fase 2](10-Implementacion-Fase-2) | Dónde está cada requisito en el código, compilación y ejecución, pruebas y evidencias |

## Fase 3 — Concurrencia, resiliencia y pruebas

| # | Página | Contenido |
|---|---|---|
| 11 | [Concurrencia, resiliencia y pruebas](11-Fase-3-Concurrencia-Resiliencia) | Modelo de concurrencia y su justificación, temporizadores, control de errores, `SUBSCRIBE`/`ADMIN-CMD`, GUI, pruebas y guía para la sustentación |

## Avance

- [x] Fase 1 — Diseño y arquitectura (9 de septiembre)
- [x] Fase 2 — Implementación de la comunicación básica (23 de septiembre)
- [x] Fase 3 — Concurrencia, resiliencia y pruebas (30 de septiembre)

El código está en el repositorio
[`sarboledag/proyectotelematica1`](https://github.com/sarboledag/proyectotelematica1).

## Equipo

- Santiago Arboleda ([@sarboledag](https://github.com/sarboledag))
- Samuel Orozco
