# Lezkairu Bike Center — web de campaña

Web de la campaña para conseguir apoyos, firmas y sponsors del proyecto
**Lezkairu Bike Center** (circuito permanente de BTT en la ladera Lezkairu–Mendillorri, Pamplona),
antes de presentarlo al Ayuntamiento de Pamplona.

Sitio estático (una sola página, `index.html`), sin backend. Las firmas se recogen
a través de un formulario de Google enlazado desde la propia web.

## Contenido

- `index.html` — la web completa (bilingüe ES/EU, HTML + CSS + JS en un solo archivo).
- `teaser.mp4` — vídeo teaser de cabecera (versión escritorio).
- `teaser-mobile.mp4` — versión ligera del teaser para móvil.
- `teaser-poster.jpg` — póster del vídeo (se muestra mientras carga).
- `trazado-plano.jpg` — vista aérea con el anillo y las cuatro bajadas sobre el terreno real.
- `trazado-aereo.jpg` — vista 3D de las bajadas con el perfil de desnivel.
- `lbc_avatar_512.png` — favicon / icono de la marca.
- `.nojekyll` — para que GitHub Pages sirva los archivos tal cual.

## Publicación

Se publica con **GitHub Pages** desde la rama `main` (carpeta raíz).
Cuando se conecte un dominio propio, su configuración vivirá en el archivo `CNAME`.

## Cómo se actualiza

La web se sigue editando como artefacto en Claude (revisión por secciones, vídeo y
trazado definitivos pendientes). **El artefacto es la versión de referencia**; esta
copia del repositorio se regenera a partir de él cuando hay cambios, para que no
existan dos versiones distintas. Para actualizarla, se vuelve a copiar `index.html`
y los recursos desde el artefacto y se hace un nuevo commit.

## Contacto

- Instagram: [@lezkairubikecenter](https://www.instagram.com/lezkairubikecenter/)
- Email: lezkairubikecenter@gmail.com
