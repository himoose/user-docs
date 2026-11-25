---
source_hash: 723aeeb938523997c4657fa066cdd2d3750ab24500628df41a5032c35ce2340d
---
!!! note "Traducción automática"
    Esta página fue traducida por IA. La versión en inglés es la versión autorizada.

    [Leerla en inglés](https://himoose.com/docs/integrations/hi-moose-mcp/tools/)


# Referencia de herramientas

Todas las herramientas que Hi, Moose MCP ofrece a una app conectada, con lo que reciben y lo que devuelven. Tú no llamas a las herramientas: la app elige la herramienta según lo que pides. Esta página te dice qué pedir y qué esperar.

Todas las herramientas salvo `list_projects` y `get_result` reciben un **proyecto**, por el nombre que aparece en Hi, Moose. Di el nombre del proyecto en tu petición cuando tengas más de uno, por ejemplo «para el proyecto Acme».

## Cuánto tarda cada cosa

| Herramienta | Tiempo habitual |
|---|---|
| Listar proyectos, briefs, borradores | Unos segundos |
| Comprobar cobertura del sitio | Menos de un minuto |
| Buscar páginas del sitio | Alrededor de un minuto; unos minutos en un sitio grande |
| Comprobación de visibilidad, leer una respuesta | Unos segundos |
| Lista de oportunidades | De unos segundos a un minuto |
| Análisis de brechas frente a un competidor | De uno a dos minutos |
| Lista de seguimiento, resumen de visibilidad, lista de resultados | Unos segundos |
| Comprobación de la conexión con Search Console, consulta de Search Console | Unos segundos |
| Brief de contenido, borrador, preguntas frecuentes, puntos clave, imagen destacada | De uno a tres minutos |
| Revisión de borrador | De uno a dos minutos |
| Comprobación técnica de página | De uno a tres minutos |
| Auditoría AEO | De dos a cuatro minutos |
| Actualización de contenido | De tres a seis minutos |
| Enlaces internos | Alrededor de un minuto |
| Episodio de audio | 5 minutos el corto, 9 el estándar, 15 el profundo |

Cuando una herramienta tarda más de lo que la app está dispuesta a esperar, responde «sigue en curso» con un id de trabajo. La app usa entonces `get_result` para recoger el trabajo terminado; pídele que vuelva a comprobarlo si no lo hace.

## Proyectos y Library

### list_projects

Lista los proyectos de Hi, Moose en los que puedes trabajar. Todas las demás herramientas necesitan un proyecto, así que la app suele llamar a esta primero.

Pide: «Lista mis proyectos de Hi, Moose».

### list_briefs

Lista los briefs de contenido guardados en la Library de un proyecto, los más recientes primero, hasta 50. Úsala cuando te refieras a un brief creado antes.

Pide: «Muestra los briefs guardados de Acme».

### list_drafts

Lista los borradores guardados en la Library de un proyecto, los más recientes primero, hasta 50.

Pide: «¿Qué borradores tengo en Acme?».

### get_result

Recoge el trabajo iniciado por otra herramienta, por id de trabajo. Espera hasta un minuto a que termine. La app la llama por su cuenta; solo la necesitas cuando la app dice que el trabajo sigue en curso y quieres que vuelva a comprobarlo.

## Cobertura del sitio

### check_site_coverage

Comprueba en el último rastreo de tu sitio si hay páginas que ya cubren uno o más temas.

| Entrada | Obligatoria | Significado |
|---|---|---|
| topics | sí | De una a quince frases cortas, como «generación de SBOM para Python» |
| parentTopic | no | El tema más amplio al que pertenecen los temas, usado para juzgar la cobertura parcial |

Para cada tema responde **covered**, **partial**, **uncovered** o **unknown**, con las URLs de las páginas más cercanas como evidencia y la fecha del rastreo comprobado. Unknown significa que la comprobación no pudo ejecutarse para ese tema, no que el sitio no lo cubra.

Pide: «¿Nuestro sitio ya cubre SCA frente a SAST?».

### find_site_pages

Lista todas las páginas del último rastreo de tu sitio relacionadas con un tema, para un inventario de contenido o una revisión de lo que ya existe. Hi, Moose puntúa cada página indexada frente al tema; después un modelo revisa cada candidata y descarta las páginas que solo comparten una palabra con él.

| Entrada | Obligatoria | Significado |
|---|---|---|
| topic | sí | Una frase corta, como «generación de SBOM», de hasta 200 caracteres |
| limit | no | Una lista más corta, cuando solo quieres las páginas más cercanas. Sin él recibes todas las páginas relacionadas, hasta 500. |
| urlContains | no | Solo las páginas cuya URL contiene este texto, por ejemplo «/learn/» |
| includePassages | no | Devuelve también el pasaje de cada página que mejor coincidió con el tema. Alarga mucho el resultado. Por defecto false. |

Devuelve las páginas relacionadas, de la más cercana a la menos, cada una con URL, título, puntuación de similitud, tipo de página y fechas, además de cuántas páginas se revisaron, si la lista se cortó y la fecha del rastreo. Usa `check_site_coverage` cuando la pregunta sea si un tema está cubierto.

Pide: «Lista todas las páginas que tenemos sobre generación de SBOM».

## Contenido

### create_content_brief

Crea un brief de contenido informado por la búsqueda: objetivo, audiencia, justificación, grupos de palabras clave, estructura recomendada y restricciones, basado en resultados de búsqueda en vivo, el rastreo de tu sitio, las guías de marca y el Brand Truth.

| Entrada | Obligatoria | Significado |
|---|---|---|
| topic | sí | El tema, la pregunta o el título provisional, hasta 400 caracteres |
| targetUrl | no | La página de tu sitio a la que va dirigido el brief |
| templateType | no | El tipo de contenido: «Blog post», «Landing page», «Comparison page», «Guide» |
| guidance | no | Requisitos decididos en otro sitio: enfoque, puntos imprescindibles, tono. Hasta 4.000 caracteres. |
| opportunityId | no | El id de una fila de `visibility_list_opportunities`. Hi, Moose en el dispositivo host busca la fila, añade al brief sus pruebas del hueco y lee las páginas que los motores de respuesta citaron para ella. |
| referenceUrls | no | Hasta 6 URL de páginas que los motores de respuesta citaron para este tema, normalmente las fuentes de esa fila de oportunidad. Hi, Moose lee cada página completa y se la da al brief como fuente de referencia. Funciona en el dispositivo host y en la nube. |

Devuelve el brief como texto más un id de brief que usa la herramienta de borrador. Se guarda en la Library. Cuando el brief parte de una oportunidad, su lista «Datos utilizados» indica cuántas de esas páginas citadas se leyeron, con el número de palabras.

Pide: «Escribe un brief de contenido para una guía de generación de SBOM para equipos de Python».

### create_draft

Escribe un primer borrador publicable a partir de un brief, con la voz de tu marca, basado en el brief, el Brand Truth y las guías de marca, con enlaces internos elegidos del rastreo de tu sitio y una pasada de pulido.

| Entrada | Obligatoria | Significado |
|---|---|---|
| briefId | una de las dos | Un brief creado en Hi, Moose |
| brief | una de las dos | Un brief escrito en otro sitio, como texto, hasta 60.000 caracteres |
| briefTitle | no | El título provisional, cuando se pasa un brief como texto |
| templateType | no | El tipo de contenido, cuando se pasa un brief como texto |
| guidance | no | Requisitos extra, hasta 4.000 caracteres |

Devuelve el borrador como texto más un id de borrador. Se guarda en la Library.

Pide: «Redacta el artículo a partir de ese brief» o «Aquí tienes un brief que escribí, redáctalo para Acme: ...».

### refresh_content

Actualiza contenido que ya tienes. Hi, Moose lee el contenido actual, deduce la consulta de búsqueda a la que apunta (o usa la que le indiques), ejecuta la misma investigación en vivo que un brief de contenido para esa consulta y compara ambos: qué sigue funcionando, qué suena desactualizado, qué datos hay que actualizar, qué cubren las páginas que posicionan y las citadas que tu contenido no cubre, y qué preguntas hacen los usuarios que tu contenido no responde.

| Entrada | Obligatoria | Significado |
|---|---|---|
| url | una de las tres | La página publicada. La mejor opción, porque la comparación usa exactamente lo que está publicado. |
| draftId | una de las tres | Un borrador guardado |
| content | una de las tres | El contenido actual como texto, hasta 60.000 caracteres |
| title | no | El título, cuando pasas el contenido como texto |
| targetQuery | no | La pregunta o consulta de búsqueda que el contenido actualizado debe ganar, hasta 200 caracteres. Sin ella, Hi, Moose detecta la consulta principal a partir del contenido y la indica en el resultado. |
| templateType | no | El tipo de contenido, como "Entrada de blog" o "Página de destino" |
| guidance | no | Requisitos para la actualización: secciones que deben mantenerse, puntos que deben añadirse, tono. Hasta 4.000 caracteres. |

Devuelve dos cosas, ambas guardadas en la Library: un brief de actualización (la comparación, una lista de cambios y un brief de contenido completo para la versión actualizada) y un borrador revisado que conserva la estructura, la voz y los enlaces actuales y aplica los cambios. Descarga el brief desde la Library como PDF, Word o Markdown cuando necesites justificar la actualización internamente.

Pide: "Actualiza https://acme.example/guides/sbom." o "Este artículo tiene dos años, actualízalo para 'herramientas de generación de SBOM': ..."

### create_featured_image

Crea una imagen destacada para un artículo, de 1200 por 630, con tu estilo de imagen guardado cuando hay uno definido.

| Entrada | Obligatoria | Significado |
|---|---|---|
| draftId | una de las dos | Un borrador creado en Hi, Moose |
| title y summary | una de las dos | El título del artículo y un resumen breve, hasta 6.000 caracteres, cuando no hay borrador |
| styleIntent | no | Un deseo para esta imagen concreta: ambiente, escena, colores. El estilo guardado sigue aplicándose. |

Devuelve la imagen, un enlace al PNG y un texto alternativo escrito a partir de la imagen terminada: describe primero la imagen y nombra una vez el tema del artículo, unos 125 caracteres, en el idioma del artículo. El archivo también se guarda en el dispositivo anfitrión.

Pide: «Haz una imagen destacada para ese borrador, luz de tarde, sin personas».

### create_faqs

Escribe preguntas frecuentes con respuestas para un contenido, con la voz de tu marca, más el marcado de esquema FAQPage listo para pegar en la página. En las cuentas de pago, las preguntas se investigan primero a partir del comportamiento real de búsqueda.

| Entrada | Obligatoria | Significado |
|---|---|---|
| draftId | una de las dos | Un borrador guardado |
| url | una de las dos | Una página publicada de tu sitio |
| guidance | no | Audiencia, preguntas que deben aparecer, tono. Hasta 4.000 caracteres. |

Pide: «Escribe preguntas frecuentes para https://acme.example/guides/sbom».

### create_key_points

Escribe los puntos clave de un contenido: afirmaciones cortas y citables con la voz de tu marca que los motores de respuesta pueden recoger.

| Entrada | Obligatoria | Significado |
|---|---|---|
| draftId | una de las dos | Un borrador guardado |
| url | una de las dos | Una página publicada de tu sitio |
| guidance | no | Audiencia, puntos que deben aparecer, tono. Hasta 4.000 caracteres. |

Pide: «Dame los puntos clave del borrador de la guía de SBOM».

## Auditorías y enlaces

### review_draft

Revisa un borrador antes de que lo publiques y devuelve hasta cinco hallazgos, el más importante primero. Es una lectura editorial rápida centrada en AEO, SEO y texto que suena escrito por IA. El borrador puede venir de cualquier sitio: Google Docs, Word, tu CMS o el chat. Sirve tanto para una persona que pregunta en un chat como para un agente que corrige el borrador por su cuenta.

| Entrada | Obligatoria | Significado |
|---|---|---|
| content | sí | El borrador completo como texto o Markdown, con su título, sus encabezados y sus enlaces tal como están escritos. Hasta 300 KB, unos 300.000 caracteres o 45.000 palabras. |
| targetQuery | no | La pregunta o la búsqueda que la página debería ganar, hasta 200 caracteres. Sin ella, Hi, Moose deduce una a partir del borrador y la señala como deducida. |
| contentType | no | El tipo de página, cuando lo conoces: `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` u `other`. Sin él, Hi, Moose detecta el tipo a partir del borrador. |
| metaDescription | no | La meta descripción escrita para la página, hasta 1.000 caracteres. Se comprueba frente al borrador. |
| title | no | El título, cuando no es el primer encabezado del borrador |
| outline | no | Solo para un borrador enviado por partes: la lista completa de sus encabezados |

Hi, Moose primero determina qué tipo de página es el borrador y qué quiere su lector, y después lo revisa como ese tipo de página. Una página de producto, de destino o de soluciones se revisa como una página de ventas: nunca se le pide añadir preguntas frecuentes, un cuadro de resumen ni más contexto. El resultado nombra el tipo de contenido, si se indicó o se detectó, y lo segura que es la detección. Cuando la detección no es segura, pasa `contentType` y vuelve a pedirlo.

Pasa `contentType` siempre que tu flujo de trabajo ya lo conozca. Estos son los valores:

| contentType | Úsalo para |
|---|---|
| `blog-post` | Un artículo, una guía o un texto explicativo. Un artículo que compara dos enfoques o tecnologías sigue siendo una entrada de blog. |
| `glossary-post` | Una página cuya función es definir un término |
| `comparison-page` | Una página de ventas que compara tu producto con competidores nombrados |
| `product-page` | Una página sobre un producto o una función de un producto |
| `landing-page` | Una página de campaña, registro, descarga o evento construida en torno a una sola llamada a la acción |
| `solutions-page` | Una página de caso de uso o de sector |
| `documentation` | Documentación de producto, un tutorial o una guía de configuración |
| `case-study` | Una historia de cliente |
| `other` | Cualquier otra cosa, como una nota de prensa |

Comprueba cinco cosas:

- si el borrador da al lector de la consulta objetivo lo que venía a buscar
- si las respuestas son fáciles de encontrar y siguen siendo correctas cuando se citan por separado
- si las afirmaciones importantes están respaldadas
- el título, los encabezados, el texto de los enlaces y la meta descripción cuando se pasa una
- pasajes que no dicen nada concreto o repiten un punto anterior

Usa el Brand Truth, la voz de marca y las guías de marca del proyecto cuando están guardados.

Solo se devuelven los hallazgos en los que un editor cuidadoso insistiría. Un borrador que no necesita nada no devuelve hallazgos, y ese es un resultado normal. Antes de devolver un hallazgo, Hi, Moose comprueba que el pasaje citado está en el borrador palabra por palabra, que el texto propuesto no añade ningún número ni enlace que el borrador no contenga y, en una segunda lectura del borrador completo, que el problema es real y que la corrección no cambia lo que dice el borrador. Un hallazgo que no supera alguna de estas comprobaciones se descarta.

Todos los hallazgos tienen los mismos campos, así que un agente puede aplicarlos sin preguntar a nadie:

| Campo | Significado |
|---|---|
| id | `F1`, `F2` y así sucesivamente, el más importante primero |
| severity | `must_fix` o `should_fix` |
| area | A cuál de las cinco comprobaciones pertenece: `intent`, `answer`, `evidence`, `basics` o `writing` |
| section | El encabezado bajo el que está el pasaje, o `Title`, `Opening` o `Meta description` |
| currentText | El pasaje exacto, tal como está en el borrador. Vacío cuando el hallazgo trata de algo que falta. |
| occurrences | Cuántas veces aparece ese pasaje en el borrador. Por encima de 1, usa `section` para encontrar el correcto. |
| issue | Qué falla y qué le cuesta al lector |
| action | `replace`, `delete`, `insert` o `add_information` |
| newText | El texto que hay que poner, para `replace` e `insert` |
| informationNeeded | Para `add_information`: qué falta exactamente y dónde va, por ejemplo la fuente de una cifra |

Hi, Moose nunca inventa una fuente, una cifra ni un ejemplo para cerrar un hallazgo. Tampoco empeora nunca un borrador: una afirmación sin fuente se señala, nunca se elimina ni se suaviza. Cuando la información que falta no se encuentra, el pasaje se queda exactamente como lo escribió el autor.

Es una revisión, no una reescritura: recibes hallazgos, nunca un borrador corregido. No hay puntuación, ni búsqueda en vivo, ni investigación de competidores. Usa `run_aeo_audit` para eso. La revisión no se guarda en la Library.

#### Para flujos de trabajo con agentes

El resultado llega dos veces: como texto legible y como JSON estructurado con un esquema de salida publicado, de modo que un agente o un script pueden confiar en los nombres de los campos. El esquema forma parte de la lista de herramientas en `https://mcp.himoose.com/tools.json`.

Además de `findings`, el resultado estructurado lleva:

| Campo | Significado |
|---|---|
| schemaVersion | La versión de la forma del resultado. Dentro de una misma versión solo se añaden campos, nunca se eliminan ni se renombran. |
| contentType | El tipo de página con el que se revisó el borrador |
| contentTypeSource | `given` cuando lo pasaste tú, `detected` cuando lo determinó Hi, Moose |
| contentTypeConfidence | `high`, `medium` o `low`, para un tipo detectado. Con `low`, pasa `contentType` y vuelve a pedirlo. |
| searchIntent | Qué quiere el lector: `informational`, `how-to`, `comparison`, `commercial`, `transactional` o `navigational` |
| targetQuery, targetQueryInferred | La consulta frente a la que se revisó el borrador, y si Hi, Moose la dedujo |
| summary | Dos frases: qué hace bien el borrador y qué necesita más corrección |
| findingCount, mustFixCount | Cuántos hallazgos se devolvieron y cuántos de ellos son `must_fix` |
| received | Lo que llegó: palabras, encabezados, primer y último encabezado |
| brandContextUsed | Cuáles de Brand Truth, voz de marca y guías de marca usó la revisión |
| checks | Cuántos hallazgos candidatos hubo y cuántos se descartaron antes del resultado |

Un hallazgo tiene este aspecto:

```json
{
  "id": "F1",
  "severity": "must_fix",
  "area": "evidence",
  "section": "How fast is the fix?",
  "currentText": "Acme Scan finds the issue and, according to studies, teams fix it 80% faster.",
  "occurrences": 1,
  "issue": "The 80% figure has no source, baseline or method, so a reader cannot check it.",
  "action": "add_information",
  "newText": null,
  "informationNeeded": "The source of the 80% figure, what it was compared with and how it was measured. Add it right after this sentence."
}
```

Para aplicar los hallazgos a un borrador:

1. Compara los recuentos de `received` con el borrador que enviaste. Si no coinciden, parte del borrador no llegó: envíalo de nuevo antes de cambiar nada.
2. Toma los hallazgos en orden. Busca `currentText` en el borrador. Es el texto del propio borrador tal como lo ve un lector, así que no incluye la barra invertida que Google Docs pone delante de caracteres como `_` o `#`.
3. Haz lo que dice `action`:
    - `replace`: pon `newText` en lugar de `currentText`.
    - `delete`: elimina `currentText`.
    - `insert`: añade `newText` justo después de `currentText`, o en la sección indicada en `section` cuando `currentText` está vacío.
    - `add_information`: busca en las fuentes que tienes lo que indica `informationNeeded` y añádelo donde dice. Cuando no se encuentra, deja el pasaje exactamente como está e informa del hallazgo como abierto, para que una persona pueda decidir. Nunca elimines ni suavices la afirmación.
4. No cambies nada que los hallazgos no nombren, y nunca inventes una fuente, una cifra ni un ejemplo.

Una lista `findings` vacía significa que el borrador no necesita nada en estas comprobaciones. Déjalo como está.

Una revisión de borrador se ejecuta en el dispositivo anfitrión. En los planes gestionados se ejecuta en la nube de Hi, Moose cuando ningún dispositivo anfitrión está en línea. Una revisión en la nube usa el Brand Truth y la voz de marca guardados para el proyecto, y no las guías de marca, que se quedan en el dispositivo anfitrión. El resultado indica cuáles de los tres usó.

El resultado empieza con una línea «Received»: el número de palabras y el primer y el último encabezado de lo que llegó. Compárala con tu borrador para confirmar que la app lo envió entero. Un borrador que supera el límite de tamaño se rechaza, nunca se corta. La app lo envía entonces por partes.

Las marcas que dejan Google Docs o Word, como una barra invertida delante de algunos caracteres o una primera fila vacía en una tabla, se ignoran.

Pide: «Revisa este borrador antes de que lo publique: ...» o «Revisa mi documento de Google "Guía de SBOM" para la consulta "herramientas de generación de SBOM"» o «Revisa este borrador de página de producto y aplica las correcciones: ...».

### technical_page_check

Comprueba la parte técnica de una página: si los rastreadores de búsqueda y de IA pueden obtenerla, si se puede indexar y qué falla en su HTML. Funciona con una página publicada y con una página de vista previa o de pruebas antes del lanzamiento. La página no tiene que pertenecer al sitio del proyecto.

| Entrada | Obligatoria | Significado |
|---|---|---|
| url | sí | La dirección completa de la única página que se comprueba, empezando por `https://`. Hasta 2.000 caracteres. |
| oldUrl | no | La página existente a la que sustituye esta página, por ejemplo la página publicada a la que sustituirá una página de vista previa rediseñada. El resultado compara entonces también las dos páginas. |

Las comprobaciones de la página son reglas fijas en las que no interviene ningún modelo, así que la misma página da el mismo resultado. Una página en la que no falla nada no devuelve hallazgos, y ese es un resultado normal.

El resultado empieza con dos respuestas:

- **¿Pueden los rastreadores obtener la página?** Una fila para cada uno: Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot y Perplexity-User. Cada fila sale de las reglas de `robots.txt` para ese rastreador y de una solicitud de la página que lleva su nombre.
- **¿Se puede indexar la página?** Sí o no, con el motivo exacto: el código de estado, una etiqueta o cabecera `noindex`, `robots.txt` o una URL canónica que apunta a otra página.

Una página de vista previa que está bloqueada para la búsqueda se indica como no indexable, porque eso es lo que ve un rastreador. Deja ese hallazgo de lado cuando el bloqueo sea a propósito.

Después comprueba:

- las redirecciones y el tiempo de respuesta
- la URL canónica y el sitemap
- lo que solo existe después de que se ejecute JavaScript (texto, encabezados, enlaces, título, URL canónica, datos estructurados), comparando el HTML que envía el servidor con la página cargada en un navegador
- el título, la meta descripción, las etiquetas para compartir, la etiqueta de idioma y la etiqueta viewport
- el número de H1, el orden de los encabezados, los datos estructurados que no se pueden analizar y el texto de relleno
- imágenes: un atributo alt que falta, el tamaño del archivo, un archivo mucho más grande que el tamaño al que se muestra, anchura y altura que faltan, una imagen de la parte superior configurada para cargarse tarde e imágenes que no se cargan
- enlaces: rotos, que redirigen, escritos con una dirección de vista previa, sin texto o que solo funcionan con JavaScript
- el peso de la página para los sistemas de IA que la obtienen: tokens en el HTML sin procesar, tokens tras la conversión a texto y tokens antes de que empiece el contenido principal

Todos los hallazgos tienen los mismos campos:

| Campo | Significado |
|---|---|
| id | La regla que lo detectó, por ejemplo `h1_multiple` |
| severity | `problem` o `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` u `old_page` |
| issue | Qué falla |
| where | El elemento, la URL o el valor exactos |
| why | Qué cuesta el problema |
| next | El paso que hay que dar |
| examples | Más lugares donde aparece el mismo problema |

El resultado también indica qué se comprobó, qué no se pudo comprobar y por qué, y los datos de la página: título, meta descripción, URL canónica, H1, número de palabras, tiempo de respuesta, redirecciones, si el sitio tiene un archivo `llms.txt` y los tipos de datos estructurados encontrados. Llega como texto legible y como JSON estructurado con un esquema de salida publicado, que forma parte de la lista de herramientas en `https://mcp.himoose.com/tools.json`.

#### Comparación con la página a la que sustituye

Con `oldUrl`, el resultado también indica lo que la página antigua tiene y la página nueva ha perdido: título, meta descripción, H1, encabezados de sección, longitud del texto, enlaces internos, datos estructurados y URL canónica, y si la ruta cambió y necesita una redirección.

Cuando la comprobación se ejecuta en un dispositivo anfitrión, también dice lo que la página antigua obtiene hoy, en los últimos 90 días:

- sus clics, impresiones y posición media en Google, y las búsquedas que conviene proteger, cuando Search Console está conectado para el proyecto
- cuántas respuestas de IA guardadas la citan, y para qué prompts, cuando el proyecto tiene resultados de visibilidad guardados

Conviene proteger una búsqueda con 10 clics o más, o con una posición media entre las 10 primeras y 100 impresiones o más. Conviene proteger un prompt cuando la página antigua se citó en 3 o más de sus respuestas guardadas y en al menos el 10 % de ellas.

Después, un modelo compara las dos páginas y avisa solo donde la página nueva ya no responde a una de esas búsquedas o prompts, sea cual sea la redacción. Una segunda pasada del modelo comprueba cada aviso con las dos páginas. Las cifras de un aviso salen de los datos, nunca del modelo. Estos avisos tienen el área `old_page` y un id que termina en `_at_risk`. Que no haya avisos es un resultado normal.

Esta parte usa el [modelo para tareas de redacción](../hi-moose-mcp.md#modelo-para-tareas-de-redaccion) y cuenta para el uso de modelos de tu plan. En un plan gestionado gratuito solo se ejecuta cuando hay un modelo local cargado en el dispositivo anfitrión. Una comprobación que se ejecuta en la nube omite esta parte y lo indica en el resultado.

#### Dónde se ejecuta y sus límites

Una comprobación técnica de página se ejecuta en el dispositivo anfitrión. Cuando el proyecto no tiene dispositivo anfitrión o el anfitrión no está en línea, se ejecuta en la nube de Hi, Moose. Esto se aplica a todos los planes: gratuitos, de pago y BYOK. Una ejecución en la nube omite dos comprobaciones de imágenes que necesitan la app de escritorio (un archivo mucho más grande que el tamaño al que se muestra y una imagen de la parte superior configurada para cargarse tarde) y la comparación con lo que obtiene la página antigua. El resultado nombra cada comprobación que se omitió.

Las ejecuciones en la nube tienen un límite para cada cuenta: 5 por minuto, y 20 al día en el plan gratuito o 200 al día en los planes de pago. Las ejecuciones en un dispositivo anfitrión no se cuentan. Una ejecución envía como máximo 1.000 solicitudes de imágenes y enlaces, y como máximo 300 a un mismo sitio.

Las solicitudes llevan el nombre de cada rastreador, pero salen de Hi, Moose: del dispositivo anfitrión, o de la nube cuando ningún dispositivo anfitrión está en línea. Por eso la comprobación no ve una regla del sitio que permite o bloquea a un rastreador por su dirección de red. Una dirección que contiene un nombre de usuario o una contraseña se rechaza. Una página protegida con contraseña se indica como tal, y las demás comprobaciones describen entonces el formulario de contraseña.

La herramienta comprueba una página por llamada. No juzga la redacción, no puntúa la página ni ejecuta búsquedas en vivo. Usa `review_draft` para el texto y `run_aeo_audit` para la auditoría de contenido con puntuación. El resultado no se guarda en la Library.

Pide: «Ejecuta una comprobación técnica de página en https://preview.acme.example/pricing» o «Comprueba https://preview.acme.example/pricing frente a la página a la que sustituye, https://acme.example/pricing».

### run_aeo_audit

Ejecuta una auditoría de optimización para motores de respuesta sobre un contenido: una puntuación sobre 100, puntuaciones por categoría (estructura, extractabilidad, potencial de cita, señales de confianza, frescura, preparación para responder y más), los problemas encontrados y cambios concretos con texto propuesto.

| Entrada | Obligatoria | Significado |
|---|---|---|
| url | una de las tres | Una página publicada. Es la mejor opción, porque las comprobaciones técnicas como el acceso de rastreadores de IA y las fechas de la página solo se ejecutan sobre una página publicada. |
| draftId | una de las tres | Un borrador guardado |
| content | una de las tres | El contenido como texto, para una página que aún no está publicada. Hasta 50.000 caracteres. |
| targetQuery | no | La pregunta o el prompt de búsqueda que el contenido debería ganar, hasta 200 caracteres. Sin él, Hi, Moose deduce uno. |

En las cuentas de pago se incluye evidencia de búsqueda en vivo.

Pide: «Audita https://acme.example/guides/sbom para la consulta "SBOM generation tools"».

### find_internal_links

Planifica enlaces internos para un contenido usando el rastreo de tu propio sitio. Devuelve dos listas: páginas a las que este contenido debería enlazar, cada una con el texto de anclaje que usar, y páginas existentes que deberían añadir un enlace hacia este contenido, cada una con el texto de anclaje que usar en esa página. Las páginas ya enlazadas en cualquiera de los dos sentidos quedan fuera.

| Entrada | Obligatoria | Significado |
|---|---|---|
| url | una de las tres | Una página de tu sitio, publicada |
| draftId | una de las tres | Un borrador guardado |
| content | una de las tres | El contenido como texto, hasta 50.000 caracteres |
| title | no | El título, cuando se pasa el contenido como texto |

Los resultados cubren las páginas rastreadas hasta ahora e indican la fecha del rastreo. Las páginas publicadas desde el último rastreo no se incluyen.

Pide: «Planifica enlaces internos para el borrador de la guía de SBOM».

## Visibilidad en la búsqueda con IA

### visibility_check_topic

Responde a «¿aparecemos en la búsqueda con IA para X?» a partir de los resultados de visibilidad que Hi, Moose tiene guardados. Pasa la pregunta con tus propias palabras; Hi, Moose la relaciona con los prompts seguidos, en cualquier idioma.

| Entrada | Obligatoria | Significado |
|---|---|---|
| question | sí | El tema o la pregunta, hasta 400 caracteres |
| lookbackDays | no | Cuántos días de resultados guardados leer. Por defecto 90. |
| engine | no | Solo este motor, por nombre, como «ChatGPT» |

Devuelve, por motor, si la marca fue mencionada o citada en la última ejecución y en una anterior, las tasas de mención y de cita en el periodo, un breve extracto de la última respuesta en la que apareció la marca, los prompts relacionados y otras marcas vistas. Cada extracto lleva un id de respuesta para la siguiente herramienta. Los resultados cubren solo los prompts seguidos en los motores seguidos, nunca toda la búsqueda con IA. Lee resultados guardados y nunca lanza comprobaciones nuevas.

Pide: «¿Aparecemos en la búsqueda con IA para generación de SBOM?».

### visibility_get_answer

Obtiene una respuesta guardada por su id de respuesta: el prompt, el motor, la fecha, si la marca fue mencionada o citada, las fuentes que listó el motor, las notas del evaluador y el texto completo de la respuesta. El texto es lo que escribió el motor en ese momento.

Pide: «Muéstrame la respuesta completa de ChatGPT de ese resultado».

### visibility_list_opportunities

Devuelve la cola de trabajo priorizada que Hi, Moose construye a partir de los resultados de visibilidad guardados, las mismas filas que la pestaña Oportunidades. Cada fila nombra la brecha exacta, el siguiente paso en una frase, la prioridad con sus motivos, con qué constancia se mantuvo la brecha entre ejecuciones, el esfuerzo, el estado que puso el equipo y un id de oportunidad.

| Entrada | Obligatoria | Significado |
|---|---|---|
| lookbackDays | no | Días de resultados guardados que leer. Por defecto 7, igual que la pestaña Oportunidades. Como máximo 90. |
| limit | no | Filas que devolver, las mejores primero. Por defecto 10, como máximo 25. |
| action | no | Solo un tipo de fila: `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` o `investigate-change` |
| priority | no | `high`, `medium` o `low` |
| includeClosed | no | Devolver también las filas marcadas como hechas, descartadas o pospuestas. Por defecto false. |
| opportunityId | no | Un id de un resultado anterior. Devuelve la evidencia completa de esa fila en lugar de la lista. |

Los cinco tipos de fila: **create-coverage** (ninguna página tuya responde a un prompt que ganan los competidores), **improve-page** (una página tuya está citada o es la más cercana pero la marca queda fuera o por detrás), **earn-inclusion** (una página de terceros que citan los motores nombra a competidores pero no a ti), **correct-description** (las respuestas repiten una afirmación sobre la marca que hay que comprobar) e **investigate-change** (la marca se nombraba o citaba antes y ya no).

Pide: «¿En qué deberíamos trabajar para la búsqueda con IA esta semana?» y después «Muéstrame la evidencia de la primera».

### get_gap_analysis

Compara la visibilidad de tu marca en la búsqueda con IA con la de un competidor seguido durante un periodo, a partir de las respuestas que Hi, Moose tiene guardadas. Es el mismo informe que el botón Análisis de brechas de la fila de un competidor en Visibilidad, Competencia. Lee resultados guardados y nunca lanza comprobaciones nuevas.

| Entrada | Obligatoria | Significado |
|---|---|---|
| competitor | sí | El nombre o el dominio del competidor. Debe ser uno de los competidores seguidos del proyecto. |
| period | no | Una fecha de inicio y una de fin, `from` y `to`, como YYYY-MM-DD. Por defecto, los últimos 7 días, el periodo con el que se abre la pantalla Visibilidad. |
| project | no | Opcional cuando tu cuenta tiene un solo proyecto. |

Devuelve la cuota de voz de las dos marcas, con qué frecuencia se nombra a cada una en las respuestas, la cuota de menciones y la cuota de citas, la cuota de voz por motor, los temas en los que se nombra más al competidor, las fuentes citadas en las respuestas que nombran al competidor y no a ti, y una lista priorizada de acciones. Cada acción tiene una prioridad, la acción, el motivo con su evidencia, un tipo (crear una página, mejorar una página, conseguir menciones o proteger), el tema, los motores y las fuentes. Son las mismas columnas que la exportación a Excel y CSV de la app. Cuando Hi, Moose tiene una herramienta para ese trabajo, la acción también la nombra: un brief de contenido para una página nueva, una actualización de contenido para una página que hay que rehacer, o preguntas frecuentes o puntos clave para añadir a una página. El resultado termina con un enlace que abre el informe en Hi, Moose.

Si el competidor no está entre los seguidos, no se genera ningún informe. La herramienta devuelve los competidores seguidos para que la app pueda preguntarte a cuál te referías. El informe forma parte de los planes de pago, incluidos los planes de pago en los que aportas tu propia clave de OpenRouter. En un plan gratuito no se genera ningún informe y la herramienta lo indica, con un enlace a los planes.

Pide: «¿Cómo estamos frente a Globex en la búsqueda con IA?».

## Datos de visibilidad para informes y paneles

Tres herramientas devuelven los datos de visibilidad guardados como JSON estructurado con un esquema de salida publicado, de modo que un Skill, un script o un panel pueden confiar en los nombres de los campos. Aceptan los mismos filtros que la pantalla Visibilidad de Hi, Moose. Cada cifra cubre los prompts seguidos en los motores seguidos los días en que hubo ejecuciones, nunca toda la búsqueda con IA.

### visibility_list_tracked

Lista lo que sigue el proyecto y los valores exactos que las otras dos herramientas aceptan como filtros: cada prompt seguido con su id, temas, motores y si es de marca o no; los temas y motores con el número de prompts; los competidores seguidos; el nombre de la marca, los alias y los dominios propios; la programación de ejecuciones; y el periodo de respuestas guardadas (primer y último día, respuestas guardadas, motores y temas vistos). La app llama a esta herramienta primero cuando nombras un tema, motor, prompt, página o competidor.

Pide: «¿Qué seguimos en la búsqueda con IA para Acme?»

### visibility_get_summary

Devuelve las cifras que hay detrás del panel de Visibilidad para un rango de fechas.

| Entrada | Obligatoria | Significado |
|---|---|---|
| from, to | no | El periodo como AAAA-MM-DD. Por defecto, los últimos 30 días. Como máximo 400 días. |
| lookbackDays | no | Longitud del periodo cuando no se indica from. Por defecto 30. |
| topics, engines, prompts | no | Solo estos temas, motores o prompts, con los valores exactos de `visibility_list_tracked`. Un nombre de motor simple como «ChatGPT» también incluye su variante local-fetch. |
| promptType | no | `branded` (el prompt nombra la marca, un alias o un dominio propio) o `non-branded` |
| pages | no | Solo los prompts cuyas respuestas citaron una de estas páginas, y después todos los motores de esos prompts. Acepta URL de página o dominios sin ruta como `example.com`, de tu sitio o de cualquier otro |
| sentiment | no | `positive`, `mixed`, `neutral` o `negative`. Se aplica a las respuestas donde se mencionó la marca. |
| narrative | no | `aligned`, `partial` o `drifted`, el veredicto narrativo frente al Brand Truth Profile |
| featureParity | no | `accurate`, `needs-review`, `inaccurate` o `not-applicable` |
| mentioned, cited | no | true o false, para quedarte solo con las respuestas que mencionan o citan la marca, o solo con las que no |
| competitor | no | Solo las respuestas que mencionan a este competidor, por nombre |
| citationsList | no | Para el bloque `citations`: `both` (por defecto), `domains` o `pages`. Pide una sola lista para que quepan más filas en un resultado |
| citationsLimit | no | Para el bloque `citations`: cuántas filas de cada lista devolver por llamada, las más citadas primero. Por defecto 50, hasta 150 |
| citationsOffset | no | Para el bloque `citations`: omite esta cantidad de dominios y páginas, para recorrer las listas completas. Usa el `nextOffset` de la llamada anterior |
| minCitations | no | Para el bloque `citations`: solo dominios y páginas citados al menos esta cantidad de veces en el periodo |
| citedDomains | no | Para el bloque `citations`: recuentos exactos solo de estos dominios y de sus páginas, por pocas veces que se hayan citado |
| mergeEngineVariants | no | Para el bloque `citations`: cuenta la variante de obtención local de un motor bajo el nombre simple del motor en los recuentos por motor. Por defecto true |
| sections | no | Qué bloques devolver: `totals` (siempre), `engines`, `topics`, `prompts`, `trend` (por día), `competitors` (cuota de voz, por motor y tema, páginas desde las que se cita a los competidores, prompts que ganan los competidores), `citations` (páginas y dominios que citan los motores, con las páginas propias marcadas), `mentions` (cada marca nombrada, con posición y sentimiento). Por defecto totals, engines y topics. |
| compare | no | true devuelve también los totales del periodo de la misma longitud inmediatamente anterior |
| compareFrom, compareTo | no | Un periodo de comparación personalizado |

Cada bloque lleva el número de respuestas, cuántas no estuvieron disponibles, los recuentos de menciones y citas, las tasas de mención y de cita, la posición media de la marca y los recuentos de sentimiento, narrativa y paridad de funciones. Las tasas son fracciones de las respuestas; las respuestas no disponibles quedan fuera de ellas.

Pide: «Dame el resumen de visibilidad de septiembre comparado con agosto, por motor y tema.» o «Cuota de voz frente a los competidores para el tema SBOM, últimos 90 días.»

### visibility_list_results

Lista las respuestas guardadas, una fila por prompt, motor y ejecución, de la más reciente a la más antigua, con los mismos filtros que el resumen.

| Entrada | Obligatoria | Significado |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | no | Los mismos filtros que `visibility_get_summary` |
| fields | no | `compact` (por defecto) o `full`. Full añade las razones del evaluador, las fuentes que listó el motor, cada marca nombrada con su posición y sentimiento, y un breve extracto de la respuesta. |
| sort | no | `newest` (por defecto) u `oldest` |
| pageSize | no | Filas por página. Por defecto 50, como máximo 200. |
| cursor | no | El `nextCursor` de la página anterior, con los mismos filtros |

Cada fila lleva el id de la respuesta, la fecha, el id de la ejecución, el motor, el tema, el prompt, si es de marca o no, si la marca fue mencionada y citada, su posición, la página citada, los veredictos de sentimiento, narrativa y paridad de funciones, y los competidores mencionados y citados. El id de la respuesta funciona con `visibility_get_answer` para obtener el texto completo.

Pide: «Lista todas las respuestas de las últimas dos semanas en las que se nombró a un competidor y a nosotros no, en una tabla.» o «Exporta los resultados de Perplexity de octubre a una hoja de cálculo.»

El esquema de salida de cada herramienta forma parte de la lista de herramientas que el servidor publica en `https://mcp.himoose.com/tools.json`, así que puedes entregárselo al asistente que escriba tu Skill o script.

## Google Search Console

Dos herramientas leen los datos de rendimiento en la Búsqueda de Google de la propiedad de Search Console conectada al proyecto en Hi, Moose. Search Console debe estar conectado en el dispositivo host del proyecto, en Hi, Moose en **Conexiones**. Consulta [Google Search Console](../google-search-console.md) para ver cómo conectarlo. El dispositivo host pide los datos a Google en cada petición, así que las cifras están al día. El resultado viaja por el registro de trabajo como el resultado de cualquier otra herramienta, tal como se describe en la [página de seguridad](security.md). No se cambia nada en Search Console. Cualquier persona del equipo que pueda usar Hi, Moose MCP para el proyecto puede leer estos datos.

Son cifras de la Búsqueda de Google, no de la búsqueda con IA, así que mantenlas separadas de las cifras de visibilidad. Las dos herramientas devuelven JSON estructurado con un esquema de salida publicado.

### search_console_get_status

Indica si Search Console está conectado para el proyecto en su dispositivo host. Recibe el proyecto y nada más.

Cuando Search Console está conectado, devuelve la propiedad, la fecha de hoy, el primer día con datos (unos 16 meses atrás), el último día cuyas cifras son definitivas y las dimensiones, los tipos de búsqueda, los operadores de filtro y los campos de ordenación permitidos. Cuando no está conectado, indica qué hacer en Hi, Moose para conectarlo. No le pide nada a Google.

Pide: «¿Está conectado Search Console para Acme?».

### search_console_query

Ejecuta una consulta de rendimiento de búsqueda. Recibe los mismos campos que la API Search Analytics de Google, más tres añadidos que se ejecutan en el dispositivo host: comparación, ordenación y fusión de las URL que solo se diferencian por una parte `#`.

| Entrada | Obligatoria | Significado |
|---|---|---|
| startDate, endDate | sí | El periodo como YYYY-MM-DD |
| dimensions | no | Cómo agrupar las filas: `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Omítelo para obtener solo los totales. `date` da una tendencia diaria. |
| searchType | no | `web` (por defecto), `image`, `video`, `news`, `discover` o `googleNews` |
| dimensionFilterGroups | no | Filtros con la forma de Google: cada filtro tiene una dimensión, un operador (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) y una expresión de hasta 4.096 caracteres. Deben cumplirse todos los filtros. Las expresiones regulares usan la sintaxis RE2. |
| aggregationType | no | `auto` (por defecto), `byPage` o `byProperty` |
| dataState | no | `final` (por defecto) o `all`, que incluye los días recientes cuyas cifras aún cambian |
| rowLimit | no | Filas que devolver. Por defecto 100, hasta 25.000. Un resultado admite unos 850 KB; cuando las filas no caben se cortan y `nextStartRow` indica dónde continuar. |
| startRow | no | Filas que omitir, para paginar |
| compare | no | true compara con el periodo de la misma longitud inmediatamente anterior |
| compareStartDate, compareEndDate | no | Un periodo de comparación personalizado |
| sortBy | no | `clicks` (por defecto), `impressions`, `ctr`, `position` y, con una comparación, `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | no | `desc` (de mayor a menor, por defecto) o `asc`. Por defecto `asc` para position. |
| mergePageFragments | no | true suma filas como /page#section a /page. Necesita la dimensión page. |

Devuelve las filas, cada una con sus claves (un valor por dimensión), clics, impresiones, CTR como fracción (0.042 es 4,2 %) y posición media (cuanto más baja, mejor). Con una comparación, cada fila lleva también las cifras anteriores, el cambio y si apareció en los dos periodos o solo en uno, de modo que una consulta que desapareció sigue en la lista. El resultado lleva además los totales de Google para todo el periodo y los filtros, los totales de la comparación y su cambio, cuántas filas se leyeron, un `nextStartRow` para paginar y notas sobre cualquier límite que afecte al resultado.

Conviene saber:

- Google deja fuera de las filas las consultas poco frecuentes para proteger a quienes buscan, así que las filas suman menos que los totales. Usa los totales para las cifras generales.
- Las cifras de un día pasan a ser definitivas unos tres días después.
- Search Console conserva unos 16 meses de datos.
- La ordenación, la comparación y la fusión leen las primeras 25.000 filas que Google devuelve para cada periodo, que Google ordena de más a menos clics. El resultado indica cuándo Google tenía más filas y el máximo de clics que puede tener una fila no leída.
- Una comparación no se puede combinar con la dimensión `date`.
- Cuando las filas se agrupan o se filtran por página, Google cuenta por separado cada página mostrada en una búsqueda, así que los totales son más altos que los de toda la propiedad.
- Los valores de país son códigos de tres letras como `usa`. Los valores de dispositivo son `DESKTOP`, `MOBILE` y `TABLET`.

Pide: «¿Cuáles fueron nuestras 20 consultas principales en Google el mes pasado para Acme?» o «¿Qué consultas perdieron más clics en los últimos 28 días frente a los 28 días anteriores?».

El esquema de salida de las dos herramientas forma parte de la lista de herramientas que el servidor publica en `https://mcp.himoose.com/tools.json`.

## Audio

### create_audio

Crea un episodio «escucha este artículo»: una conversación hablada a dos voces sobre el contenido, generada como MP3 y alojada por Hi, Moose, más el fragmento HTML del reproductor insertable.

| Entrada | Obligatoria | Significado |
|---|---|---|
| url | una de las tres | Una página publicada |
| draftId | una de las tres | Un borrador guardado |
| content y title | una de las tres | El artículo como texto, de 1.200 a 200.000 caracteres, con su título |
| length | no | `short` (unos 4 minutos), `standard` o `deep`. Por defecto short. |
| hostVoice, guestVoice | no | Dos voces distintas. Por defecto Sulafat y Fenrir. |
| language | no | Idioma de la narración. Por defecto: el idioma del contenido. |
| focus | no | En qué debe centrarse la conversación, hasta 500 caracteres |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | no | El aspecto del reproductor, ver más abajo |

La [página de ajustes de audio](https://himoose.com/hi-moose-mcp/audio/) te permite escuchar todas las voces, elegir la duración, el idioma y el aspecto del reproductor, y copiar una línea de ajustes para pegar en el chat. Mientras se genera el episodio, el dispositivo anfitrión no trabaja en nada más. Si el resultado dice que el episodio aún se está generando, la siguiente herramienta lo recoge unos minutos después.

Pide: «Convierte https://acme.example/guides/sbom en audio, corto, con Zephyr y Charon».

### get_audio_embed

Devuelve el fragmento del reproductor de un episodio existente, con un aspecto nuevo cuando se pasan campos del reproductor. El audio no se vuelve a generar. También es la forma de recoger un episodio que aún se estaba generando.

| Entrada | Obligatoria | Significado |
|---|---|---|
| audioId | sí | El id del episodio |
| theme | no | `dark`, `light` o `auto`. Por defecto dark. |
| layout | no | `full` o `compact`. Por defecto full. |
| color | no | Color de acento en hexadecimal, por ejemplo `#5688b0` |
| showTitle, customTitle | no | Mostrar una línea de título, o poner el tuyo |
| showTranscript | no | Mostrar el botón de transcripción. Por defecto true. |
| hideAttribution | no | Ocultar la línea «Audio by Hi, Moose». Solo en planes de pago. |

Pide: «Dame el reproductor compacto claro de ese episodio».

## Qué no pueden hacer las herramientas

No pueden cambiar ajustes ni miembros del equipo, cambiar lo que Hi, Moose sigue, iniciar ejecuciones de visibilidad, cambiar nada en Google Search Console ni eliminar nada. Para paneles y automatización, usa la [Hi, Moose API](../developer-api.md).
