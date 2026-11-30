# Kubernetes Visual

🇪🇸 Español · [🇺🇸 English](README.md)

Curso interactivo y visual de Kubernetes, en español e inglés. Cada concepto es un diagrama isométrico animado que avanzas paso a paso, con una terminal `kubectl` simulada, un simulador de caída de nodes (tumba nodes, vuelve en el tiempo, cambia los tiempos), simulacros de KCNA y KCSA y rutas para los exámenes CKA, CKAD y CKS.

**En línea:** https://hsitadm.github.io/kubernetes-visual/

Este repositorio es un fork de [andrentfs/kubernetes-visual](https://github.com/andrentfs/kubernetes-visual), de André Luiz, con el contenido traducido al español (en lugar del portugués). Ver [LICENSE-CONTENT.md](LICENSE-CONTENT.md).

![Lección “Cuando se cae un node” servida por el contenedor de preview](docs/img/preview-docker.png)

## Desarrollo (Docker)

El desarrollo está orientado a Docker ([ADR-001](docs/adr/ADR-001-docker-first.md)): solo necesitas Docker y `make`.

```bash
make up        # sitio en http://localhost:8082 — lee los archivos de la carpeta: edita y recarga
make test      # pruebas unitarias + paridad ES/EN + E2E (Playwright/Chromium)
make shell     # terminal dentro del contenedor de desarrollo
make preview   # imagen cerrada, igual a lo que se publica, en http://localhost:8081
make down      # detiene todo
```

**En Windows** (sin `make`), usa los comandos de Docker Compose directamente:

```powershell
docker compose up site                                    # http://localhost:8082
docker compose --profile dev run --rm dev npm test        # pruebas
docker compose --profile preview up --build preview       # http://localhost:8081
```

También puedes correr solo una parte: `make test-unit`, `make test-i18n`, `make test-e2e`. `make pages` regenera las páginas estáticas por lección y el sitemap. `make manifests` valida los YAML de las lecciones con kubeconform (también corre en el CI).
Si cambias el `package.json`, corre `make clean` para recrear el volumen de `node_modules`.

| Contenedor | Imagen | Uso |
|---|---|---|
| `site` | `nginx:1.27-alpine` | Sirve la carpeta sin caché (desarrollo) |
| `dev` | `docker/Dockerfile.dev` (base `mcr.microsoft.com/playwright:v1.63.0-noble`) | Pruebas y herramientas |
| `preview` | `Dockerfile` (nginx + archivos del sitio) | Revisar antes de publicar |

### Pruebas

| Suite | Dónde | Qué verifica |
|---|---|---|
| Unitarias | `tests/unit/` (`node:test`) | Motor de la terminal simulada; motor de simulación y modelo de caída de node; datos de certificación; SEO; escenas × textos; páginas por lección actualizadas; revisión rápida de los YAML |
| Manifiestos (CI) | `tests/tools/extract-manifests.mjs` + kubeconform | Los 28 YAML de ejemplo contra el esquema de la versión de referencia ([ADR-006](docs/adr/ADR-006-kubeconform.md)) |
| Enlaces (CI) | lychee | Enlaces de los documentos `.md` |
| Paridad ES/EN | `tests/tools/i18n-parity.mjs` | Mismas claves, lecciones, pasos, campos y leyendas en los dos idiomas |
| E2E | `tests/e2e/` (Playwright) | Todos los pasos en los dos idiomas sin errores y sin flechas atravesando bloques; terminal; pestañas CKA/CKAD/CKS; idioma; teclado; layout de escritorio y celular |

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html` | Estructura de la página y orden de carga de los scripts |
| `css/app.css` | Estilos |
| `data/scenes.js` | Escenas de cada lección (iguales en los dos idiomas) |
| `data/certs.js` | Dominios y competencias CKA/CKAD/CKS |
| `i18n/es.js`, `i18n/en.js` | Textos (solo se descarga el idioma en uso) |
| `i18n/labels.js` | Etiquetas de los diagramas, en los dos idiomas ([ADR-003](docs/adr/ADR-003-lazy-language.md)) |
| `leccion/`, `en/lesson/` | Páginas estáticas por lección, generadas por `scripts/gen-lesson-pages.mjs` ([ADR-005](docs/adr/ADR-005-lesson-pages.md)) |
| `js/geometry.js` · `content.js` · `renderer.js` · `ui.js` | Motor isométrico e interfaz ([ADR-002](docs/adr/ADR-002-file-structure.md)) |
| `js/quiz/`, `data/quiz/` | Simulacros KCNA y KCSA, cargados bajo demanda |
| `js/sim/` | Simuladores, cargados bajo demanda: `engine.js` (reloj, [ADR-004](docs/adr/ADR-004-simulation-engine.md)), `nodefail.js` (modelo), `ui.js` (pantalla) |
| `js/term/` | Terminal `kubectl` simulada: `lessons.js` (datos por lección), `files.js` (YAML), `engine.js` (intérprete) |

El sitio también abre directo desde el disco (`index.html`), sin servidor.

## Publicación

GitHub Pages publica la raíz de la rama `main`. El sitio es estático y no tiene etapa de build. `package.json`, `tests/`, `docker/` y `Makefile` son solo para desarrollo.

## Documentación

- [Arquitectura](docs/ARCHITECTURE.md) · [ADRs](docs/adr/) · [Plan de implementación](docs/IMPLEMENTATION_PLAN.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)
- [Cómo crear una lección](docs/guides/NEW_LESSON.md) · [Cómo hacer diagramas y animaciones](docs/guides/ANIMATIONS.md)
- [Cómo contribuir](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Seguridad](SECURITY.md)
- [Mediciones de Lighthouse](docs/lighthouse/README.md)

La documentación técnica de `docs/` sigue en portugués, como en el proyecto original.

## Licencia

Código bajo [MIT](LICENSE). Contenido didáctico (textos, escenas, ejemplos e imágenes) bajo [CC BY 4.0](LICENSE-CONTENT.md): “Kubernetes Visual, por André Luiz — <https://github.com/andrentfs/kubernetes-visual>”, traducido al español en este fork.
Kubernetes® es una marca registrada de The Linux Foundation; este proyecto es independiente y no tiene vínculo con la CNCF ni con la Linux Foundation.
