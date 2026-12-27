# Portafolio Digital de WebMapping

Portafolio académico desarrollado con HTML, CSS y JavaScript para presentar resultados de prácticas de Tecnologías de la Información Geográfica (TIG). El sitio reúne mapas interactivos, documentos PDF, tablas y representaciones gráficas relacionadas con datos climáticos, incendios, vegetación y movilidad urbana.

## Contenido

El sitio incluye las siguientes secciones:

- Captura inicial de una práctica de TIG.
- Mapas de temperaturas y precipitaciones.
- Visualización de zonas válidas.
- Mapa de severidad de incendios.
- Tabla y gráfica de resultados de rendimiento.
- Mapas de accidentes y contenedores en Madrid.
- Índices de vegetación SAVI y EVI.
- Evolución de la vegetación a partir de datos geoespaciales.

## Requisitos

No se requieren dependencias ni un gestor de paquetes. Para visualizar el proyecto únicamente se necesita un navegador web moderno.

## Uso

Abra `index.html` directamente desde el navegador o publique el repositorio mediante GitHub Pages.

Para utilizar un servidor local, ejecute desde la raíz del proyecto:

```bash
python3 -m http.server 8000
```

Después, acceda a `http://localhost:8000/` en el navegador.

## Estructura del repositorio

```text
.
├── index.html          Página principal y navegación del portafolio
├── estilos.css         Estilos y adaptación responsive
├── img/                Imágenes y gráficas utilizadas por el sitio
└── docs/               Mapas interactivos, PDF y archivos geográficos
```

## Publicación

El proyecto puede publicarse con GitHub Pages:

1. Acceda a **Settings** del repositorio.
2. Entre en la sección **Pages**.
3. Seleccione la rama `main` y la carpeta raíz `/ (root)`.
4. Guarde la configuración y utilice la URL proporcionada por GitHub.
