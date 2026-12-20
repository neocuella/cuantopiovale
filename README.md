# ¿Cuánto pio vale?

Un sitio visual para dimensionar una cifra enorme: el **déficit patrimonial de ueno bank** que el
Banco Central del Paraguay (BCP) calculó después de evaluar los activos del banco, en el llamado caso ueno.

La pregunta es simple: si compráramos o construyéramos **una cosa por día, empezando hoy**
(una vivienda social, un aula, una ambulancia, una cama de terapia intensiva...), ¿qué fecha marcaría el
calendario cuando se termina la plata?

Es un sitio hermano de [caso-ueno.rickovelar.com](https://caso-ueno.rickovelar.com/), pero
independiente.

## Sobre la cifra (leer antes de citar)

- Es el **déficit patrimonial** de ueno bank según el informe técnico que el BCP difundió el
  17 de diciembre de 2026: unos Gs. 12,7 billones (cerca de US$ 2.020 millones). El BCP lo publicó
  redondeado. Es lo que le faltaría al banco para pagar sus obligaciones (Gs. 22,2 billones) con
  los activos que se pueden transferir a otros bancos (Gs. 9,5 billones): bonos, lo que adelantó
  el Fondo de Garantía y depósitos del sector público, entre otras.
- **No es una pérdida definitiva.** Según el BCP, el déficit no representa necesariamente una
  pérdida económica definitiva por ese monto y todavía puede cambiar: depende de cuánto se
  recupere al vender los activos. La investigación judicial sigue abierta y nadie fue condenado.
- El 3 de diciembre de 2026, en el balance de exclusión, el BCP había calculado un déficit de
  Gs. 12.095.995 millones. Subió al bajar el valor de la cartera de créditos y de las inversiones.
- Hasta diciembre de 2026 el sitio usaba otra cifra: el perjuicio patrimonial preliminar estimado
  en la imputación fiscal (unos US$ 813 millones, solo depósitos públicos). Sigue en los CSV con
  `use=0`.
- El sitio no nombra a ninguna persona y no usa la marca, el logo ni los colores del banco.

Si escribís sobre esto, usá siempre la atribución: "según el Banco Central del Paraguay",
"déficit patrimonial".

## Cómo correrlo

Hace falta Node 20 o más nuevo.

```sh
npm install
npm run dev        # http://localhost:5173
npm run validate   # revisa los CSV y muestra la tabla de resultados
npm run build      # valida y genera el sitio en dist/
npm run preview    # sirve dist/ en http://localhost:4173
```

`dist/` es un sitio estático: se puede publicar en cualquier hosting de archivos. Los CSV se
publican tal cual en `dist/data/`, para que se puedan descargar.

El sitio publicado está en [cuantopiovale.rickovelar.com](https://cuantopiovale.rickovelar.com/),
servido por Cloudflare (Workers con archivos estáticos, ver [`wrangler.jsonc`](wrangler.jsonc)).
Cada cambio en `main` se publica solo con el flujo [`Publicar`](.github/workflows/deploy.yml);
si los datos no pasan la validación, no se publica nada. También se puede publicar a mano con
`npx wrangler deploy`. Los pull requests se revisan con el flujo `Validar datos`.

## Cómo funcionan los datos

**Todo número que muestra el sitio sale de los CSV de [`data/`](data/).** No hay cifras escritas
en el código. La explicación completa está en [`data/README.md`](data/README.md). En corto:

1. La cifra es la suma de las filas de `data/caso.csv` con `use=1` (hoy, una sola: el déficit en
   guaraníes). Para mostrarla en dólares se usa el tipo de cambio marcado `use=1` en
   `data/tipo_de_cambio.csv`.
2. El costo de cada cosa es la **mediana** de sus filas con `use=1` en `data/precios.csv`. Si las
   filas tienen la columna `component_es` (por ejemplo, la cama de terapia intensiva: cama,
   monitor y respirador), se saca la mediana de cada componente y se suman.
3. Unidades = cifra ÷ costo, redondeado hacia abajo.
4. Una unidad cada `period_days` días (columna de `data/items.csv`), empezando hoy.
   La fecha final es hoy + unidades × `period_days`.

`npm run validate` revisa las columnas, que cada cosa habilitada tenga al menos un precio usado,
que cada precio tenga URL, que los números se lean bien y que haya un solo tipo de cambio en uso.
También imprime la tabla de cosa → costo → unidades → duración para revisar a ojo.

`items.csv` tiene dos columnas de presentación: `model` (qué modelo 3D se dibuja: `casa`, `aula`,
`usf`, `ambulancia`, `camioneta`, `deportivo`, `todoterreno`, `moto`, `torre`, `bus`,
`cama_uti`, `acelerador`, `hospital`) y `emoji`
(se usa si el navegador no puede dibujar 3D).

## Corregir o agregar un dato

1. Editá el CSV que corresponda en `data/`. Toda fila nueva de `precios.csv` necesita una URL
   donde se pueda leer el precio. Si un dato no es comparable, dejalo con `use=0` y explicá por
   qué en `notes_es`.
2. Corré `npm run validate` y fijate que la tabla tenga sentido.
3. Mandá el cambio (pull request o issue) con la fuente.

## Cómo está hecho

- [Vite](https://vite.dev/) + JavaScript sin framework + [three.js](https://threejs.org/).
- `src/lib/`: lectura de CSV, cálculos y formato de números (los usa también el validador).
- `src/scene/models.js`: los modelos 3D, armados en código con formas simples. Cada uno devuelve
  una sola geometría; se puede reemplazar por un glTF CC0 sin tocar el resto.
- `src/lib/calendar.js`: el calendario de la corrida (una celda por día, semanas de lunes a
  domingo, meses de 7 × 6, años de 4 × 3 meses). Cada unidad tiene su día; no hay agrupamiento.
- `src/scene/stage.js`: la escena. El calendario se imprime en el piso con shaders (un rectángulo
  por año y uno por mes) y los modelos se cargan solo para los meses que se ven, con un tope fijo
  de instancias. De lejos se ven los meses y los años pintados según lo lleno que están.
- `src/ui/timeline.js` y `src/ui/stepper.js`: la línea de tiempo de abajo. Se arrastra, o se hace
  scroll sobre ella para avanzar de a días, semanas, meses o años según la velocidad. Todo lo que
  se ve depende de la fecha marcada, así que se puede ir y volver. Sobre el calendario, los gestos
  mueven, acercan y giran la cámara; mientras nadie la toca, la cámara sigue la fecha.
- La primera vez que se ve una cosa, no se muestra dónde termina: la línea de tiempo solo dibuja lo
  recorrido y se pierde en una niebla con "?", y el calendario no dibuja los años siguientes hasta
  llegar a ellos. Al terminarse la plata se ve todo, y el navegador recuerda ese final
  (`localStorage`, clave `cpv-finales`) para mostrar la línea completa las veces siguientes.
- Respeta `prefers-reduced-motion` (sin movimientos automáticos de cámara ni caídas) y muestra el
  resultado sin animación si no hay WebGL.

## Licencia

[MIT](LICENSE). Los datos tienen sus fuentes indicadas en cada fila.

Los íconos de WhatsApp, X, Facebook y Telegram del panel de compartir son de [Simple Icons](https://simpleicons.org) (CC0 1.0).

La tipografía es [Geist](https://vercel.com/font) (Vercel), bajo la licencia SIL Open Font License 1.1 ([src/fonts/OFL-Geist.txt](src/fonts/OFL-Geist.txt)); se sirve con el sitio.
