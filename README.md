# Ecom Warrior LLC — Landing Page

**Live:** https://www.ecomwarriorllc.com
**Repo:** https://github.com/camwarrior/ecomwarrior-site
**Deploy:** Vercel — auto-deploy en cada push a `main`

Landing de una agencia de **media buying**. El sitio vende compra de medios pagados
para empresas que necesitan leads o ventas. El idioma del sitio es inglés.

---

## Stack

| Capa | Tecnología |
|---|---|
| Markup | HTML5 (archivo único `index.html`) |
| Estilos | CSS3 vanilla — custom properties, grid, flexbox |
| Scripts | JavaScript vanilla (sin frameworks) |
| Formulario | Formspree (`https://formspree.io/f/mjgzjjow`) |
| Tipografía | Big Shoulders Display + Archivo, servidas desde `/fonts` |
| Hosting | Vercel |
| Control de versiones | GitHub (`camwarrior/ecomwarrior-site`) |

Sin build steps, sin npm, sin bundler. Todo el código en un único `index.html`.
`vercel.json` solo define el caché de las fuentes.

---

## Estructura del archivo

```
index.html
├── <head>             # metas, Open Graph, JSON-LD, preload de fuentes, todo el CSS
├── <body>
│   ├── header.nav     # sticky; el menú móvil es la misma lista de links
│   ├── .hero          # titular + calculadora de punto de equilibrio
│   ├── #services      # leads, ecommerce, auditoría y redes donde se compra
│   ├── #process       # 4 pasos + presupuesto mensual típico (fondo hueso)
│   ├── #reporting     # métricas del reporte semanal con su fórmula
│   ├── #contact       # formulario Formspree (fondo ámbar)
│   └── <footer>
└── <script>           # menú, calculadora, validación y envío del formulario
```

---

## Variables CSS

```css
--ink:       #14110d   /* carbón cálido, fondo base */
--ink-deep:  #0e0c09   /* reporte y campos del formulario */
--bone:      #ede7dc   /* texto sobre carbón, fondo de #process */
--muted:     #a89f90   /* texto secundario sobre carbón */
--on-bone:   #575045   /* texto secundario sobre hueso */
--signal:    #f2a93b   /* ámbar, único color de acento */
--signal-lo: #e89c2a   /* insignia grande sobre ámbar */
--error:     #f0917a   /* solo errores del formulario */
```

---

## Decisiones de diseño

**Color** — Carbón, hueso y ámbar. El ámbar ocupa bloques completos en los dos lugares
donde el visitante hace algo: la calculadora y el contacto. En el resto es acento.

**Tipografía** — Big Shoulders Display para titulares y cifras, Archivo para lo demás.

**Hero** — La calculadora responde la pregunta con la que empieza el oficio: cuánto se
puede pagar por un lead o una venta. Los valores iniciales son de ejemplo y lo dicen.

- Leads: `venta promedio × margen bruto × tasa de cierre`
- Ecommerce: `pedido promedio × margen bruto × pedidos por cliente`
- ROAS de equilibrio en el primer pedido: `pedido promedio ÷ costo de equilibrio`

"Send us these numbers" pasa los datos al mensaje y al select del formulario. Si la
persona ya escribió un mensaje, no se lo reemplaza.

**Presupuesto** — La división 20 / 65 / 15 está en `#process`, junto a los pasos que explica.

**Métricas** — No hay cifras de resultados de clientes. Si se agregan casos reales, van en
un bloque aparte, sin reemplazar la tabla de `#reporting`.

**Marca** — El galón ámbar del logo es la insignia del favicon sin la placa. Vive en
`.logo::before` y se repite en grande en la sección de contacto.

**Accesibilidad** — Foco visible, `prefers-reduced-motion`, errores del formulario
enlazados a su campo, y al enviar con errores el foco va al primer campo inválido.

---

## Formulario

Backend: Formspree. **No cambiar** el `action`, los atributos `name` de los campos ni
el honeypot `_gotcha` sin actualizar también la configuración en Formspree.

| Campo | `name` |
|---|---|
| Nombre | `name` |
| Email | `email` |
| Necesidad | `service` |
| Mensaje | `message` |
| Honeypot | `_gotcha` |

Validación client-side al salir de un campo con texto, al corregir y al enviar. Submit
async con `fetch()`. Sin JavaScript el formulario se envía igual a Formspree.

---

## Responsive — breakpoints

| Breakpoint | Cambios |
|---|---|
| `≤960px` | Hero, proceso y contacto a 1 columna; calculadora a 2 columnas entre 640 y 960 |
| `≤720px` | Menú hamburguesa, servicios a 1 columna, presupuesto en vertical, tabla apilada |
| `≤480px` | Botones a todo el ancho |

---

## Nota sobre las fuentes

Las dos son variables, subset latino, licencia OFL (textos en `/fonts`). Se sirven desde el
propio sitio para no depender de Google Fonts y evitar el salto de texto al cargar. Para un
idioma fuera del subset latino hay que descargar el subset correspondiente.

`og-share.png` (1200×630) es la imagen que sale al compartir el link. WhatsApp la recorta a un
cuadrado central, así que todo lo importante va en los 630px del medio. Si se cambia, conviene
usar otro nombre de archivo para que las apps no muestren la versión en caché.

---

## Favicon

Marca: dos galones oscuros sobre placa ámbar. Insignia militar y flecha ascendente
a la vez, sin ser literal en ninguna de las dos. Fondo ámbar y no carbón porque en una
barra de pestañas llena compite mejor una placa de color sólido.

Todo se genera desde `favicon.svg` (viewBox `0 0 96 96`), así que las cinco versiones
son geométricamente idénticas. Para regenerarlas tras cualquier cambio al SVG:

```python
import cairosvg
from PIL import Image
src = open('favicon.svg', 'rb').read()
for name, s in {'apple-touch-icon.png': 180,
                'android-chrome-192x192.png': 192,
                'android-chrome-512x512.png': 512}.items():
    cairosvg.svg2png(bytestring=src, write_to=name, output_width=s, output_height=s)
cairosvg.svg2png(bytestring=src, write_to='_tmp.png', output_width=256, output_height=256)
Image.open('_tmp.png').convert('RGBA').save('favicon.ico', sizes=[(16,16),(32,32),(48,48)])
```

| Archivo | Uso |
|---|---|
| `favicon.svg` | Chrome, Firefox, Edge modernos — vectorial |
| `favicon.ico` | Safari y navegadores viejos — contiene 16, 32 y 48 |
| `apple-touch-icon.png` | 180×180, pantalla de inicio en iOS |
| `android-chrome-192x192.png` | Android, vía manifest |
| `android-chrome-512x512.png` | Android splash, vía manifest |
| `site.webmanifest` | Declara los dos PNG de Android |

Los seis van en la raíz del repo. Vercel sirve la raíz como `/`, sin configuración extra.

A 16px reales los dos galones quedan separados por un solo píxel y el espacio entre
ellos se ensucia un poco. Es una decisión aceptada, no un bug: a 32px, que es lo que
piden las pantallas retina, se ve limpio.

---

## Acceso directo al repo

Claude puede hacer commits directamente vía GitHub API con un token de acceso.
Vercel despliega automáticamente en cada push a `main`.

> Los tokens son de un solo uso: revocarlos en GitHub una vez terminada la sesión de cambios.

---

## Pendientes

- [ ] Agregar el link de WhatsApp en `#contact` cuando esté el número real (el placeholder se quitó)
- [ ] Confirmar que `contact@ecomwarriorllc.com` recibe los envíos de Formspree
- [ ] Email de confirmación automático en Formspree
