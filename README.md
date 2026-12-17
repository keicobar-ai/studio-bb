# Studio B&B — Sitio web

Sitio estático de **Studio B&B – Brenda Briseño**. Nueve páginas HTML, una hoja de estilos y ningún JavaScript. Funciona en cualquier hosting estático (Netlify, GitHub Pages, Cloudflare Pages) y también abriendo `index.html` en la computadora.

---

## 1. Qué hay aquí

```
sitio/
├── index.html                    Inicio (logotipo, bienvenida, 8 accesos, promociones, contacto)
├── micropigmentacion/index.html  Cejas · ojos · labios (con fotografías)
├── unas/index.html
├── diseno-de-ceja/index.html
├── pestanas/index.html
├── depilacion-laser/index.html
├── depilacion-con-cera/index.html
├── despigmentante/index.html
├── remocion-de-tatuaje/index.html
├── favicon.png
├── netlify.toml                  Cabeceras de caché para Netlify
└── assets/
    ├── css/estilos.css           Todo el diseño en un solo archivo
    ├── fuentes/                  7 archivos woff2 (Cormorant Garamond y Jost) autoalojados
    └── img/                      Logotipo, isotipo, sello y las 3 fotografías
```

**Peso total:** menos de 900 KB, incluidas tipografías e imágenes. Sin peticiones a servidores externos: las fuentes y las imágenes viven en el propio sitio.

---

## 2. Cómo publicarlo (GitHub + Netlify)

### Opción A — arrastrar y soltar (la más rápida, 2 minutos)
1. Entra a <https://app.netlify.com/drop>.
2. Arrastra **la carpeta `sitio` completa** (no un archivo suelto).
3. Netlify te da una dirección tipo `https://algo-random.netlify.app` y ya está publicado.
4. En **Site settings → Change site name** puedes dejarla como `bybstudiobeauty.netlify.app`.

### Opción B — conectado a GitHub (recomendada para el futuro)
1. Crea un repositorio en GitHub y sube el contenido de la carpeta `sitio`.
2. En Netlify: **Add new site → Import an existing project → GitHub** y elige el repositorio.
3. Configuración de build: **dejar vacío** el comando (`No build command`) y `Publish directory = .` — porque el HTML ya está generado.
4. Cada cambio que subas a GitHub se publica solo.

> El sitio no necesita compilación ni `npm`. Si algún día quieres cambiar contenido «de golpe», en el proyecto hay un generador (`generar_sitio.py`) que reconstruye las 9 páginas desde una sola lista de servicios.

---

## 3. Cómo cambiar cosas (sin miedo)

**Un precio.** Abre la página de la categoría y busca el importe, por ejemplo `$1,500`. Está en una línea así:

```html
<li><span>Pelo a pelo</span><span class="puntos"></span><span class="importe">$1,500</span></li>
```

Cambia solo lo que está entre `importe">` y `</span>`.

**Una fotografía.** Sustituye `assets/img/micropigmentacion-cejas.webp` por la nueva imagen **con el mismo nombre**. Recomendado: cuadrada, 800 × 800 px, formato WebP o JPG. El diseño no se mueve.

**Una foto en una categoría que aún no tiene.** En esa página, busca `class="foto"`: dentro hay una imagen `isotipo.webp` como marca de agua. Reemplaza ese bloque por:

```html
<div class="foto"><img class="imagen" src="../assets/img/mi-foto.webp" alt="Descripción de la foto" width="800" height="800" loading="lazy"></div>
```

**Un texto.** Todo está en español, dentro de `<div class="descripcion">`. La página de inicio y los pies de página son iguales en las 9 páginas: si cambias un horario, hay que cambiarlo en las 9 (o regenerar con el script).

---

## 4. Lo que queda pendiente de contenido

| Tema | Estado |
|---|---|
| Fotografías de uñas, cejas, pestañas, láser, cera, despigmentante y tatuaje | ⬜ Pendientes. Hoy se muestra el monograma como marca de agua. |
| Precios de las zonas de láser, cera, despigmentante y los tres tamaños de tatuaje | ⬜ Se muestran como «consulta por WhatsApp», por decisión de Brenda. |
| Horarios | ✅ Lunes y martes 9:00–18:00 · jueves a sábado 9:00–18:00. **El miércoles no se publica.** |
| Redes, WhatsApp, mapa y teléfono | ✅ Funcionando. |

**Nota interna:** el estudio no abre los miércoles. No agregar ese dato a la página.

---

## 5. Recomendaciones técnicas para después

1. **Dominio propio.** Si Brenda compra uno (por ejemplo `bybstudiobeauty.com`), conviene añadir `<link rel="canonical">` y `og:url` en cada página con la dirección final. Hoy no se incluyen porque el dominio no existe: una URL canónica equivocada es peor que no tenerla.
2. **Ciudad en los títulos.** Los `<title>` no mencionan la ciudad porque no se confirmó la dirección escrita. Si el estudio está en Ocoyoacac, añadir «en Ocoyoacac» a los títulos mejora la búsqueda local («uñas Ocoyoacac»).
3. **Ficha de Google.** La ficha aparece como **«Estetica B & B»**, sin reclamar, sin teléfono, sin horarios y sin sitio web. Reclamarla en <https://business.google.com> y poner la dirección del sitio multiplica el efecto del botón «Ver ubicación en Google Maps».
4. **Favicon e imagen para redes.** Ya hay `favicon.png` y `icono-180.png`. Cuando exista dominio, conviene generar una imagen 1200 × 630 para `og:image` y que los enlaces se vean bien al compartirse por WhatsApp.
5. **Promociones.** El botón de Inicio apunta a la página de Facebook: cuando Brenda publica una promoción ahí, aparece sin tocar el código. Para una promoción puntual que merezca más presencia, se puede añadir una franja temporal en la portada.

---

## 6. Cómo está hecho el diseño

- **Paleta:** marfil `#FBF7F2`, blanco cálido `#FFFDFA`, rosa satinado `#F3DCD6`, rosa palo `#E0B4AE`, rosa empolvado `#C79492`, oro rosado `#B76E79`, cobre `#9C5B2E`, tinta `#3A3533`.
- **Tipografías:** Cormorant Garamond (títulos) y Jost (texto), autoalojadas.
- **Regla de contraste:** el oro rosado se usa en elementos grandes; los textos pequeños y los precios van en cobre, que se lee mejor.
- **Accesibilidad:** un solo `<h1>` por página, textos alternativos en las imágenes, foco visible, enlace «Saltar al contenido», respeto a `prefers-reduced-motion` y contraste por encima de AA en el texto principal.
- **Sin JavaScript:** no hay menús desplegables, carruseles ni ventanas. Nada que pueda fallar en un celular viejo.
