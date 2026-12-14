# Landing del boletín Techwave

Landing page responsive para suscribirse a "Techwave", un boletín informativo sobre novedades tecnológicas. Tiene versión de escritorio y versión mobile (el diseño cambia a partir de los 800 px de ancho).

## Qué incluye

- Portada con el llamado a suscribirse al boletín.
- Sección de destacados con ilustraciones.
- "Publicaciones anteriores": tres notas de ejemplo (propulsión de iones, terapia génica CRISPR y computación cuántica a temperatura ambiente).
- Formulario de suscripción con nombre y correo. Al enviarlo, el formulario se reemplaza por un mensaje de confirmación personalizado con los datos ingresados (hecho con jQuery).
- Sección para compartir en redes y pie de página.
- Tipografías propias (carpeta `tipografias/`) e imágenes de cada sección (carpeta `imgs/`).

## Tecnologías

HTML5 · CSS3 (con media query para mobile) · JavaScript · jQuery 3.7

## Cómo verlo

No necesita instalación. Clonar el repo y abrir `index.html` en el navegador (requiere internet solo para cargar jQuery desde su CDN).

## Estructura

```
index.html      Página principal
css/estilos.css Estilos (escritorio y mobile)
js/main.js      Lógica del formulario
imgs/           Imágenes
tipografias/    Fuentes
```

## Estado y limitaciones

Es una maqueta de landing: el formulario solo muestra el mensaje de confirmación en pantalla. No guarda los datos ni envía ningún correo.
