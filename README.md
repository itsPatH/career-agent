# career-agent
<<<<<<< HEAD

[🇺🇸 English](#english) | [🇪🇸 Español](#español)

---

<a name="english"></a>
# career-agent (English)

**Career Agent** (codename: **Polaris**) — an AI-powered Career Operating System for tech professionals.

Starting from a structured **master profile** (the single source of truth), the system analyzes job postings, calculates compatibility, and generates **truthful and personalized** resumes and cover letters — never making up information and always keeping the final decision with the user.

> **Status:** design phase (pre-code). The executable scope is the **30-day MVP**. See `docs/MVP_DEFINITION.md`.

## MVP in a sentence
A user structures their profile once and turns any job offer into a truthful, personalized, and exportable resume and cover letter, tracking the application.

### MVP Components (the only ones)
1. **Master Profile** — structured professional profile (source of truth).
2. **Job Analyzer** — converts a job offer into structured requirements.
3. **Match Engine** — explainable compatibility score + keyword coverage.
4. **Resume Generator** — truthful and tailored resume, exportable to PDF.
5. **Cover Letter Generator** — truthful and personalized letter.
6. **Application Tracker** — application logging and tracking.

Out of MVP (post-MVP / vision): Market Intelligence, Career Gap Analysis, Browser Extension, Assisted Apply, and Automation. Details in `docs/MVP_DEFINITION.md`.

## Non-negotiable principles
- **Truthfulness:** the system never invents experience, skills, education, or achievements.
- **Master Profile First:** everything is generated from the profile; the rest are projections.
- **Human In The Loop:** the user reviews and approves; nothing is applied to automatically.
- **Modularity** and **scalability** (ready to evolve into SaaS).

## Stack
FastAPI · PostgreSQL · SQLAlchemy 2 · Alembic · React · TypeScript · TailwindCSS · OpenAI API · Docker + Docker Compose.

## Repository structure
```text
career-agent/
├── README.md            # this file
├── docs/                # design documentation (see index below)
├── backend/             # FastAPI API (MVP)
├── frontend/            # React + TS + Tailwind (MVP)
├── extension/           # post-MVP placeholder (not built in the MVP)
└── .github/             # CI and templates
```

## Documentation (`docs/`)
| Document | Content |
|---|---|
| [PROJECT_BIBLE.md](docs/PROJECT_BIBLE.md) | Canonical vision, problem, principles, evolution to SaaS. |
| [MVP_DEFINITION.md](docs/MVP_DEFINITION.md) | Scope authority: what goes in and what stays out of the MVP. |
| [ROADMAP.md](docs/ROADMAP.md) | The 6 components, acceptance criteria, and milestones (DoD). |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | MVP architecture and repository structure. |
| [MASTER_PROFILE.md](docs/MASTER_PROFILE.md) | Conceptual model of the single source of truth. |
| [DOMAIN_MODEL.md](docs/DOMAIN_MODEL.md) | Bounded contexts and domain model. |
| [DECISIONS.md](docs/DECISIONS.md) | Technical decisions (ADRs). |
| [RISK_ANALYSIS.md](docs/RISK_ANALYSIS.md) | Technical, product, AI, and legal risks. |
| [CHANGELOG.md](docs/CHANGELOG.md) | Design and code evolution log. |

> **Priority:** for the next 30 days, where vision docs and MVP docs differ, **the MVP docs take precedence**.

## Getting started (when code exists)
```bash
docker compose up   # will spin up frontend + api + db
```

---

<a name="español"></a>
# career-agent (Español)

**Career Agent** (nombre en clave: **Polaris**) — un Sistema Operativo de Carrera Profesional impulsado por IA para profesionales tecnológicos.

A partir de un **perfil maestro** estructurado (la fuente única de verdad), el sistema analiza ofertas, calcula compatibilidad y genera CVs y cover letters **veraces y personalizados** — sin inventar nunca información y manteniendo siempre la decisión final en el usuario.

> **Estado:** fase de diseño (pre-código). El alcance ejecutable es el **MVP de 30 días**. Ver `docs/MVP_DEFINITION.md`.

## MVP en una frase
Un usuario estructura su perfil una vez y convierte cualquier oferta en un CV y una cover letter veraces, personalizados y exportables, registrando la postulación.

### Componentes del MVP (los únicos)
1. **Master Profile** — perfil profesional estructurado (fuente de verdad).
2. **Job Analyzer** — convierte una oferta en requisitos estructurados.
3. **Match Engine** — score de compatibilidad explicable + cobertura de keywords.
4. **Resume Generator** — CV veraz y adaptado, exportable a PDF.
5. **Cover Letter Generator** — carta veraz y personalizada.
6. **Application Tracker** — registro y seguimiento de postulaciones.

Fuera del MVP (post-MVP / visión): Market Intelligence, Career Gap Analysis, Browser Extension, Assisted Apply y Automation. Detalle en `docs/MVP_DEFINITION.md`.

## Principios no negociables
- **Veracidad:** el sistema nunca inventa experiencia, skills, estudios ni logros.
- **Master Profile First:** todo se genera desde el perfil; lo demás son proyecciones.
- **Human In The Loop:** el usuario revisa y aprueba; nada se postula solo.
- **Modularidad** y **escalabilidad** (preparado para evolucionar a SaaS).

## Stack
FastAPI · PostgreSQL · SQLAlchemy 2 · Alembic · React · TypeScript · TailwindCSS · OpenAI API · Docker + Docker Compose.

## Estructura del repositorio
```text
career-agent/
├── README.md            # este archivo
├── docs/                # documentación de diseño (ver índice abajo)
├── backend/             # API FastAPI (MVP)
├── frontend/            # React + TS + Tailwind (MVP)
├── extension/           # placeholder post-MVP (no se construye en el MVP)
└── .github/             # CI y plantillas
```

## Documentación (`docs/`)
| Documento | Contenido |
|---|---|
| [PROJECT_BIBLE.md](docs/PROJECT_BIBLE.md) | Visión canónica, problema, principios, evolución a SaaS. |
| [MVP_DEFINITION.md](docs/MVP_DEFINITION.md) | Autoridad de alcance: qué entra y qué queda fuera del MVP. |
| [ROADMAP.md](docs/ROADMAP.md) | Los 6 componentes, criterios de aceptación e hitos (DoD). |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arquitectura del MVP y estructura del repositorio. |
| [MASTER_PROFILE.md](docs/MASTER_PROFILE.md) | Modelo conceptual de la fuente única de verdad. |
| [DOMAIN_MODEL.md](docs/DOMAIN_MODEL.md) | Bounded contexts y modelo de dominio. |
| [DECISIONS.md](docs/DECISIONS.md) | Decisiones técnicas (ADRs). |
| [RISK_ANALYSIS.md](docs/RISK_ANALYSIS.md) | Riesgos técnicos, de producto, de IA y legales. |
| [CHANGELOG.md](docs/CHANGELOG.md) | Bitácora de evolución del diseño y del código. |

> **Prioridad:** para los próximos 30 días, donde los docs de visión y los del MVP difieran, **mandan los del MVP**.

## Cómo empezar (cuando exista código)
```bash
docker compose up   # levantará frontend + api + db
```
=======
Career Agent es una plataforma impulsada por IA que ayuda a profesionales tecnológicos a analizar ofertas laborales, adaptar CVs, generar cartas de presentación y gestionar postulaciones utilizando un perfil maestro verificable.
>>>>>>> 58c920503c7501a1d5a0d3d5e3f99b24e909fe5f
