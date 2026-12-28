# Compensación económica FAS (compensacion.appsfas.com)

PWA estática en GitHub Pages: se publica sola al subir a `main`. Basada en la guía INVIED y la OM 51/2023. No es oficial.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo. No borres ni cambies `CNAME`.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.

## En cada versión nueva
1. Subir `const VERSION='1.x'` en index.html y `const C='compensacion-vN'` en `sw.js`.
2. Añadir la versión al principio de `const NOV=[["1.x",[...]],...]`.
3. Probar y pedir confirmación antes de publicar.

## Lista de control (no repetir cotejos)
- Antes de decir que algo está bien, mal o pendiente, ejecuta `python3 control.py` y responde con eso. `CONTROL.md` dice qué se revisó, contra qué y cuándo.
- Revisa solo lo que el programa marque (texto cambiado, norma cambiada, sin revisar) o lo que alguien avise. No vuelvas a cotejar el resto ni pidas al propietario documentos ya usados.
- Después de cotejar un apartado cambiado: `python3 control.py --revisado CLAVE "qué se comprobó"`. Nunca lo apuntes sin haberlo comprobado. Si cambia el BOE, primero `leyes.json` y la explicación, y luego `--boe-revisado NORMA`.
- Ejecútalo antes de cada publicación. «Al día» significa sin cambios desde su revisión, no que sea imposible un error.

## No romper
- Asistente «💬 Pregunta»: para corregir una respuesta añade una regla en `CINT`; no toques `SYN` ni `STOP`. El título de la regla tiene que coincidir exactamente. Prueba antes y después con una batería de preguntas.
- Los títulos de los desplegables `.pxp` no pueden repetirse.
- Al cambiar colores, repasa el contraste con axe-core.
- `leyes.json` y `normas.js` van en la lista de `sw.js`.
- La OM 51/2023 está copiada en la app Conciliación: si cambia, actualiza las dos.

## Detalle
`NOTAS.md`: buzón, localidades, asistente, contadores y texto de las normas. Lee solo el apartado que vayas a tocar y apunta ahí los cambios de cada versión, no aquí.
