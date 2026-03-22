# 🎨 Aplicaciones Digitales Educativas I+II — PWA Unificada `v1`

> Plataforma web progresiva (PWA) que integra ambas asignaturas **ADE I y ADE II**  
> Licenciatura en Informática · 3er Año · Plan E · Curso 2025-2026  
> Universidad de Informática "Jesús Montané Oropesa" (UIJ)

---

## 📋 Descripción general

Aplicación web progresiva (PWA) que integra en una sola plataforma el contenido de las dos asignaturas del bloque de Aplicaciones Digitales Educativas: ADE I (medios estáticos y organización de la información) y ADE II (medios dinámicos e integración multimedia). La app permite alternar entre ambas asignaturas desde cualquier módulo mediante un selector persistente.

> **Nota:** También existen versiones independientes de cada asignatura (`ade1` y `ade2`) para quienes prefieran instalarlas por separado. Esta versión unificada es útil para docentes que imparten ambas o para estudiantes que quieren tener todo en una sola app.

---

## 🎯 Datos académicos

| Campo | Valor |
|---|---|
| **Asignaturas** | ADE I — Medios Estáticos · ADE II — Medios Dinámicos |
| **Año académico** | 3er Año, Grupo único |
| **Carrera** | Licenciatura en Informática |
| **Plan de estudios** | Plan E |
| **Institución** | UIJ "Jesús Montané Oropesa" |
| **Profesor** | Ricardo Castillo Valdés |
| **Curso** | 2025-2026 |
| **Horas totales** | 68 horas (34h ADE I + 34h ADE II) |

---

## 🗂️ Programa cubierto

### ADE I — Medios Estáticos y Organización de la Información *(34 horas)*

| Tema | Título | Horas | Sesiones |
|---|---|---|---|
| 1 | Introducción a los Sistemas de Aplicación y la Información Digital | 4h | 1 Conf + 1 Taller |
| 2 | El Texto Digital y los Recursos Esquemáticos | 8h | 1 Conf + 3 Talleres |
| 3 | La Imagen Digital: Bitmap y Vectorial | 8h | 1 Conf + 3 Talleres |
| 4 | Fundamentos de la Animación Educativa | 6h | 1 Conf + 2 Talleres |
| 5 | Proyecto Final Integrador ADE I | 8h | 1 Conf + 3 Tutorías |

### ADE II — Medios Dinámicos e Integración Multimedia *(34 horas)*

| Tema | Título | Horas | Sesiones |
|---|---|---|---|
| 1 | El Sonido Digital en Entornos Educativos | 6h | 1 Conf + 2 Talleres |
| 2 | Producción de Video Educativo I: Captura y Planificación | 6h | 1 Conf + 2 Talleres |
| 3 | Producción de Video Educativo II: Edición y Postproducción | 8h | 1 Conf + 3 Talleres |
| 4 | Presentaciones Multimedia y su Integración | 6h | 1 Conf + 2 Talleres |
| 5 | Proyecto Final Integrador ADE II | 8h | 1 Conf + 3 Tutorías |

---

## 📱 Módulos de la aplicación

Todos los módulos tienen un selector **ADE I / ADE II** para alternar entre asignaturas.

### 🏠 Inicio
Tarjetas de presentación de ADE I y ADE II con acceso directo a cada asignatura. Panel de estadísticas globales: 2 asignaturas, 24 documentos, 68 horas totales.

### 📖 Teoría
5 temas expandibles por asignatura (10 en total). Cada tema muestra las conferencias y talleres con sus puntos de contenido detallados.

### 🎯 Ejercicios
Banco de **50 ejercicios** distribuidos en los 5 temas de cada asignatura (25 por asignatura). Sesiones aleatorias de 12 preguntas. Tipos: opción múltiple, verdadero/falso y completar. Retroalimentación inmediata con explicación.

### 📁 Materiales
24 documentos PDF descargables con doble filtro (asignatura + tipo):

| Asignatura | Conf. | Talleres | Glosario | Total |
|---|---|---|---|---|
| ADE I | 5 | 9 | — | 14 |
| ADE II | 5 | 4 | — | 9 |
| Compartido | — | — | 1 | 1 |
| **Total** | **10** | **13** | **1** | **24** |

Filtros disponibles: Todos · Conferencias · Talleres · Glosario

### 🔧 Herramientas
12 fichas de herramientas de producción de medios digitales con detalle al tocar:

**ADE I:** GIMP · Inkscape · CmapTools · draw.io · Canva · Pencil2D  
**ADE II:** Audacity · OBS Studio · DaVinci Resolve · OpenShot · PowerPoint · Genially

Cada ficha incluye: descripción, uso educativo recomendado, formatos soportados, ventajas y consideraciones.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 / CSS3 / JavaScript (vanilla) | Aplicación completa sin frameworks |
| Playfair Display + Outfit + Syne Mono | Tipografías (Google Fonts) |
| Web App Manifest | Instalación como PWA |
| Service Worker | Modo offline y caché |
| Base64 | 24 PDFs embebidos en el HTML |
| Blob URL API | Visualización y descarga de PDFs |
| ReportLab (Python) | Generación de los 24 PDFs del material didáctico |

---

## 📂 Estructura del repositorio

```
ade/
├── index.html          # Aplicación completa (299 KB, autocontenida)
├── manifest.json       # Manifiesto PWA
├── sw.js               # Service Worker para modo offline
├── icons/              # Iconos PWA (8 resoluciones)
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png
│   ├── icon-384x384.png
│   └── icon-512x512.png
└── README.md
```

> **Nota:** Los 24 PDFs están embebidos en base64 dentro de `index.html`. La aplicación es completamente autocontenida.

---

## 🚀 Despliegue

### GitHub Pages
```
Settings → Pages → Branch: main → / (root) → Save
URL: https://usuario.github.io/ade/
```

### Netlify
Arrastrar la carpeta `ade/` al panel de [netlify.com](https://netlify.com).

### Servidor local
```bash
python -m http.server 8080
```

---

## 📲 Instalación en Android

Chrome → URL de la app → Banner *"Añadir a pantalla de inicio"* → Instalar.

---

## 🔗 Apps relacionadas

| Repositorio | Descripción |
|---|---|
| [`ade1`](../ade1/) | ADE I independiente — diseño editorial ámbar/coral |
| [`ade2`](../ade2/) | ADE II independiente — diseño audiovisual teal/cyan |
| Esta app | ADE I + II unificadas — recomendada para el docente |

---

## 📄 Licencia y uso

Recurso educativo de libre uso para fines académicos.  
Desarrollado con fines docentes para la UIJ "Jesús Montané Oropesa".

---

*Generado con asistencia de Claude (Anthropic) · Marzo 2026*
