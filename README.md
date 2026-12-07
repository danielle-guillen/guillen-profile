# 🎮 Danielle's Rincón Web

Sitio personal con estética **Web 1.0 + Windows 98 / Internet Explorer 5**, diseñado para recrear la experiencia visual de finales de los 90 e inicios de los 2000.

🌐 **En vivo:** https://danielle-guillen.github.io/guillen-profile/

## 🌐 Qué incluye

- Ventana principal estilo Win98 (`.win98-window`) con title bar, menú y toolbars clásicas de IE5.
- Marquesina amarilla de "¡ACTUALIZACIÓN!" y efecto CRT con scanlines.
- Layout modular con Grid/Flex (sin perspectiva 3D moderna).
- Panel "Mis Redes" tipo explorador/directorio con micro íconos de 16x16.
- Reproductor MP3 **visual-only** (sin audio real), con LCD retro y playlist XML.
- Libro de visitas funcional (envía los mensajes vía Formspree).
- Footer tipo "trophy case" con badges 88x31.

## 🚀 Inicio rápido

Requisito: [Node.js](https://nodejs.org/) (solo para compilar los estilos).

```powershell
# 1. Entrar a la carpeta del proyecto (npm busca el package.json en la carpeta actual)
cd ruta\a\guillen-profile

# 2. Instalar Sass (solo la primera vez)
npm install

# 3. Compilar los estilos y dejarlos recompilando al guardar
npm run watch
```

En **otra** terminal, levantar un servidor local y abrir http://localhost:8000:

```powershell
python -m http.server 8000
```

> El servidor local hace falta para que el reproductor pueda leer `data/playlist.xml` con `fetch`. Si se abre `index.html` con doble click, el MP3 usa una playlist de respaldo y el resto del sitio funciona igual.

> Si aparece `npm error enoent Could not read package.json`, la terminal no está en la carpeta del proyecto: repetir el paso 1. La terminal integrada de VS Code ya abre en la carpeta correcta.

## 📂 Estructura del proyecto

```
/
├── index.html         ← página (queda en la raíz para GitHub Pages)
├── css/
│   └── style.css      ← GENERADO desde scss/ (no editar a mano)
├── scss/              ← código fuente de los estilos
│   ├── main.scss      ← entry point (el orden de los @use = orden de la cascada)
│   ├── abstracts/     ← _variables (paleta Win98, fuentes) + _mixins (biseles, botones planos)
│   ├── base/          ← reset, CRT scanlines, scrollbar, focus
│   ├── layout/        ← ventana, toolbars, grid de la página, footer
│   └── components/    ← un parcial por panel (bio, redes, MP3, libro de visitas...)
├── js/
│   └── script.js      ← MP3 falso, libro de visitas, botones de la ventana y la toolbar
├── data/
│   └── playlist.xml   ← pistas del reproductor
├── assets/
│   ├── avatar/        ← foto de perfil
│   ├── icons/         ← íconos 16x16 de las toolbars (.ico)
│   ├── social/        ← micro íconos 16x16 de "Mis Redes"
│   ├── gifs/          ← animaciones de los paneles (calavera, gato, obrero)
│   └── badges/        ← botones 88x31 del footer
├── package.json       ← scripts de build de Sass
├── LICENSE
└── README.md
```

## 🎨 Estilos (SCSS)

Los estilos se escriben **solo** en `scss/`. El navegador no entiende SCSS, así que se compilan a `css/style.css`, que es el archivo que carga `index.html`.

| Comando | Qué hace |
|---|---|
| `npm run build` | Compila `scss/main.scss` → `css/style.css` una vez. |
| `npm run watch` | Igual, pero recompila cada vez que se guarda un `.scss` (cortar con `Ctrl+C`). |

### Flujo para cambiar un estilo

1. Editar el parcial que corresponda en `scss/` (nunca `css/style.css`: se sobrescribe en cada build).
2. Compilar con `npm run build` (o tener `npm run watch` corriendo).
3. Commitear **los dos**: el `.scss` modificado y el `css/style.css` compilado. GitHub Pages publica el CSS tal cual, sin compilar.

### Convenciones

- **Colores:** usar las variables de `abstracts/_variables.scss` (`$win-silver`, `$win-navy`, `$neon-green`...) en vez de hex sueltos.
- **Biseles Win98:** `@include bevel(raised | pressed | outset | inset)` para el borde 3D, y `@include inner-shadow(raised | panel | pressed)` para el filo interior.
- **Botones de toolbar planos** (invisibles hasta el hover): `@include flat-button-states;`.
- **GIFs e íconos nítidos:** `@include pixelated;`.
- **Panel nuevo:** crear `components/_mi-panel.scss`, heredar el marco con `@extend %win-panel;` (requiere `@use 'panel';`) y agregar el `@use 'components/mi-panel';` en `main.scss`.

## 🎵 Reproductor MP3 (simulación visual)

El reproductor no reproduce archivos de audio. Simula reproducción usando estado interno y un temporizador.

### Controles

- `PLAY`: inicia contador falso (`setInterval` cada 1s).
- `PAUSE`: pausa contador.
- `STOP`: detiene y reinicia a `00:00`.
- `|◀` (`Prev`) y `▶|` (`Next`): cambian pista manualmente y reinician tiempo.

### LCD

Formato mostrado:

`[ID]. [TITLE] | [MM:SS] | [STATE]`

Ejemplo: `01. David Bisbal - Dígale | 00:14 | PLAY`

### `data/playlist.xml`

Cada pista usa este formato:

```xml
<track>
    <id>01</id>
    <title>Nombre de la canción</title>
    <duration>185</duration>
</track>
```

- `duration` está en segundos.
- Cuando `elapsedSeconds >= duration`, el reproductor hace auto-skip a la siguiente pista.
- Al llegar al final, vuelve al índice `0` (loop).
- Si el XML no carga (por ejemplo, abriendo el HTML sin servidor), se usa la playlist de respaldo definida en `js/script.js`.

## 📖 Libro de visitas

- El botón **ENVIAR** se habilita solo cuando nombre, email (con formato válido) y mensaje están completos.
- El mensaje se envía por `fetch` a [Formspree](https://formspree.io/), sin recargar la página.
- Debajo del formulario se muestra el estado: enviando, éxito o error.

## 🔗 Mis Redes

Los enlaces del panel "MIS REDES":

- redirigen a URLs reales,
- se abren en pestaña nueva: `js/script.js` les agrega `target="_blank"` y `rel="noopener noreferrer"` al cargar la página.

## 🖼️ Lineamientos visuales

- Botones y paneles con biseles Win98 (relieve/inset).
- Toolbars con `grips`, separadores verticales y botones icon+texto.
- Íconos 16x16 con `image-rendering: pixelated`.
- Badges 88x31 en el footer con borde retro.
- Tipografía y densidad visual orientadas a un look técnico clásico (MS Sans Serif, Courier New, Comic Sans).
- Para agregar una imagen, guardarla en la subcarpeta de `assets/` que corresponda a su uso.

## ☁️ Publicación

El sitio se publica con **GitHub Pages** desde la rama `main` (carpeta raíz). Cada push a `main` actualiza https://danielle-guillen.github.io/guillen-profile/ en un par de minutos.

Como Pages sirve los archivos sin ningún paso de build, `css/style.css` tiene que estar compilado y commiteado antes del push.

## 📄 Licencia

[Apache License 2.0](LICENSE).

---

© 2026 Danielle's Rincón Web.
