# CIRAS-AI website

Static bilingual website for CIRAS-AI.

- `/index.html`: Spanish landing page
- `/en/index.html`: English landing page
- `/legacy/`: archived CIRAS website
- `/assets/css/ciras-ai.css`: project-specific styles
- `/images/`: optimized public images and logos

Serve locally from this directory with:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`, `/en/`, and `/legacy/`.


## Noticias con galería

La noticia `news/primer-ano-ciras-ai-2026.html` y su versión inglesa en `en/news/` incorporan diez fotografías. Las imágenes optimizadas y miniaturas están en `images/news/primer-ano-2026/`. La galería usa los estilos compartidos de `assets/css/ciras-ai.css` y `assets/js/news-gallery.js`: permite ampliar, avanzar/retroceder con las flechas y cerrar con Escape. Sin JavaScript, los enlaces abren las fotografías.

Las fechas y pies de foto se mantienen descriptivos. La nota distingue los avances realizados en 2026 de las propuestas de formación en IA, ampliación de cómputo y futura instalación itinerante.
