# StecX — Sistema de Gestión de Repuestos y Mantenimiento

Sitio web académico del proyecto **StecX**, desarrollado para la materia de
**Análisis y Diseño de Sistemas I (INF-162)** de la **Universidad Mayor de San Andrés (UMSA)**.

El sitio presenta el análisis y el diseño de un sistema que permita controlar el
inventario de repuestos, el registro de equipos y la gestión de reparaciones de
equipos de ofimática en StecX.

## 🌐 Sitio publicado

👉 **https://jjmc-dev.github.io/stecx-sistema-gestion/**

## 📌 Descripción del proyecto

StecX es una empresa dedicada al mantenimiento y reparación de equipos de ofimática
(computadoras, laptops, impresoras y fotocopiadoras). El proyecto analiza el problema
del control manual y descentralizado del inventario de repuestos y propone el diseño
de un sistema de gestión con trazabilidad por código único de equipo y por municipio.

## 🚀 Tecnologías utilizadas

- **HTML5** semántico (sitio multipágina, sin construcción ni dependencias locales).
- **CSS3** personalizado (`style.css`).
- **Bootstrap 5.3** (CDN) para el sistema de grillas y componentes.
- **Bootstrap Icons** (CDN).
- **Google Fonts — Poppins** (CDN).

> El sitio no requiere Node.js, ni base de datos, ni servidor de aplicaciones.
> Es un sitio estático ideal para GitHub Pages.

## 📂 Estructura del repositorio

```text
web/
├── index.html                    # Inicio: portada, servicios, contadores y laterales
├── marco-teorico.html            # Marco teórico, árbol de problemas y Gantt
├── analisis-estructurado.html    # Resumen de la sección de análisis estructurado
├── modelo-ambiental.html         # Modelo ambiental (diagrama de contexto)
├── modelo-comportamiento.html    # Modelo de comportamiento (DFD nivel 1)
├── modelo-relacional.html        # Modelo relacional de la base de datos
├── orientado-objetos.html        # Resumen de la sección orientada a objetos
├── diagrama-clases.html          # Diagrama de clases UML
├── casos-uso.html                # Actores, diagrama y fichas de casos de uso
├── videos.html                   # Video de presentación del proyecto
├── contactos.html                # Integrantes del grupo
├── style.css                     # Estilos personalizados
├── README.md
└── images/
    ├── banner.png
    ├── logo-stecx.png
    ├── favicon.png
    ├── modelo-ambiental.jpg
    ├── modelo-comportamiento-d1.jpg
    ├── modelo-relacional-1.jpg
    ├── modelo-relacional-2.jpg
    ├── diagrama-clases.jpg
    ├── casos-uso-stecx.png
    ├── galeria-componentes.jpg
    ├── galeria-tecnico.jpg
    └── brands/                   # Logos de marcas aliadas (SVG)
```

## 💻 Cómo ejecutar el sitio en local

### Opción 1: servidor local con Python (recomendado)

Desde la carpeta `web/`:

```bash
python3 -m http.server 8000
```

Luego abre en el navegador:

```text
http://localhost:8000
```

Detén el servidor con `Ctrl + C`.

### Opción 2: abrir el archivo directamente

También puedes abrir `index.html` con doble clic. Funciona, pero se recomienda el
servidor local para que las rutas relativas y los recursos se comporten igual que
en GitHub Pages.

> **Nota:** Bootstrap, Bootstrap Icons y Google Fonts se cargan por CDN, por lo que
> se necesita conexión a internet para ver el diseño completo. Los diagramas, el
> logo y las imágenes sí son 100 % locales.

## 🚀 Cómo publicar en GitHub Pages

El repositorio ya está preparado para publicarse desde la rama `main`.

1. Sube los cambios al repositorio:

   ```bash
   git add .
   git commit -m "Actualización del sitio StecX"
   git push origin main
   ```

2. En GitHub, entra a **Settings → Pages**.
3. En **Build and deployment**, selecciona:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Guarda los cambios.
5. Espera uno o dos minutos y abre:

   ```text
   https://jjmc-dev.github.io/stecx-sistema-gestion/
   ```

### Recomendaciones para GitHub Pages

- Mantén los nombres de archivo en minúsculas y sin espacios (por eso las imágenes
  se renombraron, por ejemplo `modelo-relacional-1.jpg`).
- Usa rutas relativas (`images/...`, `style.css`) como ya hace el sitio.
- El archivo `.nojekyll` evita que GitHub Pages procese el sitio con Jekyll.
- Si cambias el nombre del repositorio, actualiza el enlace del README y el de
  `contactos.html`.

## 🎬 Videos

La página `videos.html` ya incluye el video de presentación del proyecto
incrustado desde YouTube. Para cambiarlo, reemplaza el código del video en la
URL `https://www.youtube.com/embed/CODIGO_DEL_VIDEO` y actualiza el título y la
descripción de la tarjeta.

## ✅ Estado del proyecto

- [x] Página de inicio con laterales de marcas (logos) y galería de fotos.
- [x] Marco teórico con árbol de problemas y diagrama de Gantt en CSS.
- [x] Análisis estructurado: modelo ambiental, DFD y modelo relacional.
- [x] Sección orientada a objetos: diagrama de clases y casos de uso.
- [x] Fichas de casos de uso con precondiciones, postcondiciones, flujo principal y alternativas.
- [x] Página de contactos.
- [x] Navegación unificada y diseño responsive.
- [x] Video de presentación del proyecto.
- [ ] Publicación final en GitHub Pages.

## 👥 Integrantes del grupo

- Machicado Colque Joel Jesús
- Melean Humerez Alvaro Cristian
- Torrez Mayta Ivan
- Suxo Arcaya Jhoselin Katerin

---

*Proyecto semestral de Análisis y Diseño de Sistemas I — UMSA, 2026.*

> Las marcas y los logos de terceros son propiedad de sus respectivos dueños y se
> utilizan únicamente con fines académicos.
