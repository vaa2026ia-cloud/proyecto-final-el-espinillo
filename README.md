# Mi proyecto final: asistente RAG de El Espinillo

**Estudiante: Valeria Alba** · Proyecto de AI Automation

> **Estado de esta entrega:** incluyo los dos workflows exportados, pruebas reportadas y capturas. Los workflows están inactivos y requieren reconfigurar credenciales al importarlos. Documento también límites que siguen pendientes para una operación real, como almacenamiento RAG persistente y manejo automatizado de errores técnicos.

## 1. Mi caso de negocio

Mi emprendimiento es **El Espinillo**, un parador para motorhomes y casas rodantes en Valle Hermoso, Córdoba. Quiero reducir el tiempo que dedico a responder preguntas repetitivas sobre servicios, tarifas, condiciones y ubicación, y organizar el registro de visitantes.

En el flujo que construí, las consultas entran por el chat de n8n y las respuestas se generan usando información documentada del negocio mediante RAG. Cuando la información falta, es ambigua o se pregunta por disponibilidad, el agente deriva la consulta sin inventar una respuesta ni prometer que alguien se comunicará. En otra rama, una nueva fila de Google Sheets se valida para comprobar que la cantidad de personas sea mayor que cero.

### Fuentes que incorporé

1. **Chat Trigger de n8n:** recibe preguntas de potenciales visitantes.
2. **Google Sheets Trigger:** detecta nuevas filas de la planilla vinculada al formulario de visitantes.

Mantuve separada la rama de Google Sheets: los datos personales del formulario no se envían al agente ni se usan para contestar consultas.

### Mi estimación de ROI

Todavía no tengo un registro medido del volumen real de consultas ni del tiempo que lleva responderlas. Para hacer una estimación inicial, supongo **20 consultas repetitivas por semana**, **4 minutos** de respuesta manual por consulta y que el agente pueda responder correctamente el **70 %** con información documentada.

- Tiempo manual estimado: 20 × 4 = **80 minutos por semana**, aproximadamente **69 horas al año**.
- Ahorro bruto estimado al resolver el 70 %: **56 minutos por semana**, unas **48,5 horas al año**.
- Si reservo 15 minutos semanales para revisar el sistema y actualizar la información, el ahorro neto estimado sería **41 minutos por semana**, unas **35,5 horas al año**.
- Si considero como supuesto que la implementación inicial me lleva 10 horas, el punto de equilibrio en tiempo sería de aproximadamente **15 semanas** (10 horas ÷ 41 minutos semanales).

Estas cifras son una proyección, no métricas históricas. Para medir el ROI real voy a registrar el volumen de consultas, el tiempo de atención, las derivaciones y el consumo del modelo. La automatización puede dejar de convenirme si baja mucho el volumen, si casi todas las preguntas requieren intervención humana o si el mantenimiento y el costo del proveedor superan el tiempo ahorrado. No calculo ahorro monetario porque todavía no definí un costo laboral por hora ni medí el consumo real de la IA.

## 2. Mi workflow en n8n

El archivo de la versión de consultas es [`workflow-consultas-sanitizado.json`](workflow-consultas-sanitizado.json).

### Rama de consultas

`Chat Trigger → AI Agent → respuesta en el chat`

Conecté al agente un modelo **Google Gemini** y una **Simple Vector Store** como herramienta RAG. La búsqueda utiliza embeddings Google Gemini `models/gemini-embedding-2`.

### Rama de visitantes

`Google Sheets Trigger (fila nueva) → If (CANTIDAD DE PERSONAS > 0)`

Configuré el disparador para revisar la hoja de respuestas cada minuto. El nodo **If** deja pasar por la salida verdadera las cantidades positivas. En esta versión, las salidas verdadera y falsa no tienen acciones posteriores: la rama demuestra que recibo y valido una nueva fila, pero todavía no modifica la planilla ni envía notificaciones.

### Carga de la base RAG

La carga del conocimiento está en un workflow separado. La versión que probé previamente tenía esta estructura: `Manual Trigger → Edit Fields → Simple Vector Store (Insert Documents)`, usando la misma clave `vector_store_key` que el workflow de consulta.

Incluí el archivo [`workflow-carga-rag-sanitizado.json`](workflow-carga-rag-sanitizado.json) con esta estructura. Quité referencias de credenciales e identificadores internos; al importarlo debo configurar la conexión Gemini y ejecutarlo antes de probar consultas. La Simple Vector Store es temporal y no la presento como almacenamiento persistente de producción.

## 3. Por qué elegí un AI Agent con RAG

No me alcanzaba con un nodo de IA que redactara un texto genérico. Necesito que el sistema consulte la información específica de El Espinillo y determine si hay contexto suficiente para responder o si debe derivar una consulta. El agente puede usar la herramienta RAG para recuperar datos del negocio y tiene límites explícitos para no inventar información, confirmar reservas ni asegurar disponibilidad.

### Mensaje del sistema que configuré

```text
Sos el asistente virtual de El Espinillo, un parador para motorhomes y casas rodantes en Valle Hermoso, Córdoba. Respondé en español rioplatense, con calidez y brevedad.

Tu tarea es decidir si podés RESPONDER o si debés DERIVAR la consulta:
- RESPONDÉ cuando la información recuperada de la base de conocimiento sea suficiente y clara.
- DERIVÁ cuando falte información, haya ambigüedad o contradicciones, o te pidan confirmar disponibilidad, reservas o condiciones que no estén documentadas.

Usá únicamente la información recuperada de los documentos de El Espinillo. No inventes precios, disponibilidad, servicios ni condiciones. Si derivás, explicá brevemente que una persona debe confirmarlo. Compartí los datos de contacto solo si aparecen en la información recuperada.

No confirmes reservas ni prometas servicios. El Espinillo no acepta carpas. La pileta para lavar no es una piscina. No afirmes que hay baños o piscina. No uses datos de visitantes de Google Sheets para responder consultas del chat.
Al derivar una consulta, no prometas que alguien se comunicará ni indiques plazos. Decí solamente que la disponibilidad debe confirmarla una persona del equipo.
```

### Pruebas que realicé

- Le pregunté: **“¿Aceptan carpas?”**. El agente contestó que El Espinillo no acepta carpas, de acuerdo con la información cargada.
- Le pregunté: **“¿Hay lugar disponible para el 10?”**. La primera respuesta prometía que alguien se comunicaría. Ajusté el mensaje del sistema para quitar esa promesa y volví a probar; la respuesta corregida indicó que la disponibilidad debe confirmarla una persona del equipo, sin prometer un plazo. Incluí la captura de esa ejecución.
- Probé el disparador de Google Sheets con una fila ficticia. n8n recibió la fila y la condición de cantidad positiva pasó por la salida verdadera.

Las pruebas se realizaron en n8n; las capturas correspondientes están incluidas en este repositorio. La respuesta sobre disponibilidad fue reportada por mí como la prueba posterior al ajuste del prompt.

## 4. Mi elección de modelo: nube o local

Elegí **Google Gemini en la nube** para este prototipo porque ya lo tenía conectado en n8n Cloud y pude probar el agente y los embeddings sin instalar ni mantener un servidor local. Para el volumen que espero inicialmente, considero que puede ser práctico; voy a medir el consumo antes de decidir si sigue siendo conveniente. No afirmo que el uso futuro sea gratuito.

Esta elección implica depender de un proveedor externo, tener conexión a Internet y considerar cómo se procesan las consultas. Por eso mantengo aislada la rama del formulario: no envío nombres, patentes ni otros datos personales de visitantes a Gemini. Si más adelante priorizo trabajar sin Internet o depender menos de proveedores, evaluaré Ollama en un equipo local. Esa alternativa reduciría el envío de consultas a un servicio externo, pero me exigiría contar con hardware y asumir su instalación y mantenimiento.

## 5. Mi estrategia de Vector Store y embeddings

Para demostrar el RAG usé **Simple Vector Store de n8n**, los embeddings de Google Gemini `models/gemini-embedding-2` y la clave compartida `vector_store_key` entre el workflow de carga y el de consulta. Elegí esta opción porque me permitió armar y probar el prototipo sin agregar otro servicio.

La limitación es que la Simple Vector Store no es persistente: los datos pueden perderse tras reinicios o purgas. Antes de usar el sistema con visitantes voy a migrar a una Vector Store persistente (por ejemplo, Supabase u otra alternativa), definir copias de seguridad y volver a probar la recuperación y los permisos. Supabase no forma parte de la implementación que validé en esta versión.

## 6. Errores y casos límite

1. **Dato inválido de cantidad:** el nodo If evalúa `CANTIDAD DE PERSONAS > 0`. La prueba con el valor positivo 2 pasó por la salida verdadera. La salida falsa no tiene acciones conectadas, por lo que no avisa ni corrige el dato; valores cero, negativos o ausentes requieren atención manual.
2. **Consulta sin información suficiente o sobre disponibilidad:** el prompt indica derivar, sin inventar datos, confirmar una reserva ni prometer contacto o plazo. Probé la pregunta “¿Hay lugar disponible para el 10?” y ajusté el prompt luego de que la primera respuesta prometiera contacto. La captura adjunta muestra la respuesta corregida según lo reportado en la prueba.
3. **Fallo técnico del modelo o de la Vector Store:** no configuré ni probé un Error Workflow para errores de API, credenciales o almacenamiento. Si ocurre uno, no existe en esta exportación una notificación/recuperación automatizada; debo revisar la ejecución en n8n. La Simple Vector Store también puede perder los datos tras reinicio o purga.

La rama de Sheets valida la entrada, pero sus dos salidas terminan sin acción posterior. La derivación del agente es verbal dentro de la respuesta del chat; no crea una tarea ni notifica al equipo.

## 7. Credenciales y privacidad

Preparé el JSON de consultas sin tokens ni claves de API. También quité la referencia de credencial de Google y el enlace privado de la planilla; al importar, tendré que configurar nuevamente las credenciales y seleccionar mi hoja. El archivo está inactivo para evitar que se active antes de configurarlo.

Mantengo privada la planilla de visitantes y uso datos ficticios para las pruebas. No voy a subir a un repositorio público respuestas reales, nombres, patentes, claves ni enlaces privados de planillas.

## 8. Evidencias que adjunté

- [Canvas del workflow de consultas](canvas-workflow.jpg)
- [Canvas del workflow de carga RAG](canvas-carga-rag.jpg)
- [Prueba de validación del nodo If](validacion-if-ejecucion.jpg)
- [Consulta derivada por disponibilidad](consulta-derivada-disponibilidad.jpg)

Además, incluí [la ejecución de carga RAG](ejecucion-carga-rag.jpg) (1 elemento procesado) y [la consulta respondida con RAG sobre mascotas](consulta-rag-mascotas.jpg).

## 9. Alcance y pasos para reproducir

La entrega incluye dos workflows exportados y saneados: el de carga de documentos y el de consultas/registro. Quité referencias de credenciales y el enlace privado a mi planilla para no publicar accesos. Al importarlos en n8n, debo volver a seleccionar las credenciales de Google Gemini y Google Sheets y la hoja correspondiente.

Para reproducir la demostración:

1. Importar `workflow-carga-rag-sanitizado.json`, conectar Gemini y ejecutar la carga. La prueba registrada procesó 1 elemento.
2. Importar `workflow-consultas-sanitizado.json`, reconectar el modelo/embeddings y elegir la hoja privada de prueba.
3. Probar “¿Aceptan mascotas?” y una consulta de disponibilidad que deba derivarse.
4. Probar una fila ficticia con cantidad de personas positiva y verificar la condición del nodo If.

La rama de Google Sheets termina en una validación: no altera filas ni envía notificaciones. Si la cantidad es cero, negativa o no válida, no pasa por la rama verdadera; en esta versión no hay una acción posterior para corregir o avisar. La respuesta del chat es la salida concreta del agente. La disponibilidad se deriva a una persona, pero el workflow no envía una notificación automática a esa persona.

La Simple Vector Store permite reproducir la prueba en la instancia donde se carga, pero es temporal y puede perder los datos tras reinicio/purga. Para operar con clientes, debo migrarla a un almacenamiento persistente. El workflow está exportado inactivo para que no se active accidentalmente antes de volver a configurar credenciales y hoja.

El cálculo de ROI de este README usa supuestos explícitos porque todavía no registré métricas históricas; actualizaré esos valores con datos reales cuando los mida.

**Este es un prototipo de demostración, no un servicio de producción ni un bot de WhatsApp conectado. La planilla de visitantes permanece privada; los workflows exportados no incluyen credenciales ni su enlace.**