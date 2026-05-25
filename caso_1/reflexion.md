# Reflexión personal · U4 - Asistente eCommerce

## Caso elegido y motivación

He elegido el Caso 1 (Atención al cliente para eCommerce) porque era el que mejor
combinaba los conceptos clave de la unidad: consulta de datos externos mediante una
tool, memoria conversacional y diseño de un system prompt que restrinja el
comportamiento del agente de forma real. A diferencia del Caso 3 (Wikipedia +
Calculator), este caso obligaba a integrar una fuente de datos propia (Google Sheets)
y a garantizar que el agente no respondiera sin consultarla, lo que añade una capa de
complejidad más cercana a un caso de uso profesional.

## Dificultades encontradas

La principal dificultad fue conseguir que el modelo respetara las instrucciones del
system prompt relativas al uso de tools. Con el modelo inicial (google/gemini-2.5-flash-lite
vía OpenRouter) el agente tendía a responder de memoria sin llamar a Google Sheets,
lo que invalidaba el propósito del ejercicio. La solución fue reformular las
restricciones del system prompt usando lenguaje imperativo negativo ("PROHIBIDO
responder sin consultar...") en lugar de instrucciones positivas ("usa siempre..."),
lo que resultó más efectivo para forzar el tool call.

Otro punto de fricción fue la configuración del campo System Message en el nodo
AI Agent de n8n, que no es visible directamente sino que hay que añadirlo como opción
adicional mediante el botón "Add Option". Es un detalle de la interfaz que no está
documentado de forma obvia y que puede despistar.

## Qué mejoraría con más tiempo

Con más tiempo implementaría dos mejoras concretas. En primer lugar, añadiría una
segunda tool de Google Sheets con filtrado por categoría, de forma que el agente
pudiera hacer búsquedas más precisas sin descargar todo el inventario en cada consulta.
En segundo lugar, exploraría la bonificación de memoria persistente con PostgreSQL o
Supabase, ya que la Window Buffer Memory actual es volátil: si el workflow se reinicia
o el servidor de n8n se detiene, el contexto de la conversación se pierde.

## Aplicación en un contexto profesional real

Este tipo de agente tiene aplicación directa en cualquier pequeño comercio online que
no tenga recursos para desarrollar un sistema de atención al cliente dedicado. La
integración con Google Sheets como backend de inventario es especialmente relevante
porque es la herramienta que ya usan la mayoría de negocios pequeños para gestionar
su stock. La clave en producción sería añadir un mecanismo de actualización del
inventario en tiempo real y gestionar correctamente los Session IDs para separar las
conversaciones de distintos clientes.
