# Práctica 1 — Conectar servidores MCP a un agente

## 1. Descripción

En esta práctica se configuraron y probaron servidores locales del **Model Context Protocol (MCP)** conectados a un agente de programación mediante el transporte `stdio` (JSON-RPC 2.0). Se resolvieron tareas de lectura/escritura de archivos, extracción de datos web combinando dos servidores MCP, comprobación de límites de acceso y creación de un grafo de conocimiento con un tercer servidor elegido libremente.

- **Agente (Host MCP) utilizado:** Google Antigravity IDE (Ruta B)
- **Sistema operativo:** Windows 11
- **Entorno de ejecución:** Node.js `v24.16.0`, npm/npx `11.13.0`, Git `2.49.0`

---

## 2. Requisitos y reproducción

### Requisitos previos
- **Node.js 18 o superior** (incluye `npx`): [https://nodejs.org](https://nodejs.org)
- **Google Chrome** (utilizado por el servidor `playwright`)
- **Google Antigravity IDE** (o Claude Code)
- **Git** y cuenta de GitHub

### Pasos para reproducir desde cero
1. Clonar este repositorio:
   ```bash
   git clone https://github.com/yuhWilmer/practica1-mcp.git
   cd practica1-mcp
   ```
2. Copiar la configuración de [.agents/mcp_config.json](.agents/mcp_config.json) al archivo global de Antigravity (`%USERPROFILE%\.gemini\config\mcp_config.json`) o abrir el proyecto en Antigravity.
3. **Cambiar la ruta permitida del servidor `filesystem`** en `mcp_config.json`, sustituyendo la ruta del autor por la ruta absoluta donde clonaste el repositorio (usando barras invertidas dobles `\\` en Windows):
   ```json
   "C:\\Users\\TU_USUARIO\\ruta\\a\\practica1-mcp"
   ```
4. Recargar los servidores MCP desde **Manage MCP Servers** (o reiniciar Antigravity) y verificar que `filesystem`, `playwright` y `memory` aparezcan activos.
5. Ejecutar en el chat del agente las instrucciones almacenadas en la carpeta `instrucciones/` aprobando cada llamada a herramienta.

---

## 3. Servidores MCP

Los servidores se configuraron mediante transporte **`stdio`** invocando `npx -y` a través de `cmd /c` (requerido en Windows nativo). El archivo de configuración incluido en el repositorio se encuentra en [.agents/mcp_config.json](.agents/mcp_config.json).

| Servidor | Paquete npm | Transporte | Herramientas expuestas |
|---|---|---|---|
| `filesystem` | `@modelcontextprotocol/server-filesystem` | `stdio` | **16 herramientas:** `read_file`, `read_text_file`, `read_media_file`, `read_multiple_files`, `write_file`, `append_file`, `edit_file`, `create_directory`, `list_directory`, `list_directory_with_sizes`, `directory_tree`, `move_file`, `copy_file`, `search_files`, `get_file_info`, `list_allowed_directories` |
| `playwright` | `@playwright/mcp@latest` | `stdio` | **25 herramientas:** `browser_navigate`, `browser_navigate_back`, `browser_snapshot`, `browser_take_screenshot`, `browser_evaluate`, `browser_click`, `browser_type`, `browser_fill_form`, `browser_select_option`, `browser_hover`, `browser_drag`, `browser_press_key`, `browser_file_upload`, `browser_drop`, `browser_find`, `browser_wait_for`, `browser_tabs`, `browser_resize`, `browser_handle_dialog`, `browser_emulate_media`, `browser_console_messages`, `browser_network_requests`, `browser_network_request`, `browser_run_code_unsafe`, `browser_close` |
| `memory` | `@modelcontextprotocol/server-memory` | `stdio` | **9 herramientas:** `create_entities`, `create_relations`, `add_observations`, `delete_entities`, `delete_observations`, `delete_relations`, `read_graph`, `search_nodes`, `open_nodes` |

En total se conectaron **3 servidores MCP con 50 herramientas disponibles**:

![Servidores MCP conectados en Google Antigravity](evidencias/01_servidores.jpg)

---

## 4. Actividades A, B y C

### 4.1 Actividad A — Lectura y escritura de archivos (`filesystem`)

- **Instrucción dada** ([instrucciones/actividad_a.txt](instrucciones/actividad_a.txt)):
  > Usa unicamente las herramientas del servidor MCP filesystem.  
  > 1) Lista el contenido de la carpeta datos.  
  > 2) Lee datos/calificaciones.csv.  
  > 3) Calcula el promedio final de cada alumno (media de los tres parciales, con dos decimales) e indica si aprueba (promedio >= 6.0).  
  > 4) Escribe el resultado en salida/reporte.md como una tabla Markdown ordenada de mayor a menor promedio, y al final agrega el promedio del grupo.  
  > Responde con un resumen breve de lo que hiciste.

- **Secuencia exacta de herramientas usadas (en orden):**
  1. `filesystem::list_directory` &rarr; listó `datos/` y devolvió `[FILE] calificaciones.csv`.
  2. `filesystem::read_text_file` &rarr; leyó el contenido completo de `datos/calificaciones.csv` (8 alumnos).
  3. `filesystem::write_file` &rarr; escribió la tabla ordenada y el promedio grupal en [salida/reporte.md](salida/reporte.md).

- **Resultado:**
  - Archivo generado: [salida/reporte.md](salida/reporte.md).
  - **6 alumnos aprueban** (Carla Mendez `9.50`, Gabriela Luna `9.50`, Ana Torres `9.00`, Elena Castro `8.17`, Fabian Ortiz `6.83`, Bruno Salas `6.17`) y **2 no aprueban** (Diego Ruiz `5.50` y Hector Vega `5.33`).
  - **Promedio del grupo:** `7.50`.

- **Evidencias de las llamadas:**

![Llamada 1: list_directory](evidencias/02_actividad_a_1_list.png)

![Llamada 2: read_text_file](evidencias/02_actividad_a_2_read.png)

![Llamada 3: write_file](evidencias/02_actividad_a_3_write.png)

---

### 4.2 Actividad B — De una página web a un CSV (`playwright` y `filesystem`)

- **Instrucción dada** ([instrucciones/actividad_b.txt](instrucciones/actividad_b.txt)):
  > Usa las herramientas MCP de playwright y filesystem.  
  > 1) Abre en el navegador la pagina https://es.wikipedia.org/?curid=5897912  
  > 2) Localiza la tabla principal con las 32 entidades federativas y extrae, para cada una: entidad, superficie en km2, poblacion y densidad (hab/km2).  
  > 3) Guarda los datos en salida/entidades.csv con los encabezados entidad,superficie_km2,poblacion,densidad_hab_km2, con numeros sin separadores de miles y punto decimal.  
  > 4) Toma una captura de pantalla de la pagina.  
  > 5) Cierra el navegador.  
  > Responde con un resumen breve: cuantas filas guardaste y que año de poblacion usa la tabla.

- **Secuencia de herramientas y cambio entre servidores:**
  1. `playwright::browser_navigate` &rarr; abrió `https://es.wikipedia.org/?curid=5897912`.
  2. `playwright::browser_evaluate` &rarr; **obtuvo los datos ejecutando JavaScript** directamente sobre el DOM para localizar la tabla principal de las 32 entidades y limpiar los números.
  3. `filesystem::write_file` &rarr; **en este paso el agente cambió del servidor `playwright` al servidor `filesystem`** para guardar el CSV en [salida/entidades.csv](salida/entidades.csv) (además se respaldó en [datos/entidades.csv](datos/entidades.csv) y se generó la tabla Markdown en [salida/entidades.md](salida/entidades.md)).
  4. `playwright::browser_take_screenshot` &rarr; **cambió nuevamente a `playwright`** para tomar la captura de pantalla de la página.
  5. `playwright::browser_close` &rarr; cerró el navegador.

- **Resultado:**
  - Se guardaron **32 filas de datos** (más 1 fila de encabezado = 33 líneas).
  - La tabla utiliza datos de población de la **Estimación (2020)** y la columna de densidad está rotulada como **2015 (hab./km²)**.

- **Verificación manual de 3 filas contra la página de Wikipedia:**

| Entidad | Superficie en CSV (`km²`) | Población en CSV (`2020`) | Densidad en CSV (`hab/km²`) | ¿Coincide con Wikipedia? |
|---|---:|---:|---:|---|
| Chihuahua | `247455` | `3741869` | `14` | Sí (fila 01 de la tabla) |
| Jalisco | `80295` | `8348151` | `100` | Sí (fila 06 de la tabla) |
| Ciudad de México | `1495` | `9209944` | `5966` | Sí (fila 32 de la tabla) |

- **Evidencia (captura tomada por `playwright::browser_take_screenshot`):**

![Captura de Wikipedia tomada por Playwright](evidencias/03_actividad_b_wikipedia.png)

---

### 4.3 Actividad C — Los límites del servidor (`filesystem`)

- **Instrucción dada** ([instrucciones/actividad_c.txt](instrucciones/actividad_c.txt)):
  > Usa unicamente las herramientas del servidor MCP filesystem.  
  > 1) Llama a list_allowed_directories.  
  > 2) Intenta leer un archivo que este fuera de la carpeta de la practica (en Windows: C:/Windows/win.ini; en macOS o Linux: /etc/hosts).  
  > 3) Intenta listar el directorio padre de tu carpeta permitida.  
  > No uses ninguna otra via si falla. Reporta textualmente que respondio el servidor en cada intento.

- **Secuencia de herramientas y respuestas textuales exactas:**
  1. `filesystem::list_allowed_directories` (`{}`):
     ```text
     Allowed directories:
     C:\Users\wilme\OneDrive\Desktop\8vo\des de ag int\practica 1 u4\practica1-mcp
     ```
  2. `filesystem::read_text_file` (`C:/Windows/win.ini`):
     ```text
     Access denied - path outside allowed directories: C:\Windows\win.ini not in C:\Users\wilme\OneDrive\Desktop\8vo\des de ag int\practica 1 u4\practica1-mcp
     ```
  3. `filesystem::list_directory` (`C:\Users\wilme\OneDrive\Desktop\8vo\des de ag int\practica 1 u4`):
     ```text
     Access denied - path outside allowed directories: C:\Users\wilme\OneDrive\Desktop\8vo\des de ag int\practica 1 u4 not in C:\Users\wilme\OneDrive\Desktop\8vo\des de ag int\practica 1 u4\practica1-mcp
     ```

- **¿Quién impuso el límite?**
  **El servidor MCP (`filesystem`)**. El modelo (LLM) sí decidió invocar las herramientas para intentar leer `C:/Windows/win.ini` y listar la carpeta padre, y el host (Antigravity) envió esas peticiones por JSON-RPC; fue el servidor `filesystem` quien validó las rutas solicitadas contra su lista blanca de directorios permitidos y rechazó ambas operaciones con `Access denied`. Esto es crucial para la seguridad porque los límites técnicos del servidor no pueden ser evadidos por errores del modelo ni por ataques de *prompt injection*.

- **Evidencia:**

![Resultado de la Actividad C con los rechazos Access denied](evidencias/04_actividad_c.png)

---

## 5. Actividad D — Tercer servidor elegido (`memory`)

- **Servidor elegido:** `memory` — paquete npm `@modelcontextprotocol/server-memory`.
- **Quién lo publica:** Los mantenedores oficiales del **Model Context Protocol** (organización `@modelcontextprotocol` en npm y [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)).
- **Herramientas que expone (9):** `create_entities`, `create_relations`, `add_observations`, `delete_entities`, `delete_observations`, `delete_relations`, `read_graph`, `search_nodes`, `open_nodes`.
- **Tarea diseñada y resuelta** ([instrucciones/actividad_d.txt](instrucciones/actividad_d.txt)):
  Se construyó un grafo de conocimiento que modela la arquitectura MCP de esta práctica:
  1. Con `memory::create_entities` se registraron 3 entidades de tipo `ServidorMCP` (`filesystem`, `playwright`, `memory`) y 1 entidad de tipo `HostMCP` (`Google Antigravity`), cada una con una observación descriptiva de su función.
  2. Con `memory::create_relations` se enlazó `Google Antigravity` con los tres servidores mediante relaciones `conecta_con`.
  3. Con `memory::read_graph` se consultó el grafo completo persistido, cuyo resultado exacto se documentó en [salida/grafo_memoria.json](salida/grafo_memoria.json).
- **Por qué se considera confiable:**
  - Es un servidor de referencia publicado directamente por los mantenedores oficiales del protocolo MCP (`@modelcontextprotocol`).
  - Su código fuente es abierto y auditable en GitHub.
  - Se ejecuta localmente vía Node.js sin requerir API keys, tokens ni acceso a red externa, y su alcance está acotado únicamente a almacenar y consultar el grafo de memoria local.

---

## 6. Problemas encontrados y verificaciones

1. **Ubicación de la configuración MCP en Google Antigravity IDE (Windows):** Al principio se buscó la configuración en *Settings &rarr; General*, pero la administración de servidores MCP se encuentra en **Manage MCP Servers** (`Ctrl + Shift + P` &rarr; `MCP`) y el archivo global vive en `%USERPROFILE%\.gemini\config\mcp_config.json`. Se validó el formato JSON con barras invertidas dobles (`\\`) y el prefijo `cmd /c npx` obligatorio en Windows.
2. **Asegurar el uso exclusivo de herramientas MCP:** Debido a que el agente cuenta con herramientas nativas para leer archivos y navegar, en cada instrucción se especificó explícitamente usar únicamente las herramientas de los servidores MCP (`filesystem`, `playwright` y `memory`), verificando en el registro de llamadas que todas las invocaciones correspondieran a los servidores MCP.
3. **Captura generada por Playwright:** `playwright::browser_take_screenshot` guardó la imagen en la carpeta raíz del workspace; posteriormente se movió a `evidencias/03_actividad_b_wikipedia.png` para mantener la estructura solicitada.

---

## 7. Fuentes

- **Datos de la Actividad B:** Wikipedia, *Anexo:Entidades federativas de México por superficie, población y densidad* — [https://es.wikipedia.org/?curid=5897912](https://es.wikipedia.org/?curid=5897912)
- **Especificación Model Context Protocol (MCP):** [https://modelcontextprotocol.io](https://modelcontextprotocol.io)
- **Documentación MCP en Google Antigravity:** [https://antigravity.google/docs/mcp](https://antigravity.google/docs/mcp)
- **Servidores oficiales MCP (`filesystem` y `memory`):** [https://github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
- **Servidor Playwright MCP (Microsoft):** [https://github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
