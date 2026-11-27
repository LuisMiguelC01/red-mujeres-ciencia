<div align="center">

# 👩‍🔬 Red de Mujeres en la Ciencia — Portal Web Institucional

**Portal web responsivo y galería multimedia creado para visibilizar la participación, el liderazgo y las vivencias de niñas y mujeres en áreas STEM en articulación con instituciones de educación superior.**

### 🌐 [Ver Sitio Oficial en Producción (UNIAJC)](https://cygnus.uniajc.edu.co/red-de-mujeres-en-la-ciencia/) · [Demo Espejo (GitHub Pages)](https://luismiguelc01.github.io/red-mujeres-ciencia/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📌 Sobre el Proyecto

**Red de Mujeres en la Ciencia** es un sitio web institucional desplegado en producción sobre el servidor de la **Institución Universitaria Antonio José Camacho (UNIAJC)**. Su propósito es conectar universidades, docentes, estudiantes universitarias y estudiantes de educación media para impulsar vocaciones científicas y reducir brechas de género en ciencia, tecnología, ingeniería y matemáticas (STEM).

El portal combina **HTML5 semántico**, **Bootstrap 5** y una hoja de estilos personalizada en **CSS3** (`css/styles.css`), priorizando accesibilidad (`aria-*`, `:focus-visible`, soporte a `prefers-reduced-motion`), carga progresiva de recursos (`loading="lazy"` y `preload="metadata"`) y adaptación fluida entre escritorio y dispositivos móviles.

---

## 📸 Capturas de Pantalla

### Vista Web / Escritorio
| Portada Principal (Web) | Voces que Inspiran — Reels (Web) |
| :---: | :---: |
| <img src="docs/screenshots/web-inicio.png" width="440" alt="Portada web de Red de Mujeres en la Ciencia" /> | <img src="docs/screenshots/web-vivencias.png" width="440" alt="Galería de videos Voces que Inspiran en escritorio" /> |

### Experiencia Móvil (Diseño Responsivo)
| Vista Móvil — Portada | Vista Móvil — Universidades Participantes |
| :---: | :---: |
| <img src="docs/screenshots/movil-inicio.png" width="260" alt="Vista móvil de la portada" /> | <img src="docs/screenshots/movil-universidades.png" width="260" alt="Vista móvil de universidades aliadas" /> |

---

## ✨ Funcionalidades y Secciones Principales

- **🧭 Navegación Fija y Fluida:** Barra `sticky-top` con menú colapsable para móviles, desplazamiento suave (`scroll-behavior: smooth`) y anclas ajustadas con `scroll-margin-top`.
- **🎯 Presentación e Identidad Institucional:** Hero de alto impacto visual con tipografía fluida (`clamp()`), sección **Sobre la iniciativa** y bloque de enfoque en tres pilares (*Articulación*, *Inspiración* y *Proyección*).
- **📅 Actividades con Modales Interactivos:** Tarjetas de proyectos (*Formación STEM*, *Encuentros de liderazgo* y *Redes de apoyo y mentoría*) con ventanas modales nativas de Bootstrap 5 sin JavaScript adicional.
- **🎥 Galería "Voces que Inspiran" (Formato Reel 9:16):** Cinco cápsulas testimoniales de estudiantes y docentes reproducidas de forma nativa en `<video>` con carga bajo demanda (`preload="metadata"` y `playsinline`).
- **🏛️ Red de Universidades Participantes:** Vitrina responsiva con la identidad institucional de las cinco entidades aliadas:
  - Institución Universitaria Antonio José Camacho (**UNIAJC**)
  - Universidad Libre Seccional Cali
  - Unidad Central del Valle del Cauca (**UCEVA**)
  - Institución Universitaria Colegio Mayor del Cauca (**UNIMAYOR**)
  - Institución Universitaria Técnica para el Desarrollo Profesional (**IUtede**)
- **♿ Accesibilidad y Rendimiento:** Etiquetas semánticas (`header`, `main`, `section`, `article`, `figure`, `footer`), atributos ARIA, indicadores visibles de foco por teclado y desactivación automática de animaciones según preferencias del sistema.

---

## 🛠️ Stack Tecnológico

| Tecnología | Propósito en el proyecto |
| :--- | :--- |
| **HTML5** | Maquetación semántica, reproductores de video nativos, modales declarativos y carga diferida de imágenes. |
| **CSS3 (`css/styles.css`)** | Sistema de variables CSS, diseño visual institucional, tarjetas 9:16 tipo *reel* y reglas responsivas. |
| **Bootstrap 5 & Bootstrap Icons** | Rejilla adaptable (`row-cols-*`), barra de navegación móvil, tarjetas, modales interactivos e iconografía. |
| **Servidor Institucional UNIAJC & GitHub Pages** | Publicación oficial en producción (`.edu.co`) y despliegue espejo estático con HTTPS desde `main`. |

---

## 📂 Estructura del Proyecto

```text
red-mujeres-ciencia/
├── index.html                                     # Documento principal del portal web
├── README.md                                      # Documentación del proyecto
├── .gitignore                                     # Exclusión de archivos temporales del sistema
├── css/
│   └── styles.css                                 # Hoja de estilos personalizada y media queries
├── docs/
│   └── screenshots/                               # Capturas Web y Móvil para este README
└── assets/
    ├── img/                                       # Fotografías de portada y actividades (img1–img5.jpeg)
    ├── logos/                                     # Logos de la Red y universidades aliadas
    │   ├── logo.png
    │   ├── logo_uniajc.png
    │   ├── logo_unilibre.png
    │   ├── logo_uceva.png
    │   ├── logo_unimayor.png
    │   └── logo_iutede.png
    └── videos/                                    # Cápsulas testimoniales en formato MP4
        ├── video_porque_volverias_ingeniera.mp4
        ├── video_uniajc_tania.mp4
        ├── vivencia_unilibre_2.mp4
        ├── vivencia_unilibre_3.mp4
        └── vivencias_uniajc_1.mp4
```

---

## 🚀 Ejecución Local

No requiere instalación de dependencias ni compilación previa:

```bash
git clone [https://github.com/LuisMiguelC01/red-mujeres-ciencia.git](https://github.com/LuisMiguelC01/red-mujeres-ciencia.git)
cd red-mujeres-ciencia
```

Abre `index.html` directamente en tu navegador o ejecútalo con la extensión **Live Server** en Visual Studio Code.

---

## 👨‍💻 Autor y Contacto

Desarrollado por **Luis Miguel Canchimbo Gómez** — Estudiante de Ingeniería de Sistemas.

[![GitHub](https://img.shields.io/badge/GitHub-LuisMiguelC01-181717?style=flat-square&logo=github)](https://github.com/LuisMiguelC01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/luis-miguel-canchimbo/)
