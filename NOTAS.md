# Compensación económica FAS: notas

Detalle e historial de versiones. No hace falta leerlo entero: busca el apartado de lo que vayas a tocar.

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

## Texto literal y «La norma, punto por punto» (1.49, 23/12/2026)
- `leyes.json`: texto literal de 17 normas. Formato `{id, g (grupo), t (título), s (de qué va), f (id del BOE), pdf (enlace si es del BOD), v (última actualización), todo (¿entera?), a: [[ancla, título, html, capítulo]]}`. Las del BOE se cotejaron artículo a artículo con su API; la OM 51/2023 y la OM 25/2026, con el PDF oficial; la Resolución 3H0/02579/20 se transcribió a mano (el PDF es una imagen).
- `normas.js`: visor (`<dialog id="ajn">`). Cualquier elemento con `data-ley="om51/a4"` abre ese artículo; `verNorma(ref, busqueda)` hace lo mismo desde código. Los dos archivos van en la lista de `sw.js`.
- Pestaña `ley` y tarjetas `.pxp` (también en `tra`, `pad` y `esp`): un desplegable por artículo, con explicación sencilla y enlace al texto. Los buscadores y el asistente tratan cada desplegable como un resultado propio (peso 0,7 en `cIndex()`); los títulos no pueden repetirse.
- Regla del propietario: no resumir quitando cosas, no inventar, y avisar de lo que no se incluya. Si cambia una norma, hay que actualizar `leyes.json` y la explicación.
- No incluido: el impreso del anexo de la Orden DEF/2096/2015 (es una imagen, se enlaza), la Resolución 148/2005 (no encontrada publicada) y la OM 6/2022 (derogada). De las leyes generales solo están los artículos que afectan.
- 1.50 (28/12/2026): Orden DEF/2096/2015 cotejada palabra por palabra con el BOE (idéntica, sin modificaciones) y completado el art. 6.2 en la explicación.
- 1.51 (28/12/2026): cotejadas las otras 16 normas con el BOE y el BOD, y las explicaciones con su texto. Corregido: «oportunamente» en el punto cuarto de la Resolución 3H0/02579/20; plazo del contencioso (dos meses con respuesta, seis sin ella, art. 46.1 de la Ley 29/1998); aplazamiento también en periodo ejecutivo (art. 46.1.b del RD 939/2005). El art. 65 de la LGT está en la redacción que entra en vigor el 01/01/2027. No se han cotejado las preguntas frecuentes ni las guías de trámite.
- 1.52 (28/12/2026): regla nueva en `CINT` para «se me pasó el plazo de pago» («Pagar a plazos»). Exige «plazo de pago» o «plazo para pagar», para no confundirse con el plazo de solicitud o de recurso. Otra para «cuándo pagan» y «qué día es el pago» («¿Cuándo se cobra?»), que solo salta si la pregunta termina ahí.
- 1.53 (28/12/2026): cotejadas con las normas las preguntas frecuentes, «¿Tengo derecho?» y las guías, y con la web y la guía del INVIED (la guía es de octubre de 2020). Corregido: ayudas incompatibles (solo las de Defensa para comprar vivienda, art. 64.6), cursos como destino (59.1.b), vivienda militar en cualquier localidad (64.2), «localidad o área» (60.6), CNI desde el 14/07/2013 (entrada en vigor del RD 240/2013) y varias citas. `WZ`: resultados con `!` (no), `=` (sí) y `?` (la norma no lo aclara: excepciones del Anexo II frente a los 100 km del art. 4.2). Las preguntas nuevas sobre misiones, retiro y violencia de género dicen expresamente que la norma de la compensación no las regula: no convertirlas en un sí o un no sin fuente. Distancias a Hoyo de Manzanares: comprobadas por el propietario con la calculadora del INVIED (Intranet). Sin comprobar: correo y horario del INVIED y Resolución 148/2005.

## Lista de control (28/12/2026)
- `control.py` (igual en Conciliación y Compensación) compara cada apartado con la huella guardada en `control.json` y las fechas por artículo de la API del BOE. `CONTROL.md` se genera solo. No forma parte de la app: no va en `sw.js` ni necesita subir versión.
- Pantalla, función o norma nueva: el programa avisa de que no está en la lista. Añádela a `apartados` en `control.json` (o a `no_es_contenido` si es solo funcionamiento).
- No ve los cambios del BOD, de la guía ni de la web del INVIED: salen en «A mano».
