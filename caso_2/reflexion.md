# Reflexión personal · U4 - Asistente Email Inteligente

## Caso elegido y motivación

El Caso 2 implementa un agente conversacional para redactar y enviar emails con
confirmación humana obligatoria antes del envío. Lo he elegido como segundo caso
porque añade una capa de complejidad que el Caso 1 no tiene: la necesidad de
controlar explícitamente cuándo el agente puede ejecutar una acción con efecto
real en el mundo exterior (enviar un email). Un agente de consulta de inventario
que se equivoca es molesto; un agente que envía emails sin permiso puede ser un
problema serio.

## Dificultades encontradas

La principal dificultad fue configurar correctamente el nodo **Gmail Send and wait**
como tool del AI Agent. El nodo requiere que haya al menos otra tool conectada al
agente además de él — sin eso n8n devuelve el error "A Tool sub-node must be
connected and enabled". La solución fue añadir Calculator como segunda tool, aunque
el agente no la use nunca en este caso.

Otro punto a destacar es el diseño del system prompt para el control de confirmación.
La restricción "PROHIBIDO enviar sin confirmación explícita" funcionó bien con
gpt-oss-120b, que respetó el flujo en todos los casos de prueba, incluyendo la
conversación 5 donde el usuario usa lenguaje imperativo directo ("manda un email").

## Qué mejoraría con más tiempo

El borrador generado incluye placeholders como "[Tu Nombre]" y "[Tu Cargo]" que el
usuario tiene que rellenar manualmente. Con más tiempo añadiría un paso inicial donde
el agente preguntara los datos del remitente una sola vez y los almacenara en memoria
para usarlos en todos los borradores de la sesión. También exploraría añadir una
opción de rechazo en el email de aprobación HITL, no solo Approve, para que el
destinatario de la aprobación pueda bloquear el envío desde el propio email.

## Aplicación en un contexto profesional real

Este patrón (borrador → revisión → confirmación → acción) es aplicable a cualquier
workflow donde un agente de IA va a ejecutar acciones con consecuencias externas:
publicar en redes sociales, crear tickets en un sistema, modificar registros en una
base de datos. El Human-in-the-Loop no es solo una feature de seguridad — es un
mecanismo de confianza que permite desplegar agentes en entornos de producción sin
asumir que el modelo nunca se equivoca.
