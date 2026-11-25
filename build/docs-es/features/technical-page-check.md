---
source_hash: 96117e0395627eabc92e44f26d438f8509ad45b627c30f026ca54fb986808a34
---
!!! note "Traducción automática"
    Esta página fue traducida por IA. La versión en inglés es la versión autorizada.

    [Leerla en inglés](https://himoose.com/docs/features/technical-page-check/)

# Comprobación técnica de página

## Para qué sirve

Una comprobación técnica de página examina la parte técnica de una página: si los rastreadores de búsqueda y de IA pueden obtenerla, si se puede indexar y qué falla en su HTML. Funciona con una página publicada y con una página de vista previa o de pruebas antes del lanzamiento, de modo que puede encontrar los problemas de una página rediseñada antes de que sustituya a la publicada.

Las comprobaciones de la página son reglas fijas en las que no interviene ningún modelo, así que la misma página da el mismo resultado. Una página en la que no falla nada da una lista vacía, y ese es un resultado normal. La comprobación está disponible en todos los planes, incluido el gratuito.

No juzga la redacción ni puntúa la página. Use una [AEO audit](aeo-audits.md) para la auditoría de contenido con puntuación.

## Ejecutar una comprobación

1. Abra el menú **Herramientas** y elija **Comprobación técnica de página**, o pídala en el chat, por ejemplo «Comprueba los problemas técnicos de esta página».
2. Escriba la **Dirección de la página**. Una comprobación cubre una página. Una dirección de vista previa o de pruebas sirve si no pide contraseña.
3. Si esta página sustituye a una existente, escriba también la **Dirección de la página antigua**. Este campo es opcional.
4. Haga clic en **Comprobar esta página**. Una comprobación tarda de uno a tres minutos.

Elija un proyecto antes de empezar. La página no tiene que pertenecer al sitio del proyecto.

## Qué muestra el resultado

El resultado empieza con dos respuestas:

- **¿Pueden los rastreadores obtener esta página?** Sí, en parte o no. La sección **Rastreadores** enumera Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot y Perplexity-User. Cada línea sale de las reglas de `robots.txt` para ese rastreador y de una solicitud de la página que lleva su nombre.
- **¿Se puede indexar esta página?** Sí o no, con el motivo exacto: el código de estado, una etiqueta o cabecera `noindex`, `robots.txt` o una URL canónica que apunta a otra página.

Después vienen los hallazgos, divididos en **Problemas** y **Menores**. Cada hallazgo nombra qué falla y tiene tres líneas: **Dónde** (el elemento, la URL o el valor exactos), **Por qué importa** y **Siguiente paso** (el paso que hay que dar).

La comprobación cubre:

- las redirecciones y el tiempo de respuesta
- la URL canónica y el sitemap
- lo que solo existe después de que se ejecute JavaScript (texto, encabezados, enlaces, título, URL canónica, datos estructurados), comparando el HTML que envía el servidor con la página cargada en un navegador
- el título, la meta descripción, las etiquetas para compartir, la etiqueta de idioma y la etiqueta viewport
- el número de H1, el orden de los encabezados, los datos estructurados que no se pueden analizar y el texto de relleno
- imágenes: un atributo alt que falta, el tamaño del archivo, un archivo mucho más grande que el tamaño al que se muestra, anchura y altura que faltan, una imagen de la parte superior configurada para cargarse tarde e imágenes que no se cargan
- enlaces: rotos, que redirigen, escritos con una dirección de vista previa, sin texto o que solo funcionan con JavaScript

Después de los hallazgos, el resultado muestra:

- **Peso de la página**: el tamaño del HTML, sus tokens como HTML sin procesar, los tokens del texto de la página tras la conversión y los tokens antes de que empiece el contenido principal. Los recuentos de tokens son estimaciones.
- **Qué se comprobó**: cuántas imágenes y enlaces se comprobaron, si se comparó el HTML con la página después de ejecutar JavaScript, si el sitio tiene un archivo `llms.txt` y los tipos de datos estructurados de la página.
- **Sin comprobar**: cualquier comprobación que no se pudo ejecutar, con el motivo.

Una página de vista previa que está bloqueada para la búsqueda se indica como no indexable, porque eso es lo que ve un rastreador. Deje ese hallazgo de lado cuando el bloqueo sea a propósito.

El resultado se queda en el chat. No se guarda en su [Library](../library/overview.md).

## Comparación con la página a la que sustituye

Con una dirección de página antigua, el resultado añade **Comparación con la página antigua**: lo que la página antigua tiene y la página nueva ha perdido. Cubre el título, la meta descripción, el H1, los encabezados de sección, la longitud del texto, los enlaces internos, los datos estructurados y la URL canónica, y si la ruta cambió y necesita una redirección.

En la aplicación de escritorio, el resultado añade también **Lo que la página antigua obtiene hoy**, para los últimos 90 días:

- sus clics, impresiones y posición media en Google, y las búsquedas que conviene proteger, cuando [Google Search Console](../integrations/google-search-console.md) está conectado para el proyecto
- cuántas respuestas de IA guardadas la citan, y para qué prompts, cuando el proyecto tiene resultados de [visibilidad](../visibility/overview.md) guardados

Conviene proteger una búsqueda con 10 clics o más, o con una posición media entre las 10 primeras y 100 impresiones o más. Conviene proteger un prompt cuando la página antigua se citó en 3 o más de sus respuestas guardadas y en al menos el 10 % de ellas.

Después, un modelo compara las dos páginas. Bajo **En riesgo en la página nueva** avisa solo donde la página nueva ya no responde a una de esas búsquedas o prompts, sea cual sea la redacción. Una segunda pasada del modelo comprueba cada aviso con las dos páginas, y las cifras de un aviso salen de los datos, nunca del modelo. Que no haya avisos es un resultado normal.

Esta parte usa el [modelo para tareas de redacción](../integrations/hi-moose-mcp.md#modelo-para-tareas-de-redaccion) y cuenta para el uso de modelos de su plan. En un plan gestionado gratuito solo se ejecuta cuando hay un [modelo local](../getting-started/settings.md#local-model) cargado.

## Dónde se ejecuta

- **En la aplicación de escritorio**, la comprobación se ejecuta en su equipo. No hay límite en el número de ejecuciones.
- **En la aplicación web**, la comprobación se ejecuta en la nube de Hi, Moose. Una ejecución en la nube omite dos comprobaciones de imágenes (un archivo mucho más grande que el tamaño al que se muestra y una imagen de la parte superior configurada para cargarse tarde) y la parte sobre lo que obtiene la página antigua. El resultado las indica bajo **Sin comprobar**. Las ejecuciones en la nube tienen un límite para cada cuenta: 5 por minuto, y 20 al día en el plan gratuito o 200 al día en los planes de pago.

Las solicitudes llevan el nombre de cada rastreador, pero salen de Hi, Moose. Por eso la comprobación no ve una regla del sitio que permite o bloquea a un rastreador por su dirección de red. Una página protegida con contraseña se indica como tal, y las demás comprobaciones describen entonces el formulario de contraseña.

## Desde Claude, ChatGPT y otras apps MCP

La misma comprobación está disponible para una app conectada como la herramienta `technical_page_check`. La [referencia de herramientas](../integrations/hi-moose-mcp/tools.md#technical_page_check) enumera sus entradas y los campos del resultado.
