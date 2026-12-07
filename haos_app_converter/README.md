# HAOS App Converter

Web converter for converting Docker images into Home Assistant apps.

## MCP server

The converter offers its functions (list, inspect, create, update and delete apps) as an MCP server.

1. Start the app. Home Assistant then shows **HAOS App Converter** under
   **Settings → Devices & services → Discovered**. Select **Add** and confirm.
2. **Assist:** in **Settings → Voice assistants**, open the conversation agent's options and tick
   **HAOS App Converter** under **Control Home Assistant**.
3. **AI apps (e.g. Claude):** copy the URL from **Settings → System → AI → Model Context Protocol** and add it
   to the app.

To turn it off, disable the entry **HAOS App Converter** of the integration **Model Context Protocol Client**.

Details: [docs/McpServer.md](https://github.com/axute/haos-app-converter/blob/main/docs/McpServer.md)