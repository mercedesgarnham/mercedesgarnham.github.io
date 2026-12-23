# mercedesgarnham.github.io

Sitio personal bilingüe (ES/EN) hecho con [Hugo](https://gohugo.io), sin temas externos. Se publica solo en GitHub Pages con cada push a `main`.

## Cómo agregar contenido

| Sección | Dónde | Qué hacer |
|---|---|---|
| Blog / actividades | `content/es/blog/` y `content/en/blog/` | Crear una carpeta con un `index.md` por idioma. Usar el mismo `translationKey` en las dos versiones. |
| Charlas y pósters | `data/talks.yaml` | Copiar un bloque. Los PDFs van en `static/files/talks/` y se enlazan como `files/talks/archivo.pdf`. |
| Publicaciones | `data/publications.yaml` | Copiar un bloque con título, autores, revista, año y DOI. |
| Cursos dictados | `data/teaching.yaml` | Un bloque por curso, con el link al video. |
| Certificaciones | `data/certifications.yaml` | Un bloque por curso tomado; el certificado en `static/files/certificates/`. |
| Proyectos | `data/projects.yaml` | Proyectos destacados. Los repos públicos de GitHub se listan solos. |
| Perfil | `content/*/_index.md`, `data/profile.yaml`, `hugo.toml` | Bio, intereses, formación y redes. CV en `static/files/cv.pdf`. |

Los campos que terminan en `_es` / `_en` son el texto en cada idioma.

## Ver el sitio en tu compu

```bash
hugo server
```
