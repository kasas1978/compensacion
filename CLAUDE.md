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
