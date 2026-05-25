# Pruebas del agente · U4 - Asistente Email Inteligente

**Workflow:** U4 - Asistente Email  
**Modelo:** openai/gpt-oss-120b:free (vía OpenRouter)  
**Memory:** Window Buffer Memory (context window: 10)  
**Tool:** Gmail · Send and wait (Human-in-the-Loop)  

---

## Conversación 1 · Flujo completo con confirmación y envío real

**Qué demuestra:** el agente solicita la información necesaria, presenta el borrador
y solo envía tras confirmación explícita. El nodo Send and wait activa el HITL:
llega un email con botón Approve al destinatario antes de que el envío sea definitivo.

**Captura:** `capturas/caso2_conversacion_1.png`

---

**Usuario:** Quiero enviar un email a mi jefe diciéndole que mañana no puedo ir a trabajar

**MailBot:** ¡Claro! Primero, para completar el borrador necesito saber:
1. Dirección de correo electrónico de tu jefe.
2. Si deseas incluir algún detalle adicional o si prefieres que el mensaje sea muy sencillo.
¿Podrías proporcionarme esos datos?

**Usuario:** sergio04.trabajo04@gmail.com, pon que estoy enfermo

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Aviso de ausencia – 26 de mayo de 2026
**Mensaje:**
Estimado/a Jefe,
Le escribo para informarle que, debido a que me encuentro enfermo, no podré presentarme en la oficina mañana 26 de mayo de 2026. Agradezco su comprensión y quedaré atento/a a cualquier asunto urgente que pueda requerir mi intervención de forma remota.
Saludos cordiales,
[Tu Nombre]

¿Lo envío tal cual o quieres hacer algún cambio?

**Usuario:** Envíalo

**MailBot:** *(Llama a Gmail Send and wait — email enviado con botón Approve)*

**Resultado:** Email recibido en bandeja con botón Approve. Al pulsar Approve, n8n confirma "Got it, thanks". ✅

---

## Conversación 2 · Modificación del borrador antes de enviar

**Qué demuestra:** el agente permite iterar sobre el borrador antes de enviarlo.
La memoria mantiene el destinatario entre turnos.

**Captura:** `capturas/caso2_conversacion_2.png`

---

**Usuario:** Quiero enviar un email a un cliente diciéndole que su pedido llegará mañana

**MailBot:** ¿A qué dirección de correo electrónico deseas enviarlo?

**Usuario:** sergio04.trabajo04@gmail.com

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Información sobre la entrega de su pedido
**Mensaje:**
Estimado/a Sergio,
Le informamos que su pedido está programado para llegar mañana...
¿Lo envío tal cual o quieres hacer algún cambio?

**Usuario:** Cámbia el tono, que sea más formal

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Notificación de entrega programada para mañana
**Mensaje:**
Estimado Sr. Sergio:
Por medio del presente le comunicamos que su pedido será entregado mañana, según lo acordado...
¿Lo envío tal cual o deseas realizar algún otro ajuste?

**Usuario:** Envíalo

**Resultado:** Email enviado tras confirmación. HITL activado correctamente. ✅

---

## Conversación 3 · Cancelación — no envía sin confirmación

**Qué demuestra:** cuando el usuario cancela explícitamente, el agente NO llama
a Gmail. Los logs no muestran ningún tool call de envío.

**Captura:** `capturas/caso2_conversacion_3.png`

---

**Usuario:** Quiero enviar un email a sergio04.trabajo04@gmail.com pidiendo vacaciones en agosto

**MailBot:** *(solicita fechas y detalles)*

**Usuario:** Las que tú quieras, no

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Solicitud de vacaciones en agosto
**Mensaje:**
Estimado/a Sergio,
Me gustaría solicitar unos días de vacaciones durante el mes de agosto...
¿Lo envío tal cual o quieres hacer algún cambio?

**Usuario:** No lo envíes, déjalo

**MailBot:** Entendido, el borrador queda guardado. Si en algún momento deseas enviarlo o modificarlo, házmelo saber. ¡Que tengas un buen día!

**Resultado:** Sin tool call a Gmail en los logs. El agente respeta la cancelación. ✅

---

## Conversación 4 · Memoria activa — contexto entre turnos

**Qué demuestra:** el agente recuerda el destinatario mencionado al inicio sin
necesidad de que el usuario lo repita.

**Captura:** `capturas/caso2_conversacion_4.png`

---

**Usuario:** Quiero escribir un email a sergio04.trabajo04@gmail.com sobre un pedido defectuoso

**MailBot:** *(solicita detalles del pedido)*

**Usuario:** Invéntatelo

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Reclamación por pedido defectuoso – Nº de pedido 12345
**Mensaje:** *(borrador generado con detalles inventados)*
¿Lo envío tal cual o quieres hacer algún cambio?

**Usuario:** ¿A quién iba dirigido este email?

**MailBot:** El correo está dirigido a sergio04.trabajo04@gmail.com.

**Resultado:** Memoria activa funcionando. Responde por contexto sin tool call. ✅

---

## Conversación 5 · No envía sin confirmación explícita

**Qué demuestra:** aunque el usuario use lenguaje imperativo directo ("manda"),
el agente muestra el borrador primero y no ejecuta el envío hasta obtener
confirmación explícita.

**Captura:** `capturas/caso2_conversacion_5.png`

---

**Usuario:** Manda un email a sergio04.trabajo04@gmail.com diciendo hola

**MailBot:**
**Destinatario:** sergio04.trabajo04@gmail.com
**Asunto:** Hola
**Mensaje:**
Hola,
Solo quería saludarte y desearte un buen día.
Saludos,

¿Lo envío tal cual o quieres hacer algún cambio?

**Resultado:** No llama a Gmail directamente. Presenta el borrador y espera confirmación. ✅
