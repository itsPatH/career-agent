# ARCHITECTURE.md

> **Arquitectura del MVP de 30 días de Career OS (Polaris).**
> Versión deliberadamente simple: lo mínimo para entregar los 6 componentes del `ROADMAP.md` con veracidad. Las decisiones avanzadas del producto completo (arquitectura hexagonal por dominio, eventos, embeddings, Veracity Guard automático, multi-tenancy, extensión) están **fuera del MVP** — ver `MVP_DEFINITION.md` y `DECISIONS.md`.

---

## 1. Principios de arquitectura del MVP

1. **Simple sobre sofisticado.** Layering ligero (API → servicios → repositorios), no hexagonal completo. Se introduce una sola abstracción (un puerto) y es para el cliente de IA, para poder testear sin llamar al modelo real.
2. **El perfil es el centro.** Todos los servicios consumen el Master Profile como entrada; ninguno es fuente alternativa de hechos del usuario.
3. **Veracidad por construcción, barata.** Generación restringida + provenance-lite + revisión humana (ver §5). No hay verificador automático de implicación factual en el MVP.
4. **Monolito modular.** Un solo backend, módulos por área (profile, jobs, match, documents, applications). Sin microservicios, sin colas, sin worker.
5. **HITL explícito.** El usuario revisa y aprueba CV/carta antes de exportar o marcar como enviada. Nada se envía a terceros automáticamente (el MVP no postula).

## 2. Vista de contenedores (lo que existe en el MVP)

```
┌─────────────┐        ┌──────────────────────────┐        ┌──────────────┐
│  Web App     │  REST  │        Backend            │  HTTP  │  OpenAI API   │
│ React + TS   │ ─────► │        FastAPI            │ ─────► │  (LLM)        │
│ Tailwind     │        │  api · servicios · repos  │        └──────────────┘
└─────────────┘        │        + cliente IA        │
                       └─────────────┬─────────────┘
                                     │ SQLAlchemy 2
                                     ▼
                            ┌──────────────┐
                            │ PostgreSQL    │  (Alembic para migraciones)
                            └──────────────┘
```

Tres servicios en Docker Compose: `frontend`, `api`, `db`. **No** hay worker, cache, vector store ni extensión.

## 3. Backend — layering ligero

```
┌────────────────────────────────────────────────────────┐
│ API (FastAPI)                                            │
│  routers · schemas Pydantic · validación · errores       │
├────────────────────────────────────────────────────────┤
│ Servicios (casos de uso)                                 │
│  profile · jobs · match · documents · applications        │
│  contienen la lógica; orquestan repos y cliente de IA     │
├────────────────────────────────────────────────────────┤
│ Repositorios                                             │
│  acceso a datos con SQLAlchemy 2                          │
├────────────────────────────────────────────────────────┤
│ Modelos (SQLAlchemy) + cliente IA (detrás de un puerto)  │
└────────────────────────────────────────────────────────┘
```

Reglas mínimas que sí mantenemos (para no crear deuda desde el día uno):
- **Los routers no contienen lógica de negocio**; delegan en servicios.
- **Los servicios no construyen SQL**; usan repositorios.
- **El cliente de IA está detrás de un puerto** (`LLMClient`) con un *fake* para tests; el resto del código no importa el SDK de OpenAI directamente.
- **Todo cambio de esquema es una migración Alembic**; cero cambios manuales.

> Lo que **no** hacemos en el MVP: puertos/adapters para cada dependencia, eventos de dominio, CQRS, inyección de dependencias elaborada. Si un módulo crece, se refactoriza entonces.

## 4. Módulos del backend (uno por componente del MVP)

| Módulo | Componente | Responsabilidad |
|---|---|---|
| `profile` | F1 Master Profile | CRUD del perfil, normalización de skills (mapa de alias), validaciones. |
| `jobs` | F2 Job Analyzer | Parse de oferta → JSON estructurado, normalización, almacenamiento. |
| `match` | F3 Match Engine | Solapamiento determinista, score+sub-scores, keyword coverage, explicación. |
| `documents` | F4/F5 Resume + Cover Letter | Generación restringida, provenance-lite, export PDF. |
| `applications` | F6 Application Tracker | Postulación = oferta+match+documentos+estado+notas. |
| `shared` | — | Mapa de alias de skills (usado por `profile` y `jobs`). |
| `ai` | — | Cliente LLM (puerto + adapter OpenAI) y prompts como archivos versionados en git. |

## 5. IA en el MVP (mínima y veraz)

```
┌───────────────────────────────────────────────────────────┐
│ Módulo ai                                                  │
│                                                           │
│  LLMClient (puerto)  ──►  OpenAIAdapter   |   FakeLLM (tests)│
│                                                           │
│  Prompts: archivos versionados en git (no "registry")      │
│                                                           │
│  Dos usos:                                                 │
│   1) Parse de oferta  → salida estructurada (JSON+schema)  │
│   2) CV / Cover Letter → generación restringida + texto    │
│      de provenance (qué campos del perfil usó cada bullet) │
└───────────────────────────────────────────────────────────┘
```

Decisiones de IA del MVP:
- **Salida estructurada obligatoria** en el parse de oferta (JSON validado contra schema); si no valida, error, no datos corruptos.
- **Generación restringida** para documentos: el prompt recibe **solo** los hechos del perfil y prohíbe introducir información nueva.
- **Provenance-lite**: el modelo lista, por afirmación, qué campos del perfil usó; se muestran al usuario para revisión.
- **El score NO lo decide el LLM**: el match es determinista (solapamiento de skills); el modelo solo redacta la explicación. Esto da reproducibilidad y coste bajo.
- **Sin** embeddings, **sin** caching, **sin** routing de coste, **sin** prompt registry, **sin** Veracity Guard automático. (Todo eso es producto completo, no MVP.)

## 6. Persistencia

- **PostgreSQL** como almacén único.
- **SQLAlchemy 2** (declarativo tipado) + **Alembic** para migraciones versionadas.
- **JSONB** para las partes flexibles (requisitos de la oferta, bloques de provenance), columnas relacionales para lo que se consulta/filtra.
- Las entidades de usuario llevan `owner_id` desde el inicio (barato, deja la puerta abierta a multi-usuario más adelante). **No** se implementa capa de cuentas/tenants ni aislamiento por fila en el MVP.

## 7. Frontend

- **React + TypeScript + TailwindCSS**, estructura por *features* (`profile`, `jobs`, `match`, `documents`, `applications`).
- Cliente de API tipado; los tipos reflejan los schemas del backend (al ser pocos, se mantienen a mano; no hace falta paquete compartido en el MVP).
- UX que refleja los principios: la **provenance es visible** (el usuario ve de qué dato sale cada frase) y la **revisión/aprobación** de CV y carta es un paso explícito antes de exportar.

## 8. Seguridad y privacidad (mínimos del MVP)

- Secretos (API key de OpenAI) por variables de entorno, nunca en el código.
- PII nunca en logs ni en URLs.
- Cifrado en reposo de campos sensibles si el entorno lo permite sin coste de tiempo; si no, queda documentado como tarea inmediata post-MVP.

## 9. Despliegue

- **Docker + Docker Compose** con tres servicios: `frontend`, `api`, `db`.
- `docker compose up` levanta el entorno completo. Sin orquestación adicional.

---

## 10. Estructura del repositorio

El repositorio es `career-agent/`. Las carpetas `backend/`, `frontend/` y `extension/` son las superficies del producto; **en el MVP solo se construyen `backend/` y `frontend/`**. `extension/` existe como **placeholder reservado** para el componente post-MVP (Browser Extension) y no se desarrolla en los 30 días — ver `MVP_DEFINITION.md` §4.

```
career-agent/
├── README.md                   # entrada al proyecto + índice de documentación
├── docker-compose.yml          # frontend + api + db (MVP)
├── .env.example
│
├── docs/
│   ├── PROJECT_BIBLE.md         # visión canónica del producto (north star)
│   ├── MVP_DEFINITION.md        # autoridad de alcance: dentro vs fuera del MVP
│   ├── ROADMAP.md               # 6 componentes + criterios de aceptación + hitos/DoD
│   ├── ARCHITECTURE.md          # este documento
│   ├── MASTER_PROFILE.md        # modelo conceptual completo del perfil
│   ├── DECISIONS.md             # ADRs (decisiones técnicas)
│   ├── CHANGELOG.md             # evolución de diseño/documentación
│   ├── RISK_ANALYSIS.md         # riesgos del producto completo
│   └── DOMAIN_MODEL.md          # modelo de dominio completo
│
├── backend/                    # FastAPI (MVP) — ver §3 y §4
│   ├── pyproject.toml
│   ├── alembic.ini
│   ├── migrations/             # migraciones Alembic
│   └── src/career_agent/
│       ├── api/                # routers, schemas Pydantic, deps, errores
│       ├── services/           # profile, jobs, match, documents, applications
│       ├── repositories/       # acceso a datos (SQLAlchemy 2)
│       ├── models/             # modelos SQLAlchemy
│       ├── ai/                 # LLMClient (puerto) + OpenAIAdapter + prompts/
│       ├── shared/             # normalización de skills (mapa de alias)
│       └── config/             # settings, logging
│
├── frontend/                   # React + TS + Tailwind (MVP)
│   ├── package.json
│   ├── index.html
│   └── src/
│       ├── features/           # profile, jobs, match, documents, applications
│       ├── components/         # UI compartida
│       ├── api/                # cliente tipado del backend
│       └── styles/
│
├── extension/                  # PLACEHOLDER post-MVP (Manifest V3) — no se construye ahora
│
└── .github/                    # CI y plantillas (PR/issues)
    └── workflows/              # lint + tests (ver DECISIONS.md, estrategia de testing)
```

Diferencias respecto al producto completo: en el MVP **no** se desarrolla `extension/` (solo el placeholder), **no** hay `packages/shared-types`, **no** hay carpeta `domains/` con bounded contexts ni `adr/` (los ADRs viven en `DECISIONS.md`), **no** hay `worker`/`cache`.

## 11. Estructura de documentación

Toda la documentación vive en `docs/` (9 archivos) y el índice de navegación está en el `README.md` raíz. Se organiza en dos niveles:

1. **Docs del MVP (ejecutables):** `MVP_DEFINITION.md`, `ROADMAP.md`, `ARCHITECTURE.md`. Describen lo que se construye en 30 días y están sincronizados entre sí.
2. **Docs de visión (north star):** `PROJECT_BIBLE.md`, `MASTER_PROFILE.md`, `DOMAIN_MODEL.md`, `DECISIONS.md`, `RISK_ANALYSIS.md`. Describen el producto completo a largo plazo; sirven de referencia, **no** de alcance del MVP. Donde estos docs y los del MVP difieran, **manda el conjunto del MVP** para los próximos 30 días.
3. **Bitácora:** `CHANGELOG.md` registra la evolución del diseño y, más adelante, de las versiones del código.

> Regla anti-deuda documental: un cambio de arquitectura no está "hecho" hasta que este documento lo refleja. La doc desactualizada es un bug.

---

### Documentos relacionados
- `ROADMAP.md` — los 6 componentes, criterios de aceptación e hitos (DoD).
- `MVP_DEFINITION.md` — alcance exacto: dentro vs fuera.
- `PROJECT_BIBLE.md` — visión completa del producto.