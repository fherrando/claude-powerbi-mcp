# Guía: conectar Claude Desktop a Power BI con el MCP

## La idea

Claude y Power BI son dos programas que no se conocen. El **MCP** (Model Context Protocol) es el puente: un pequeño servidor de Microsoft que corre en tu computadora y le permite a Claude leer y, si lo autorizás, modificar el modelo que tenés abierto en Power BI Desktop.

```
Claude Desktop  ⇄  MCP de Power BI (en tu PC)  ⇄  Power BI Desktop (tu .pbix abierto)
```

## Videos paso a paso

### 1. Instalar Node.js

https://github.com/user-attachments/assets/d322f09a-07c5-4c30-839d-bc66f3f55dfd

### 2. Conectar Claude a Power BI

https://github.com/user-attachments/assets/268f4a8d-7584-49a6-bd69-dc60f8cffa4f

## 1. Qué necesitás

| Requisito             | Detalle                                                                                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Windows 10 u 11       | Power BI Desktop solo existe para Windows. En Mac, podés usar una máquina virtual de Windows (Parallels o VMware Fusion) y hacer todo adentro de ella. |
| Power BI Desktop      | Gratis, desde Microsoft Store.                                                                                                                        |
| Claude Desktop        | La app de escritorio de Claude (claude.ai/download), con tu cuenta iniciada. La versión web no sirve: el MCP es local.                                |
| Node.js (versión LTS) | Es lo que permite ejecutar el comando npx.                                                                                                            |
| Un archivo .pbix      | El modelo con el que vas a trabajar. **Hacé una copia de seguridad antes de empezar.**                                                                |

**Verificá Node.js.** Abrí PowerShell (tecla Windows, escribí "PowerShell") y corré:

```
node -v
npx -v
```

Si los dos devuelven un número de versión, seguí. Si dice que no reconoce el comando, reiniciá la PC después de instalar Node.js y probá de nuevo.

## 2. Configurar el MCP en Claude Desktop

1.  Abrí Claude Desktop.

2.  Andá a **Configuración → Aplicación de escritorio → Extensiones → Administrar → Editar configuración**. Se abre la carpeta con el archivo claude_desktop_config.json.

3.  Abrí ese archivo con el Bloc de notas.

4.  Si está vacío o solo tiene {}, reemplazá todo por esto:

```json
{
  "mcpServers": {
    "powerbi": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@microsoft/powerbi-modeling-mcp@latest",
        "--start"
      ],
      "env": {
        "PBI_MODELING_MCP_ACCEPT_EULA": "true"
      }
    }
  }
}
```

> Copiá el bloque con el botón de copiar que aparece arriba a la derecha del recuadro. No lo copies desde un PDF: ahí las líneas se pueden cortar y el archivo queda inválido.

5.  Si el archivo ya tenía otras cosas (por ejemplo, otro bloque mcpServers o preferences), no lo borres: agregá solo el bloque "powerbi": { ... } dentro de mcpServers, separado por coma del anterior.

6.  Guardá el archivo.

**Por qué cmd /c:** en Windows, Claude Desktop a veces no encuentra npx si se lo llama directo. Pasarlo por cmd lo resuelve.

**Por qué sin --readonly:** así Claude puede crear medidas, relaciones y tablas, que es donde está su verdadero potencial. Claude te muestra cada cambio y espera tu OK antes de aplicarlo.

**Qué hace la línea env:** acepta de entrada los términos de uso (EULA) de Microsoft, así el servidor no los pide en el primer chat. Leelos en el repositorio oficial antes de usarlo (ver link al final).

## 3. Reiniciar Claude Desktop de verdad

Cerrar la ventana no alcanza: Claude sigue corriendo en segundo plano y no lee la configuración nueva.

1.  Buscá el ícono de Claude en la **bandeja del sistema**, abajo a la derecha junto al reloj (puede estar escondido en la flechita ^).

2.  Clic derecho → **Salir**.

3.  Volvé a abrir Claude Desktop.

**Cómo saber que funcionó:** en **Configuración → Aplicación de escritorio → Extensiones** tiene que aparecer powerbi con la etiqueta verde **En ejecución** (*running*). En un chat nuevo, el ícono de herramientas muestra las herramientas de Power BI.

## 4. Conectarte a tu modelo

1.  Abrí tu .pbix en Power BI Desktop y dejalo abierto.

2.  En Claude Desktop, abrí un chat nuevo y escribí, con el nombre de tu archivo:

> Conectate a 'NombreDeTuArchivo' en Power BI Desktop y listá las tablas.

3.  Claude también te va a pedir permiso para usar cada herramienta. Podés aprobar una vez o "siempre para este chat".

Si Claude devuelve la lista de tablas, estás conectado.

## 5. La regla de oro: OK antes de cada cambio

El MCP con escritura permite que Claude modifique tu modelo. Para trabajar seguro, pegá esto en las **instrucciones de un Proyecto** de Claude Desktop:

“Trabajás sobre mi modelo de Power BI Desktop a través del MCP.

1.  Antes de crear, modificar o borrar cualquier cosa (medidas, columnas, tablas, relaciones), mostrame la lista exacta de cambios y esperá mi OK.

2.  Consultas de solo lectura (listar, ejecutar DAX para ver resultados) no necesitan OK.

3.  Nunca borres ni renombres tablas o columnas existentes sin que te lo pida explícitamente.

4.  No cambies las consultas de Power Query.

5.  Si algo falla, pará, explicame el error y proponé el arreglo antes de seguir.”

Después de cada cambio importante, guardá el .pbix en Power BI Desktop (Ctrl+G). Si algo sale mal, cerrá sin guardar y volvés al estado anterior.

## 6. Para empezar a probar

Preguntas de ejemplo, de menor a mayor:

- "¿Qué tablas y relaciones tiene el modelo? ¿Falta alguna relación?"

- "¿Cuánto vendimos el último mes contra el mismo mes del año anterior?"

- "Creá una medida de margen bruto % en una carpeta Rentabilidad." (acá te tiene que pedir OK)

- "¿Qué sucursal conviene revisar y por qué? Dame dos opciones con su riesgo."

## 7. Problemas frecuentes

| Síntoma                                   | Qué hacer                                                                                                                                            |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| powerbi no aparece en Extensiones       | El JSON tiene un error (falta una coma o una llave). Pegalo en jsonlint.com para revisarlo. Después cerrá Claude desde la bandeja y abrilo de nuevo. |
| Aparece con estado *failed*               | Revisá que node -v funcione. Si recién instalaste Node.js, reiniciá la PC.                                                                           |
| Cambiaste la configuración y no pasa nada | Cerraste solo la ventana. Salí desde la bandeja del sistema.                                                                                         |
| "No encuentro el modelo"                  | Power BI Desktop tiene que estar abierto con el archivo cargado. Usá el nombre exacto del archivo.                                                   |
| Tarda mucho la primera vez                | Es normal: npx descarga el servidor. Las siguientes veces arranca rápido.                                                                            |

## 8. Cuidados

- **Usá el servidor oficial:** el paquete correcto es @microsoft/powerbi-modeling-mcp, publicado por Microsoft (repositorio [microsoft/powerbi-modeling-mcp](https://github.com/microsoft/powerbi-modeling-mcp)).

- **Copia de seguridad:** guardá una copia del .pbix antes de dejar que Claude haga cambios. Los modelos de IA pueden equivocarse.

- **Tus datos viajan a Claude:** lo que el MCP lee del modelo se envía a Claude para responder. No uses datos confidenciales de una empresa sin autorización.

- **Modelo e Informes:** el MCP trabaja sobre el modelo (tablas, columnas, medidas, relaciones, DAX) y también puede armar páginas del informe y gráficos (conviene revisar cómo quedó antes de guardar).

## Fuente

Repositorio oficial de Microsoft: [microsoft/powerbi-modeling-mcp](https://github.com/microsoft/powerbi-modeling-mcp)

Video con la instalación paso a paso: [YouTube](https://www.youtube.com/watch?v=diKwURHwisw)
