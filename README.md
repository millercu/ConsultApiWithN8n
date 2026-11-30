# FlujoN8N
Flujo de automatización desarrollado en **n8n** que lee identificadores clave desde Google Sheets, consulta dinámicamente una API externa, 
filtra los datos relevantes de la respuesta y envía un reporte resumido por correo electrónico.

![Diagrama del Workflow](assets/diagrama.png)

## Arquitectura y Nodos Utilizados
* **Trigger:** Webhook, Gmail Trigger
* **Procesamiento:** Code Node en JavaScript, Edit Fields
* **Integraciones:**  Google Sheet,  Gmail, HTTP request, Aggregate, Filter

## Cómo importar y probar este flujo
1. Descarga el archivo `problem.json` de este repositorio.
2. En tu instancia de n8n, crea un nuevo workflow.
3. Ve al menú superior derecho (`...`) > **Import from File** y selecciona `problem.json`.
4. Configura tus propias credenciales en los nodos correspondientes y activa el flujo.
