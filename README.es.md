# Asistente de IA para agendamiento en WhatsApp

[English](README.md) | [Português](README.pt-BR.md) | **Español**

Asistente de IA que atiende a los clientes de una barbería en WhatsApp, por texto y audio, y agenda, lista y cancela citas directamente en el sistema de agendamiento del establecimiento.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

> **Aviso:** el código fuente es privado porque se trata de un proyecto desarrollado para un cliente. Este repositorio contiene solo documentación técnica. Hay demostración disponible a pedido: ver [Autor y contacto](#autor-y-contacto).

---

## Problema y resultado

La atención dependía de respuestas manuales en WhatsApp. Los mensajes enviados fuera del horario comercial o durante las atenciones podían quedar sin respuesta.

La asistente pasó a atender **las 24 horas, los 7 días de la semana**, en el ciclo completo: dudas, consulta de horarios, agendamiento, listado y cancelación. En el primer trimestre de operación, la solución **contribuyó a un aumento del 30% en la facturación del cliente**.

Está en producción con un cliente piloto desde 2026 y ahora se está evolucionando hacia un producto multicliente (ver el [Roadmap](#roadmap)).

## Funcionalidades

- **Texto y audio:** los mensajes de voz se transcriben y se tratan como texto.
- **Servicios y precios:** catálogo leído del sistema de agendamiento.
- **Consulta de horarios:** por fecha, servicio y franja del día (mañana, tarde o noche).
- **Agendamiento, listado y cancelación:** realizados directamente en el sistema de agendamiento, sin paso manual.
- **Cambio de nombre e información del establecimiento:** el cliente puede corregir su nombre; la dirección y otros datos vienen del sistema.
- **Registro guiado:** los clientes nuevos se registran en el primer contacto; quien ya es cliente se reconoce por el teléfono, sin preguntas.
- **Panel administrativo web:** inicio de sesión, conexión de WhatsApp por código QR, edición de las reglas de negocio de la asistente y un feed de eventos operativos.
- **Handoff a un agente humano:** la asistente se pausa sola cuando alguien del equipo responde en la conversación.
- **Agrupación de mensajes:** los mensajes seguidos del mismo cliente reciben una única respuesta.

## Arquitectura

El código sigue una **arquitectura modular por dominio, con fronteras entre módulos validadas por pruebas**. Cada carpeta se ocupa de un tema: `whatsapp/` (conexión, recepción, agrupación, handoff, registro), `ai/` (prompt, bucle de herramientas, historial, guardrail), un gateway del sistema de agendamiento (cliente HTTP, rate limit, catálogo, horarios, citas), `panel/` (panel web), `db/` (conexión SQLite y migraciones idempotentes) y `utils/` (funciones puras).

Las dependencias van en un solo sentido: `db/` y `utils/` no importan nada de las carpetas de dominio, el gateway no conoce WhatsApp ni la IA, y el panel recibe el estado de WhatsApp por parámetro. Los archivos son pequeños: el más grande tiene unas 200 líneas.

| Módulo | Responsabilidad |
|---|---|
| `whatsapp/` | Conexión y reconexión, recepción, agrupación, handoff, registro |
| `ai/` | Prompt en capas, bucle de herramientas, ventana de historial, guardrail, transcripción de audio |
| Gateway de agendamiento | Cliente HTTP, cola de rate limit, catálogo, horarios, citas, cancelación |
| `panel/` | Panel renderizado en el servidor: autenticación, cuentas, código QR, edición del prompt, eventos |
| `db/` | Conexión SQLite y migraciones idempotentes |
| `utils/` | Funciones puras: teléfono, fechas y zona horaria, validación, texto |

```mermaid
flowchart LR
    U["Cliente en WhatsApp"] -->|"texto o audio"| G["Gateway de WhatsApp<br/>(descarta eventos antiguos)"]
    G -->|"respuesta del equipo"| HP["Pausa el bot por 1 h"]
    G --> B["Agrupación por teléfono<br/>(ventana de silencio + tope)"]
    B --> Q["Cola por teléfono"]
    Q --> H{"¿Bot pausado?"}
    H -->|"sí"| X["Sin respuesta"]
    H -->|"no"| T["Transcripción de audio"]
    T --> R{"¿Cliente registrado?"}
    R -->|"no"| ON["Registro determinístico"]
    R -->|"sí"| L["LLM con herramientas<br/>(rondas limitadas)"]
    L <-->|"llamadas a herramientas"| V["Validación en el servidor<br/>y reglas de negocio"]
    V --> A["Cliente de la API de agendamiento<br/>(cola de rate limit + caché)"]
    A <--> EXT[("Sistema de agendamiento")]
    ON --> A
    L --> GR["Guardrail:<br/>acción afirmada vs. ejecutada"]
    ON --> OUT["Respuesta con tiempo humanizado"]
    GR --> OUT
    OUT --> G
```

## Decisiones técnicas

**1. Agentic RAG vía function calling, sin base de datos vectorial**
- *Problema:* los servicios, precios, horarios y citas del cliente cambian todo el tiempo y ya viven en el sistema de agendamiento.
- *Solución:* el modelo recibe herramientas tipadas y busca los datos bajo demanda. No hay embeddings que mantener sincronizados, y las respuestas siempre usan datos reales.

**2. Contexto de negocio editable y ventana deslizante**
- *Problema:* un historial largo aumenta el costo de tokens, y las reglas de negocio fijas en el código exigen un deploy por cada cambio.
- *Solución:* el prompt tiene dos capas: un núcleo fijo en el código (reglas de las herramientas, seguridad), que tiene prioridad, y un texto de negocio que el dueño edita en el panel. Solo los últimos 3 turnos del cliente van al modelo, y las conversaciones inactivas se descartan después de 2 horas.

**3. Caché en dos niveles**
- *Problema:* consultar la API externa en cada mensaje es lento y consume una cuota de solicitudes cobradas.
- *Solución:* el catálogo queda en caché por 24 horas. La disponibilidad de las próximas 48 horas siempre se consulta en tiempo real; las fechas más lejanas usan un TTL de 2 horas. Las citas, cancelaciones y la agenda del propio cliente nunca vienen de la caché.

**4. Rate limit con cola**
- *Problema:* la API de agendamiento limita las solicitudes por minuto y por hora, y las conversaciones simultáneas pueden superar ese límite.
- *Solución:* toda llamada pasa por una cola (p-queue). El cliente lee los encabezados `X-RateLimit-*` de la API, espera la liberación cuando la espera es corta y, cuando es larga, responde al cliente con un mensaje fijo de "inestabilidad momentánea" en lugar de superar el límite.

**5. Abstracción del catálogo en el adapter**
- *Problema:* la API externa devuelve campos inconsistentes e identificadores internos que no deben llegar al cliente.
- *Solución:* el adapter normaliza las respuestas a un formato compacto. La IA usa los identificadores solo en las llamadas a herramientas y nunca los muestra, lo que también ahorra tokens.

**6. Pausa automática cuando un humano toma la conversación**
- *Problema:* la IA y un agente respondiendo al mismo tiempo confunden al cliente.
- *Solución:* cualquier mensaje enviado desde la propia cuenta del establecimiento pausa a la asistente en esa conversación por 1 hora. Una frase de reanudación termina la pausa antes.

**7. Errores de la API clasificados y traducidos**
- *Problema:* las fallas externas llegarían al cliente como errores técnicos, y una inestabilidad no es lo mismo que un dato inválido.
- *Solución:* las respuestas 5xx y la falta de respuesta se tratan como inestabilidad; las respuestas 4xx son rechazos de negocio (como un correo duplicado). Ambas se convierten en resultados estructurados que la IA transforma en indicaciones claras.

**8. Registro determinístico antes de la IA**
- *Problema:* dejar el registro en manos del modelo genera datos inconsistentes y gasta tokens.
- *Solución:* una máquina de estados recoge nombre y correo, los valida y crea el cliente en la API. El registro local solo se guarda después de que la API confirma, así que una llamada fallida no genera un registro duplicado. La IA entra solo después del registro.

**9. Configuración validada al iniciar**
- *Problema:* una variable de entorno ausente solo aparecería como error en tiempo de ejecución, en medio de una atención.
- *Solución:* el entorno se valida con Zod al iniciar, y el proceso no arranca con una configuración incompleta.

**10. Conversación humanizada**
- *Problema:* las respuestas instantáneas y largas suenan artificiales, y el comportamiento automatizado aumenta el riesgo de bloqueo del número.
- *Solución:* la asistente marca los mensajes como leídos, muestra "escribiendo" (o "grabando" mientras procesa un audio) y espera un tiempo proporcional al largo de la respuesta, con un tope.

**11. Agrupación y cola por teléfono**
- *Problema:* los clientes suelen dividir un pedido en varios mensajes, y el procesamiento en paralelo podría responder fuera de orden.
- *Solución:* los mensajes del mismo teléfono esperan una ventana de silencio de 12 segundos (extendida mientras el cliente escribe, con un tope de 60 segundos) y se convierten en una única entrada. Una cola por teléfono garantiza el orden sin bloquear a los demás clientes.

**12. Historial siempre en JSON válido**
- *Problema:* cortar a la mitad un resultado largo de herramienta generaba JSON inválido, y los errores antiguos hacían que la IA repitiera "el sistema está caído" en los turnos siguientes.
- *Solución:* los resultados de herramientas se reducen quitando elementos enteros de la lista, nunca a la mitad del texto. Los errores antiguos se reemplazan por un marcador neutro de "reintentar" antes de guardarse.

**13. Filtro de eventos antiguos**
- *Problema:* después de una reconexión, WhatsApp puede entregar una acumulación de mensajes antiguos.
- *Solución:* los mensajes con más de 10 minutos se ignoran, para que la asistente no responda conversaciones que ya siguieron su curso.

## Confiabilidad de la IA: el modelo propone, el servidor valida

- **IDs verificados:** los ids de servicio y de profesional enviados por el modelo se validan contra la caché antes de cualquier escritura.
- **El horario debe estar libre:** el horario pedido debe estar entre los horarios libres del profesional; la duración viene del catálogo, no del modelo.
- **Cancelación segura:** solo se pueden cancelar citas del propio teléfono. Cuando una cancelación elimina más de un servicio, el cliente debe confirmar antes.
- **Bucle de herramientas limitado:** como máximo 5 llamadas al modelo por mensaje; la última se hace sin herramientas y obliga una respuesta en texto.
- **Guardrail:** si una respuesta afirma una cita que ninguna llamada de agendamiento exitosa respalda en ese turno, se registra una alerta para revisión.
- **Resultados estructurados:** toda herramienta devuelve `{ ok, data, error }` (éxito, vacío o error); una herramienta desconocida o con falla también devuelve error, así que una falla nunca rompe la conversación.

## Seguridad y privacidad

- **Panel administrativo:** perfiles admin y cliente, invitaciones de un solo uso, hash de contraseña con scrypt, límite de intentos de inicio de sesión por IP y por usuario, cookies de sesión `Secure`/`HttpOnly` y acciones destructivas solo por POST (con pantalla de confirmación para desconectar WhatsApp). Las páginas se renderizan en el servidor, sin JavaScript en el cliente, y todo contenido externo pasa por escape de HTML.
- **Logs:** sin contenido de mensajes ni transcripciones, teléfono enmascarado y un filtro que bloquea material de claves de sesión impreso por dependencias. Una prueba automatizada recorre el código fuente y falla si se registra un dato personal.
- **Sesión de WhatsApp:** persistida en la base de datos, no en archivos sueltos.
- **Transporte y backups:** HTTPS en producción y backups externos cifrados.

## Pruebas y CI

- **Más de 890 pruebas automatizadas en 70 suites** (unitarias y de integración), con Jest.
- **Mocks realistas:** los fixtures de la API se armaron a partir de respuestas reales, con los datos personales enmascarados. Las conversaciones de varios turnos corren contra un mock guionado de OpenAI, y las pruebas sensibles a fechas usan un reloj falso.
- **Áreas cubiertas:**
  - reglas de negocio: normalización de teléfono, zona horaria de São Paulo, agendamiento y cancelación, registro;
  - IA: ventana de historial, validación de ids, contrato de las herramientas, guardrail;
  - seguridad: autorización del panel, escape de HTML, límite de intentos, cookies, privacidad de logs;
  - infraestructura: reconexión con backoff, cola y agrupación, backups, migraciones idempotentes, fronteras entre módulos.
- **Pruebas de mutación manuales** en los puntos críticos.
- **CI con GitHub Actions:** typecheck y pruebas en cada push y pull request, más una ejecución diaria programada que detecta pruebas que se rompen con el paso de las fechas.

## Operación en producción

- **Ejecución:** PM2 con límite de memoria y rotación de logs, en un VPS Linux, detrás de Nginx con HTTPS (Let's Encrypt).
- **Protección del servidor:** firewall y prevención de intrusiones.
- **Deploy:** por tag, con backup de la base antes, build atómico (la versión en ejecución nunca queda vacía), smoke test real contra la API de agendamiento después y rollback documentado.
- **Backups:** copia diaria de la base con verificación de integridad, más una copia externa cifrada. Una verificación semanal descarga la copia y compara el hash, y el procedimiento de restauración está documentado.

## Stack

| Categoría | Tecnologías |
|---|---|
| Lenguaje y runtime | TypeScript, Node.js |
| IA | OpenAI (modelo GPT con function calling, transcripción de audio) |
| Mensajería | Baileys (biblioteca no oficial de WhatsApp) |
| Web | Express, express-session |
| Datos | SQLite (modo WAL) |
| Integración | Axios, p-queue (rate limit) |
| Validación | Zod |
| Pruebas | Jest |
| Operación | PM2, Nginx, Let's Encrypt, GitHub Actions |

## Números del piloto

Valores mensuales aproximados del piloto:

- alrededor de 800 respuestas;
- alrededor de 4 millones de tokens;
- costo de IA de entre US$ 2 y 3.

Un historial corto y la ausencia de base de datos vectorial mantienen el costo bajo.

## Roadmap

Planificado, aún no entregado:

- **Multicliente:** una base de datos por barbería, contexto de tenant explícito, panel super-admin y métricas de uso para facturación.
- **Transporte intercambiable:** Baileys es una biblioteca no oficial. El plan aísla el transporte de WhatsApp detrás de una interfaz de adapter justamente para permitir el cambio a la API oficial de WhatsApp.

## Autor y contacto

**Matheus Brito Sampaio**

- LinkedIn: [linkedin.com/in/matheus-b-sampaio](https://www.linkedin.com/in/matheus-b-sampaio/)
- GitHub: [github.com/MBritoS19](https://github.com/MBritoS19)
- E-mail: [britosampaio6@gmail.com](mailto:britosampaio6@gmail.com)
