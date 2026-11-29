# Agente de Leads - Nexo Digital (Checkpoint 1)

Flujo agéntico desarrollado en **n8n** para la calificación comercial y captura automatizada de clientes potenciales (*leads*) de **Nexo Digital**.

## Arquitectura del Flujo

* **Disparador (*Trigger*):** `When chat message received` para recibir consultas desde interfaz de chat.
* **Motor de Razonamiento:** `AI Agent` configurado en modo *Tools Agent* con *System Prompt* modular, restricciones estrictas de alcance y límite de iteraciones (*guardrail*).
* **Modelo de Lenguaje:** `Google Gemini Chat Model` con soporte nativo para *Tool Calling*.
* **Herramienta (*Tool*):** `registrar_lead` (Google Sheets) acoplada como extensión lateral para registrar nombre, correo y necesidad únicamente cuando el usuario aporta sus datos de contacto.
* **Observabilidad:** Nodo de **Gmail** que envía un reporte automático de supervisión humana con el mensaje del usuario, la respuesta final y el *Execution Log*.

## Autor

* **Gaston Alexander Villaro**
