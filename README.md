# Portafolio de Educación Infantil · Nadia Monge

Sitio web personal de **Nadia Monge**, Maestra de Educación Infantil. Reúne su experiencia profesional, su formación y un portafolio de proyectos, materiales y actividades diseñados por ella.

🌐 **Ver online:** [nadiamg2000.github.io](https://nadiamg2000.github.io)

## Secciones

- **Sobre mí** — presentación, valores y enfoque educativo.
- **Experiencia** — recorrido profesional en aulas, extraescolares, comedores y campamentos.
- **Formación** — grado, máster, cursos y certificaciones.
- **Portafolio** — cuentos, proyectos de aula, actividades y materiales didácticos, filtrables por categoría.
- **Habilidades** — metodologías y herramientas de trabajo.
- **Contacto** — correo, LinkedIn y ubicación.

## Tecnología

Página web estática de un solo archivo (`index.html`), sin dependencias ni proceso de compilación:

- HTML, CSS y JavaScript puro (vanilla).
- Tipografías de Google Fonts.
- Alojada con [GitHub Pages](https://pages.github.com/).

Las imágenes del portafolio se encuentran en la carpeta `img/`.

## Estructura del repositorio

```
.
├── index.html   # Página completa (contenido, estilos y lógica)
├── img/         # Fotos de proyectos y avatar
└── README.md    # Este archivo
```

## Uso en local

Al ser un sitio estático, basta con abrir `index.html` en el navegador. Para evitar restricciones al cargar imágenes, se puede servir con un servidor local:

```bash
python3 -m http.server
```

Luego abrir <http://localhost:8000> en el navegador.

## Edición del contenido

Todo el contenido vive en `index.html`, dentro de variables al inicio del `<script>`:

- `CONTENT` — textos de cada sección.
- `JOBS` — experiencia profesional.
- `EDU` — formación y certificaciones.
- `PROJECTS` — proyectos del portafolio y sus imágenes.

---

© 2026 Nadia Monge · Portafolio de Educación Infantil
