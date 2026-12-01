# Agente de Leads - Nexo Digital (Checkpoint 1)

Flujo agéntico desarrollado en **n8n** para la calificación comercial y captura automatizada de clientes potenciales (*leads*) de **Nexo Digital**.

## Arquitectura del Flujo

* **Disparador (*Trigger*):** `When chat message received` para recibir consultas desde interfaz de chat.
* **Motor de Razonamiento:** `AI Agent` configurado en modo *Tools Agent* con *System Prompt* modular (`ROL -> ÁMBITO -> OBJETIVO -> REGLAS Y ESCALAMIENTO`), límites explícitos de alcance y *guardrail* de iteraciones máximas (`maxIterations: 6`).
* **Modelo de Lenguaje:** `Google Gemini Chat Model` con soporte nativo para *Tool Calling*.
* **Herramienta (*Tool*):** `registrar_lead` (Google Sheets) acoplada como extensión lateral (`ai_tool`) para registrar nombre, correo y necesidad únicamente cuando el usuario aporta sus datos de contacto.
* **Observabilidad:** Nodo de **Gmail** configurado con registro de pasos intermedios (`returnIntermediateSteps: true`) que envía un reporte automático de supervisión humana con el mensaje del usuario, la respuesta final y el *Execution Log*.

## Validación y Auditoría en Verde

Se ejecutó la prueba manual en n8n auditando el recorrido completo en verde sin errores de sintaxis en las expresiones:

* **Consulta general sin datos de contacto:** El agente respondió la consulta comercial sin activar herramientas externas (`Execution Log` vacío).
* **Captura de lead con datos completos:** Ante una solicitud de cotización con nombre, correo y necesidad, el agente abrió de forma autónoma la herramienta `registrar_lead`, registró el contacto en la planilla de Google Sheets y disparó el nodo final de Gmail enviando el reporte de observabilidad con el *Execution Log* completo.

## Autor

* **Gaston Alexander Villaro**
