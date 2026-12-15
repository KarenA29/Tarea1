# Patitas UI Kit

Biblioteca de componentes reutilizables para un sistema de gestión de rescates y adopciones animales. Construida con **HTML5 y CSS3 puro**, sin frameworks ni dependencias externas.

## Archivos
- `index.html`: demostración de los componentes.
- `style.css`: variables, estilos y reglas responsive.
- `README.md`: documentación y guía de uso.

## Visualización
1. Descargue o clone el repositorio.
2. Abra `index.html` en un navegador moderno.
3. Modifique `style.css` para personalizar los estilos.

## Design System
Las variables globales están en `:root`: `--color-primary`, `--color-secondary`, `--color-success`, `--color-danger`, `--color-error` y `--color-warning`. También se definen colores de texto, superficies, bordes, radios, sombras y foco. Se aplica `box-sizing: border-box` globalmente.

## Componentes y ejemplos

### Botones
Clases: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`.
```html
<button class="btn btn-primary" type="button">Registrar rescate</button>
```

### Formularios
Agrupe etiqueta y control mediante `.form-field`. Asocie `label` e `input` con `for` e `id`.
```html
<div class="form-field">
  <label for="nombre">Nombre del animal</label>
  <input id="nombre" name="nombre" type="text">
</div>
```

### Tarjetas
Use `.animal-card` como contenedor, `.animal-avatar` para el área visual y `.animal-card-content` para la información.

### Badges
Urgencias: `.badge-high`, `.badge-medium`, `.badge-low`. Estados: `.badge-success`, `.badge-warning`, `.badge-error`.

## Accesibilidad y responsive
Los campos tienen etiquetas asociadas, los controles muestran foco, el estado se comunica con texto además de color y las media queries reorganizan la cuadrícula para tabletas y móviles. Se respeta `prefers-reduced-motion`.

## Flujo Git sugerido
Reemplace `USUARIO` y `REPOSITORIO` por los valores reales de GitHub:
```bash
git init
git switch -c feature/ui-kit
git add index.html style.css README.md
git commit -m "feat: crear UI Kit para rescate animal"
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin feature/ui-kit
git switch develop
git pull origin develop
git merge --no-ff feature/ui-kit -m "merge: integrar UI Kit en develop"
git push origin develop
```
Si `develop` aún no existe, créela y publíquela desde la rama base acordada antes de fusionar.

## Evidencias que debe incorporar al informe
1. Captura del UI Kit abierto en el navegador.
2. Capturas del código `index.html` y `style.css` en el editor.
3. Captura de terminal con rama, `git add`, commit y `git push`.
4. Captura de GitHub mostrando repositorio y archivos publicados.
5. Captura de la rama `feature/ui-kit` y su fusión hacia `develop`.

Las capturas deben ser auténticas y corresponder a la ejecución real.
