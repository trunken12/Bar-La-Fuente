# Bar La Fuente

Sitio web de un bar-restaurante desarrollado como proyecto práctico del certificado profesional de Desarrollo de Aplicaciones con Tecnologías Web (IFCD0210).

El objetivo es crear una página web accesible, intuitiva y adaptable a diferentes dispositivos, que permita consultar la oferta gastronómica y los servicios del establecimiento.

## Tecnologías utilizadas

- HTML5: estructura semántica del sitio web.
- CSS3: diseño y presentación visual.
- Flexbox: distribución y alineación de elementos.
- CSS Grid: organización de contenidos.
- Responsive Design: adaptación a diferentes pantallas.
- Git: control de versiones.
- GitHub: alojamiento del repositorio.
- Visual Studio Code: editor de código.

## Cómo visualizar el proyecto

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir el archivo `index.html` en un navegador.

También se puede utilizar la extensión Live Server de Visual Studio Code.

## Estructura del proyecto

```text
bar-la-fuente/
├── index.html
├── carta.html
├── menu-del-dia.html
├── bebidas.html
├── alergenos.html
├── eventos.html
├── reservas.html
├── trabaja.html
├── contacto.html
├── faq.html
├── aviso-legal.html
├── css/
│   └── estilos.css
└── README.md
```

## Funcionalidades

- Navegación entre las diferentes páginas.
- Consulta de la carta y el menú del día.
- Información sobre bebidas y alérgenos.
- Información sobre eventos.
- Formulario de reservas.
- Formulario de empleo.
- Información de contacto.
- Preguntas frecuentes.
- Galería de imágenes adaptable.
- Contenido multimedia.
- Tablas adaptables a diferentes pantallas.

## Decisiones técnicas

Se ha elegido HTML5 y CSS3 propio, sin frameworks, para tener un mayor control sobre el diseño y comprender los fundamentos del desarrollo web.

Se utilizan Flexbox, CSS Grid y media queries para adaptar la distribución del contenido a diferentes dispositivos.

## Accesibilidad y control de calidad

El proyecto contempla los siguientes objetivos:

- Uso de etiquetas HTML semánticas.
- Textos alternativos en imágenes.
- Etiquetas asociadas a los campos de los formularios.
- Navegación mediante teclado.
- Contraste adecuado de colores.
- Compatibilidad con diferentes navegadores.

## Auditoría de calidad con Lighthouse

Se ha realizado una auditoría inicial de la página principal
y se han aplicado mejoras de rendimiento, accesibilidad y SEO.

| Categoría        | Antes | Después |
| ---------------- | ----: | ------: |
| Rendimiento      |    75 |     100 |
| Accesibilidad    |   100 |     100 |
| Buenas prácticas |    92 |      92 |
| SEO              |    91 |     100 |

### Mejoras implementadas

- Optimización de imágenes.
- Conversión de imágenes al formato WebP.
- Carga diferida mediante lazy loading.
- Priorización de la imagen principal.
- Incorporación de metadescripción.
- Mejora de la navegación mediante teclado.
- Implementación de indicadores de foco visible.

Auditoría realizada el 2 de diciembre de 2026
sobre index.html en un entorno local.

## Estado del proyecto

- [x] Estructura HTML.
- [x] Diseño CSS.
- [x] Flexbox y CSS Grid.
- [x] Diseño responsive.
- [ ] Revisión de accesibilidad.
- [ ] Auditoría con Lighthouse.
- [ ] Validación HTML y CSS.
- [ ] Pruebas en diferentes navegadores.
- [ ] Publicación en GitHub Pages.

## Demo online

Pendiente de publicación en GitHub Pages.

## Autor

- Nombre del desarrollador.

## Contexto académico

- Centro: CMICE Getafe.
- Certificado: IFCD0210.
- Módulo: MF0491_3.
- Unidad formativa: UF1841.
- Curso académico: 2026-2027.
