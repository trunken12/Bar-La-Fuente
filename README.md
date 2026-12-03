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

| Criterio                | CSS propio          | Bootstrap                    | Tailwind CSS                 |
| ----------------------- | ------------------- | ---------------------------- | ---------------------------- |
| Velocidad de desarrollo | Media               | Alta                         | Alta con experiencia         |
| Control del diseño      | Alto                | Medio                        | Alto                         |
| Peso                    | Reducido            | Mayor si se importa completo | Variable según configuración |
| Curva de aprendizaje    | Fundamentos de CSS  | Media                        | Media                        |
| Mantenimiento           | Organización manual | Componentes reutilizables    | Clases de utilidad           |

Se ha elegido CSS propio para comprender los fundamentos
del diseño web, controlar los estilos y evitar dependencias
externas innecesarias.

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

## Auditoría con axe DevTools

- 11 páginas analizadas.
- 10 páginas sin incidencias automáticas.
- 3 incidencias externas en el reproductor de YouTube.
- Corrección del acceso mediante teclado a las tablas.
- Incidencias externas documentadas en la Issue #1.

Estándar de análisis: WCAG 2.1 AA.

## Compatibilidad con navegadores

| Navegador       | Resultado |
| --------------- | --------- |
| Google Chrome   | Correcto  |
| Safari          | Correcto  |
| Mozilla Firefox | Correcto  |
| Móvil real      | Correcto  |

En Safari se ha comprobado la navegación por teclado
activando la opción de tabulación de todos los elementos.

## Validación del código

- 11 archivos HTML validados con el W3C.
- Hoja de estilos CSS validada con el W3C.
- 0 errores de validación.

## Estado del proyecto

- [x] Estructura HTML.
- [x] Diseño CSS.
- [x] Flexbox y CSS Grid.
- [x] Diseño responsive.
- [x] Revisión de accesibilidad.
- [x] Auditoría con Lighthouse.
- [x] Auditoría con axe DevTools.
- [x] Validación HTML y CSS.
- [x] Pruebas en diferentes navegadores.
- [x] Prueba en móvil real.
- [x] Refactorización CSS.
- [x] Publicación en GitHub Pages.

## Demo online

[Visitar Bar La Fuente](https://trunken12.github.io/Bar-La-Fuente/)

## Autor

- [trunken12](https://github.com/trunken12)
- Estudiante de Desarrollo de Aplicaciones con Tecnologías Web.
- CMICE Getafe.

## Contexto académico

- Centro: CMICE Getafe.
- Certificado: IFCD0210.
- Módulo: MF0491_3.
- Unidad formativa: UF1841.
- Curso académico: 2026-2027.
