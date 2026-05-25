# Reflexión personal · U4 - Asistente Personal

## Caso elegido y motivación

El Caso 3 implementa un asistente de investigación y cálculo que combina Wikipedia
y Calculator como herramientas nativas de n8n. Lo he realizado como tercer caso
para completar el conjunto de la práctica, y porque permite comparar directamente
el comportamiento de distintos modelos ante las mismas tools: el mismo workflow con
gemini-2.5-flash-lite fallaba al encadenar Wikipedia y Calculator, mientras que con
gpt-oss-120b funcionó correctamente desde el primer intento.

## Dificultades encontradas

La dificultad principal no estuvo en la configuración del workflow — es el más
sencillo de los tres casos, sin credenciales externas ni nodos complejos — sino en
conseguir que el modelo respetara las restricciones del system prompt respecto al
uso obligatorio de las tools. Con modelos menos capaces el agente calculaba
mentalmente y respondía sin llamar a Calculator, o respondía sobre personas sin
consultar Wikipedia. La solución fue usar lenguaje imperativo negativo en el prompt
("PROHIBIDO") y cambiar a un modelo con mejor soporte de function calling.

## Qué mejoraría con más tiempo

Añadiría más fuentes de información además de Wikipedia: una tool de búsqueda web
general para preguntas sobre eventos recientes que no están en Wikipedia, y una tool
de conversión de unidades o divisas para complementar la calculadora. También
mejoraría el manejo de preguntas compuestas más complejas, como preguntas que
requieren combinar datos de varias búsquedas de Wikipedia antes de calcular.

## Aplicación en un contexto profesional real

Este patrón de agente (herramientas de consulta + herramienta de cálculo + memoria
de sesión) es la base de cualquier asistente de soporte técnico o atención al cliente
que necesite consultar documentación interna y hacer estimaciones. Sustituyendo
Wikipedia por una base de conocimiento corporativa y Calculator por una herramienta
de cálculo de precios o presupuestos, el resultado es un agente deployable en un
entorno real sin grandes cambios estructurales.
