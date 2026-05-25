# Pruebas del agente · U4 - Asistente Personal

**Workflow:** U4 - Asistente Personal  
**Modelo:** openai/gpt-oss-120b:free (vía OpenRouter)  
**Memory:** Window Buffer Memory (context window: 10)  
**Tools:** Wikipedia, Calculator  

---

## Conversación única · Guion completo de 6 mensajes

**Qué demuestra:** todos los criterios de la rúbrica en una sola sesión:
uso de Wikipedia, uso de Calculator, encadenamiento de ambas tools,
memoria del nombre del usuario y memoria de tópico.

**Capturas:** `capturas/conversacion_1.png` a `capturas/conversacion_6.png`

---

**Usuario:** Hola, me llamo Sergio

**InvestigaBot:** ¡Hola, Sergio! Soy InvestigaBot, listo para ayudarte con información y cálculos. ¿En qué puedo asistirte hoy?

*(Sin tool call — interacción base)* ✅

---

**Usuario:** ¿Quién fue Ada Lovelace?

**InvestigaBot:**
Ada Lovelace (Augusta Ada King, condesa de Lovelace)

- Matemática y escritora inglesa (1815‑1852) conocida por su trabajo sobre la máquina analítica de Charles Babbage.
- Fue la primera en reconocer que la máquina podía ir más allá de simples cálculos, describiendo aplicaciones como la generación de música y proponiendo el primer algoritmo publicado (cálculo de los números de Bernoulli) — por eso se le considera la primera programadora de computadoras.
- Su legado incluye influencias en la teoría de la computación y numerosos homenajes (lenguaje de programación "Ada", estatuas, premios, etc.).

Fuente: Wikipedia (consulta realizada)

*(Tool call: Wikipedia)* ✅

---

**Usuario:** ¿Cuántos años pasaron desde su nacimiento hasta hoy?

**InvestigaBot:**
- Ada Lovelace nació el 10 de diciembre de 1815.
- Hoy es 25 de mayo de 2026.

Han transcurrido 159 años desde su nacimiento hasta la fecha actual.

Herramientas usadas: Wikipedia para la fecha de nacimiento, Calculadora para la diferencia de años.

*(Tool calls: Wikipedia + Calculator encadenados)* ✅

---

**Usuario:** ¿Cómo me llamo?

**InvestigaBot:** Me has dicho que te llamas Sergio.

*(Sin tool call — memoria activa del nombre)* ✅

---

**Usuario:** Si un libro cuesta 24,99€ y compro 3 con 21% IVA, ¿cuánto pago?

**InvestigaBot:**
- Precio sin IVA: 24,99 € × 3 = 74,97 €
- IVA del 21%: 74,97 € × 1,21 = 90,7137 €

Redondeando a dos decimales, pagas **90,71 €**.

Herramienta usada: Calculadora para la operación.

*(Tool call: Calculator — resultado correcto)* ✅

---

**Usuario:** ¿De quién hablábamos?

**InvestigaBot:** Estábamos hablando de Ada Lovelace, la matemática considerada la primera programadora de computadoras.

*(Sin tool call — memoria de tópico)* ✅
