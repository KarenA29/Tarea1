# Sistema de Rescate y Adopción – Diseño responsivo

## Archivos
- `index.html`: Dashboard.
- `reportar.html`: formulario de reporte.
- `rescates.html`: listado de casos.
- `style.css`: hoja de estilos compartida.

## Requisitos implementados
Las tres páginas enlazan `style.css` en el `<head>`. La hoja utiliza CSS3 puro, Flexbox y CSS Grid para organizar encabezados, navegación, tarjetas, formularios, tablas y pie de página. Incluye media queries para tablets (hasta 800px) y móviles (hasta 600px). La tabla usa desplazamiento horizontal cuando la pantalla es estrecha.

No se utiliza Bootstrap, Tailwind ni otro framework CSS.

## Probar
Abre `index.html` en un navegador y navega entre las tres páginas.

## Git: rama solicitada
Desde la carpeta del repositorio:
```bash
git switch develop
git pull origin develop
git switch -c feature/responsive-layout
```
Si la rama ya existe localmente, usa `git switch feature/responsive-layout` en lugar de crearla.

Después de copiar/reemplazar los archivos:
```bash
git add index.html reportar.html rescates.html style.css README.md
git commit -m "Implementar diseño responsivo en páginas del sistema"
git push -u origin feature/responsive-layout
```
