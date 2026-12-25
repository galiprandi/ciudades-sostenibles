# ADR.md

## ADR-001 — GitHub Pages + Jekyll como plataforma única

- **Status:** Accepted
- **Contexto:** el repo tuvo un intento de pipeline Parcel/npm (`src/index.md`) nunca completado; las devDeps npm quedaron sin uso real.
- **Decisión:** el sitio se sirve exclusivamente vía GitHub Pages (Jekyll, tema cayman) desde `master`. npm queda solo para tooling futuro.
- **Consecuencias:** no hay build propio; `package.json` scripts legados no funcionan. Plugins declarados en `_config.yml` (`optional-front-matter`, `default-layout`, `seo-tag`, `titles-from-headings`) replican el set que Pages activa por defecto, permitiendo builds locales fieles.

## ADR-002 — Contenido sin front matter

- **Status:** Accepted
- **Contexto:** todos los `.md` se escribieron sin front matter YAML.
- **Decisión:** mantenerlos así; `jekyll-optional-front-matter` + `jekyll-default-layout` + `jekyll-titles-from-headings` les dan render, layout `default` y título desde el H1.
- **Consecuencias:** links internos deben usar la extensión `.html` destino; agregar una página = crear `.md` sin config extra.

## ADR-003 — Eliminación del toolchain npm legado y gate de CI/CD

- **Status:** Accepted
- **Date:** 2026-12-25
- **Contexto:** `package.json`/`package-lock.json` eran restos de un pipeline Parcel nunca completado (ADR-001); sus devDeps (`cssnano`, `marked`) acumulaban vulnerabilidades y PRs de dependabot sin que el sitio las usara. Además `jekyll-optional-front-matter` publicaba los `.md` internos de contexto (`AGENTS`, `ADR`, `DESIGN`) como páginas HTML públicas.
- **Decisión:** eliminar el toolchain npm completo (sin reemplazo: el sitio es 100% Jekyll), excluir los `.md` internos del build vía `exclude` en `_config.yml`, rescatar la licencia MIT de `borrar/` a la raíz y eliminar ese directorio de backup, y gatear `master` con CI (build Jekyll idéntico a Pages + html-proofer de links internos + gitleaks) mediante branch protection.
- **Consecuencias:** no hay superficie npm que auditar ni PRs de dependabot; el contenido interno deja de publicarse; todo cambio al sitio requiere PR con checks verdes antes de que Pages lo despliegue.

