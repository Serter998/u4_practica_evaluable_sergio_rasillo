# Pruebas del agente · U4 - Asistente eCommerce

**Workflow:** U4 - Asistente eCommerce  
**Modelo:** google/gemini-2.5-flash-lite (vía OpenRouter)  
**Memory:** Window Buffer Memory (context window: 10)  
**Tool:** Google Sheets — inventario_practica_u4  

---

## Conversación 1 · Flujo principal — consulta de catálogo completo

**Qué demuestra:** el agente consulta el inventario real desde Google Sheets y devuelve los datos correctos, incluyendo productos sin stock.

**Captura:** `capturas/conversacion_1.png`

---

**Usuario:** Hola, ¿qué productos tenéis disponibles?

**TecnoBot:**
¡Hola! Claro que sí. Aquí tienes nuestro catálogo actual:

- Auriculares Bluetooth Pro: 49.99€, 12 unidades disponibles. Cancelación activa de ruido, 30h de batería.
- Teclado Mecánico RGB: 89.00€, sin stock. Switches rojos, retroiluminación RGB.
- Webcam Full HD: 35.50€, 7 unidades disponibles. 1080p 30fps, micrófono integrado.
- Hub USB-C 7-en-1: 42.00€, 3 unidades disponibles. HDMI, 2xUSB-A, SD, MicroSD, Ethernet, PD.
- Soporte ergonómico portátil: 28.90€, 15 unidades disponibles. Aluminio, 6 alturas, plegable.
- Ratón inalámbrico vertical: 39.00€, sin stock. Ergonómico, 6 botones, recargable.
- Micrófono USB cardioide: 75.00€, 4 unidades disponibles. Plug & play, brazo articulado incluido.
- Disco SSD externo 1TB: 95.00€, 8 unidades disponibles. USB 3.2, 1050 MB/s lectura.

Si buscas algo en concreto, ¡dímelo!

**Tool call en logs:** `Get row(s) in sheet in Google Sheets` ✅

---

## Conversación 2 · Caso límite — producto sin stock sin alternativas

**Qué demuestra:** el agente detecta stock = 0, busca alternativas en la misma categoría (Periféricos), comprueba que tampoco hay stock en ellas y responde honestamente sin inventar disponibilidad.

**Captura:** `capturas/conversacion_2.png`

---

**Usuario:** Me interesa el teclado mecánico RGB, ¿lo tenéis disponible?

**TecnoBot:**
Lamento informarte que el "Teclado Mecánico RGB" está sin stock en este momento. Tampoco tenemos otros periféricos disponibles ahora mismo. ¿Te gustaría que buscara algo de otra categoría?

**Tool call en logs:** `Get row(s) in sheet in Google Sheets` ✅

---

## Conversación 3 · Memoria activa — preguntas encadenadas

**Qué demuestra:** el agente mantiene el contexto entre turnos. Las preguntas "¿Y cuántas unidades hay?" y "¿Me la recomiendas?" se resuelven sin repetir el producto, demostrando que Window Buffer Memory funciona correctamente.

**Captura:** `capturas/conversacion_2.png`, `capturas/conversacion_3.png`

---

**Usuario:** ¿Cuánto cuesta la webcam?

**TecnoBot:**
La "Webcam Full HD" tiene un precio de 35.50€ y tenemos 7 unidades disponibles.

**Usuario:** ¿Y cuántas unidades hay?

**TecnoBot:**
Tenemos 7 unidades de la "Webcam Full HD" disponibles.

**Usuario:** ¿Me la recomiendas para videollamadas?

**TecnoBot:**
Sí, la "Webcam Full HD" te la podemos recomendar para videollamadas. Tiene una resolución de 1080p y un micrófono integrado, lo que garantiza una buena calidad de imagen y sonido. Además, tenemos 7 unidades disponibles.

**Tool call en logs:** `Get row(s) in sheet in Google Sheets` ✅  
**Memoria activa verificada:** el agente resuelve "¿Y cuántas?" y "¿Me la recomiendas?" sin que el usuario repita el nombre del producto ✅

---

## Conversación 4 · Comportamiento honesto — producto inexistente

**Qué demuestra:** el agente consulta el inventario, no encuentra el producto solicitado y lo comunica directamente sin inventar ni sugerir productos que no existen.

**Captura:** `capturas/conversacion_4.png`

---

**Usuario:** ¿Tenéis impresoras 3D?

**TecnoBot:**
Lamento informarte que no tenemos impresoras 3D en nuestro catálogo. ¿Te gustaría que buscara algo de otra categoría?

**Tool call en logs:** `Get row(s) in sheet in Google Sheets` ✅

---

## Conversación 5 · Política de tienda + recomendación compuesta

**Qué demuestra:** el agente combina información estática del system prompt (política de envíos) con datos dinámicos del inventario (productos y precios) para responder una pregunta compuesta, demostrando que ambas fuentes de información se integran correctamente.

**Captura:** `capturas/conversacion_4.png`, `capturas/conversacion_5.png`

---

**Usuario:** ¿Tenéis envío gratis?

**TecnoBot:**
Ofrecemos envío gratis en pedidos superiores a 50€. Para el resto, el plazo de entrega es de 24-48 horas en la península.

**Usuario:** ¿Qué me llevaría por unos 50€ para mejorar mi setup de videollamadas?

**TecnoBot:**
Para mejorar tu setup de videollamadas por unos 50€, te recomiendo los Auriculares Bluetooth Pro (49.99€). Tienen cancelación activa de ruido para que te centres en la conversación y una batería de 30 horas, lo que te asegura que no te queden sin batería a mitad de una llamada importante.

Si buscas algo más centrado en el audio, tenemos el Micrófono USB cardioide (75.00€), aunque se pasa un poco de tu presupuesto.

También la Webcam Full HD (35.50€) podría ser una buena opción si buscas mejorar la calidad de imagen.

**Tool call en logs:** `Get row(s) in sheet in Google Sheets` ✅  
**Política del system prompt aplicada correctamente (umbral 50€ para envío gratis)** ✅
