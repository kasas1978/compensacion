# Compensación económica FAS (compensacion.appsfas.com)

PWA estática en GitHub Pages: se publica sola al subir a `main`. Basada en la guía INVIED y la OM 51/2023. No es oficial.

## Instrucciones del propietario
- Responde siempre en castellano, con explicaciones sencillas.
- No publiques (push a `main`) sin su confirmación expresa. Antes di repositorio y rama.
- No decidas por tu cuenta: si hay que elegir, pregúntale.
- No borres ni cambies `CNAME`.

## En cada versión nueva
1. Subir `const VERSION='1.x'` en index.html y `const C='compensacion-vN'` en `sw.js`.
2. Añadir la versión al principio de `const NOV=[["1.x",[...]],...]`.
3. Probar y pedir confirmación antes de publicar.

## Buzón «Pregúntanos» (04/12/2026, versión 1.7; botón aparte desde la 1.8)
Botón flotante «💬 Pregúntanos» encima del asistente «💬 Pregunta» (`#chb`). Además, tras cada respuesta del asistente sale
«¿No es lo que buscabas? Pregúntanos» (`.chbz`), que cierra el asistente y abre el buzón con la última pregunta (`cLastQ`).
Bloque del buzón al final de index.html (clases `bzaj-`, `window.abrirBuzon(texto)`). Envía por fetch no-cors al formulario de Google
común a las apps (cuenta de Gmail aparte del propietario):
`https://docs.google.com/forms/d/e/1FAIpQLSc4XzfWEud9PoLEq25ov28etiHOUCStXFGeSAMMOui0YPuqNQ/formResponse`
con `entry.372053091` = «Compensación económica FAS», `entry.2126165734` = pregunta, `entry.192458388` = correo opcional.
Cola de reenvío (versión 1.24): si no hay conexión o falla el envío, la pregunta se guarda en `localStorage` (`bzajCola`, máximo 20) y se envía sola al volver la conexión.

## Autocompletado de localidades (versión 1.26)
Los campos `o`, `d`, `c1` y `c2` (origen, destino y comparador) tienen una lista propia (`.sug`, bloque tras `$("o").oninput=ck`) que ignora tildes y pone primero las localidades que empiezan por lo escrito; se maneja con teclado (flechas, Intro, Esc) y con un toque. Ya no usan el `<datalist id="dl">` del navegador (se les quitó `list="dl"`). El campo `loc` de la calculadora conserva su lista aparte.

## Accesibilidad (versión 1.27)
Texto oscuro (`#1b1330`) sobre naranja y sobre el morado del índice; el rojo de «Desestimado» es `#f87171`. Revisado con axe-core (WCAG A/AA) en todas las pestañas: sin infracciones. Conviene repetirlo al cambiar colores.

## Asistente «💬 Pregunta» (búsqueda local, sin IA; revisado en la versión 1.22, 07/12/2026)
- Busca en las preguntas frecuentes (`FI`, `FO`) y en las tarjetas de las pestañas req, tra, pad, esp y del glosario (nor). Función `cAnswer(q)`.
- `const CINT=[[/expresión/,"Título exacto"],...]`, justo antes de `cAnswer`, es una lista de expresiones típicas («cuánto cobra», «cómo se pide», «IBAN», «comisión de servicio»…). Se comprueban en orden y la primera que encaja pone esa respuesta arriba. El título tiene que coincidir exactamente con el de la pregunta frecuente o tarjeta. Las preguntas «¿Qué es…?» van directas al glosario, y las que nombran localidades no usan `CINT`.
- Desde la 1.25 la puntuación la hace MiniSearch (`lib/minisearch.min.js`, v7.2.0, MIT, servido desde la propia web y en la caché de `sw.js`): índice `MS` creado en `cIndex()`, búsqueda en `cMS(qt)` (título con peso 4, prefijos desde 4 letras, tolerancia a faltas desde 5). Si la librería no carga, `cAnswer` usa la puntuación antigua (`tt`/`tx`). `CINT`, localidades y cuantías no cambian. Batería de 83 preguntas: de 67 a 72 aciertos en primer lugar y de 77 a 79 entre las tres primeras.
- `SYN` (sinónimos) y `STOP` (palabras ignoradas) afinan la búsqueda general. Tocarlos puede cambiar muchas respuestas a la vez: mejor añadir una regla en `CINT`.
- Para corregir una respuesta: probar antes y después con una batería de preguntas (en la 1.22 se usaron 145) y comprobar que no empeora ninguna.
- Sin fuente fiable (no añadido): ascenso, reserva o retiro de quien ya cobra, indemnización por traslado o dietas, residencia logística, renuncia, matrimonio o divorcio.

## Contador GoatCounter (1.29)
`kasas1978.goatcounter.com`: visitas `/compensacion` y evento `instalacion-compensacion` (una vez, `localStorage` `gcInstalada`). No cuenta los dispositivos con `noContar`.

## Contadores visibles (1.30)
Al pie de la app, el elemento `#vis` muestra «👁 N visitas · 📲 M instalaciones» leyendo `kasas1978.goatcounter.com/counter/<ruta>.json` (visitas = la ruta de la app; instalaciones = el evento `instalacion-<app>`). Necesita activar en GoatCounter > Settings «Allow adding visitor counts on your website». Los últimos números se guardan en `localStorage` (`gcVisitas`, `gcInst`) y no se muestra nada si falla. Leer el contador no suma visitas, así que la exclusión `noContar` no cambia.
