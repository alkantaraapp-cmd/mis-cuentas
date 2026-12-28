# Mis cuentas

App para anotar cada mes tus ingresos y tus cuentas por pagar. Todo se guarda en tu propia hoja de Google Sheets. La app pide tu clave cada vez que la abres.

Tus números y tu clave **no están en este repositorio**: viven solo en tu cuenta de Google.

## Cómo está armada

- **Esta página** (GitHub Pages): solo la pantalla de la app.
- **El puente** (Google Apps Script, proyecto "Mis cuentas - puente"): recibe lo que anotas, revisa la clave y escribe en la hoja. Su código no se sube aquí.
- **La hoja** (Google Sheets "Mis cuentas", pestaña "Registro mensual"): donde quedan tus datos.

La clave está guardada en el proyecto de Apps Script, en **Configuración del proyecto > Propiedades de la secuencia de comandos**, con el nombre `CLAVE`.

## En el celular

1. Abre la dirección de esta página en Chrome (Android) o Safari (iPhone).
2. La primera vez, pega la dirección del puente (empieza con `https://script.google.com/macros/s/` y termina en `/exec`).
3. Escribe tu clave.
4. Para tenerla como app: en Chrome, menú ⋮ > **Añadir a pantalla de inicio**. En Safari, botón Compartir > **Añadir a pantalla de inicio**.

## Cómo se usa

- Arriba escoges el mes y ves: ingresos, cuentas por pagar, lo ya pagado, lo que falta y cuánto te queda (verde o rojo).
- Debajo salen tus ingresos en detalle y la lista de ingresos y cuentas.
- Marca la casilla cuando cobres o pagues: la línea se tacha, también en la hoja.
- El botón **+** agrega un ingreso o una cuenta. La **×** lo borra.
- El candado 🔒 bloquea la app.
- Lo que escribas directo en la hoja de Google también aparece en la app (pulsa ↻).

## Si algo falla

- **"Clave incorrecta"**: revisa la propiedad `CLAVE` en Apps Script. Si la cambias, la nueva vale de inmediato.
- **Cambiaste el código del puente**: en Apps Script ve a **Implementar > Administrar implementaciones**, edita la implementación (lápiz) y elige **Nueva versión**. Así la dirección del puente sigue igual.
- **Quieres cambiar la dirección del puente en el celular**: en la pantalla de la clave, pulsa "Cambiar la dirección del puente".
