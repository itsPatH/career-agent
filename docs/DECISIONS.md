# DECISIONS.md

> Decisiones técnicas de Career OS (Polaris) en formato **ADR** (Architecture Decision Record).
> Cada ADR es inmutable una vez aceptado: si una decisión cambia, se crea un ADR nuevo que *supersede* al anterior (no se edita el original). Los ADRs individuales viven en `docs/adr/`.
> Formato: **Contexto → Decisión → Alternativas → Consecuencias.**

---

## Índice de decisiones

| # | Decisión | Estado |
|---|---|---|
| 0001 | Monorepo | Aceptado |
| 0002 | FastAPI como framework de API | Aceptado |
| 0003 | PostgreSQL + SQLAlchemy 2 + Alembic | Aceptado |
| 0004 | Arquitectura hexagonal por dominio | Aceptado |
| 0005 | Abstracción del proveedor de IA (`LLMProvider`) | Aceptado |
| 0006 | Salidas estructuradas obligatorias en IA | Aceptado |
| 0007 | Prompt Registry versionado | Aceptado |
| 0008 | Veracity Guard como capa transversal | Aceptado |
| 0009 | Matching híbrido (determinista + embeddings + LLM) | Aceptado |
| 0010 | Multi-tenancy lógica desde el día uno | Aceptado |
| 0011 | React + TypeScript + Tailwind, tipos compartidos | Aceptado |
| 0012 | Extensión: análisis on-page iniciado por usuario (no scraping) | Aceptado |
| 0013 | Docker + Docker Compose | Aceptado |
| 0014 | Estrategia de testing y evaluación de IA | Aceptado |

---

## ADR-0001 — Monorepo

- **Contexto:** backend (Python), frontend (TS) y extensión (TS/MV3) comparten contratos (tipos de oferta, perfil, match). Mantenerlos en repos separados genera *drift* de contratos y fricción de versionado en una fase temprana.
- **Decisión:** un único repositorio con carpetas `backend/`, `frontend/`, `extension/`, `packages/` y `docs/`.
- **Alternativas:** polirepo (rechazado: sobrecoste de coordinación para un equipo pequeño en fase de diseño).
- **Consecuencias:** un solo historial, refactors atómicos cross-stack, contratos compartidos en `packages/shared-types`. A futuro, si un componente necesita su ciclo de release propio, puede extraerse.

## ADR-0002 — FastAPI

- **Contexto:** necesitamos una API tipada, async-friendly (las llamadas a IA son I/O-bound), con validación robusta y buena documentación automática.
- **Decisión:** FastAPI + Pydantic para schemas de entrada/salida.
- **Alternativas:** Flask (menos async/validación nativa), Django (más pesado, ORM acoplado, menos idóneo para un dominio hexagonal).
- **Consecuencias:** validación declarativa, OpenAPI gratis, soporte async para orquestar IA sin bloquear. Disciplina: los schemas Pydantic viven en la capa API, no se filtran al dominio.

## ADR-0003 — PostgreSQL + SQLAlchemy 2 + Alembic

- **Contexto:** datos relacionales (perfil, ofertas, postulaciones) con partes flexibles (claims, requirements). Necesitamos integridad referencial y consultas analíticas (Market Intelligence).
- **Decisión:** PostgreSQL como almacén principal; **JSONB** para las partes flexibles; SQLAlchemy 2 (estilo declarativo tipado) como ORM; Alembic para migraciones versionadas.
- **Alternativas:** NoSQL puro (rechazado: perdemos integridad referencial y consultas relacionales clave para análisis); ORM distinto (SQLAlchemy 2 es el estándar maduro en el ecosistema FastAPI).
- **Consecuencias:** lo mejor de relacional + flexibilidad JSONB. **Regla dura:** todo cambio de esquema es una migración Alembic revisada; cero cambios manuales en producción.

## ADR-0004 — Arquitectura hexagonal por dominio

- **Contexto:** el producto evoluciona por fases; cada fase es un *bounded context*. Necesitamos que una fase se reescriba sin romper a las demás (principio de Modularidad).
- **Decisión:** arquitectura hexagonal (puertos y adaptadores) con capas API → Application → Domain → Infrastructure; el dominio define puertos, la infraestructura los implementa.
- **Alternativas:** arquitectura en capas tradicional acoplada al ORM (rechazada: el dominio quedaría atado a la DB y a la IA, imposible de testear aislado).
- **Consecuencias:** dominio testeable sin DB ni IA; contratos explícitos entre contextos (vía servicios + DTOs, nunca acceso a tablas ajenas); coste inicial de boilerplate asumido a cambio de longevidad.

## ADR-0005 — Abstracción del proveedor de IA (`LLMProvider`)

- **Contexto:** hoy usamos OpenAI, pero el coste, la disponibilidad y la calidad de los modelos cambian. Acoplar el dominio a un SDK concreto es deuda futura.
- **Decisión:** definir un puerto `LLMProvider` (y `EmbeddingsProvider`) en la capa de IA; `OpenAIAdapter` lo implementa. El dominio nunca llama a OpenAI directamente.
- **Alternativas:** llamar al SDK de OpenAI desde donde se necesite (rechazado: acoplamiento, imposible mockear, migración futura = reescritura).
- **Consecuencias:** swappable por otro proveedor; testeable con un fake provider; permite *routing* por coste (modelo barato vs caro según tarea).

## ADR-0006 — Salidas estructuradas obligatorias en IA

- **Contexto:** parsear texto libre del LLM con regex es frágil y fuente de bugs silenciosos.
- **Decisión:** toda llamada de IA que produzca datos (parsing de oferta, sub-scores, planes ATS) devuelve **JSON validado contra schema** (function calling / structured outputs). El texto libre se reserva para contenido destinado al humano (explicaciones, prosa del CV), y aun así su parte factual se valida por provenance.
- **Alternativas:** parsing por heurísticas/regex (rechazado por fragilidad).
- **Consecuencias:** salidas predecibles y testeables; fallos de schema detectables; menos sorpresas en producción.

## ADR-0007 — Prompt Registry versionado

- **Contexto:** los prompts son lógica de negocio crítica. Si viven como strings dispersos, no hay reproducibilidad ni forma de evaluar regresiones.
- **Decisión:** los prompts son artefactos versionados en un registro (`ai/prompts/`), con número de versión incluido en la clave de caché y en los artefactos generados.
- **Alternativas:** prompts inline (rechazado: imposible de evaluar y versionar).
- **Consecuencias:** reproducibilidad ("este CV se generó con prompt v3 + modelo X"); base para *golden tests* de IA; cambios de prompt trazables.

## ADR-0008 — Veracity Guard como capa transversal

- **Contexto:** el principio de Veracidad es no negociable y los LLMs alucinan por naturaleza. No basta con "pedirle al modelo que no invente".
- **Decisión:** un servicio transversal valida, **tras la generación**, que cada afirmación factual de una salida resuelve a *claim(s)* del perfil (provenance). Lo no respaldado se bloquea o se marca para revisión humana.
- **Alternativas:** confiar solo en el prompt (rechazado: insuficiente); revisión 100% manual (rechazado: no escala).
- **Consecuencias:** la veracidad deja de depender de la "buena voluntad" del modelo y pasa a ser una invariante verificada por código. Coste: requiere el modelo de claims/provenance de `MASTER_PROFILE.md`.

## ADR-0009 — Matching híbrido

- **Contexto:** un match 100% LLM es caro, lento, no reproducible y opaco. Un match 100% determinista pierde matices semánticos ("orquestación de contenedores" ≈ "Kubernetes").
- **Decisión:** pipeline híbrido — (1) normalización determinista por taxonomía, (2) similitud semántica por embeddings, (3) razonamiento LLM **solo** para matices y para generar la explicación. Score con sub-scores y explicación trazable.
- **Alternativas:** solo-LLM o solo-determinista (ambos rechazados por las razones anteriores).
- **Consecuencias:** scores reproducibles y explicables, coste controlado, calidad semántica. La explicación es legible para el usuario (alineado con "Match Score explicable" de `PROJECT_BIBLE.md`).

## ADR-0010 — Multi-tenancy lógica desde el día uno

- **Contexto:** el MVP es single-user, pero la visión es SaaS. Reintroducir aislamiento de datos a posteriori es una migración dolorosa y arriesgada.
- **Decisión:** todas las entidades de usuario llevan un límite de propiedad (`owner_id`/`account_id`) desde el inicio, aunque al principio haya un solo dueño. El acceso a datos siempre filtra por propiedad.
- **Alternativas:** ignorar multi-tenancy hasta necesitarla (rechazado: deuda estructural).
- **Consecuencias:** el salto a SaaS es habilitar aislamiento por fila + auth multi-cuenta, no rediseñar el modelo. Coste inicial mínimo.

## ADR-0011 — React + TypeScript + Tailwind con tipos compartidos

- **Contexto:** UI que debe mostrar provenance y pasos HITL; necesitamos velocidad de iteración y seguridad de tipos contra la API.
- **Decisión:** React + TypeScript + TailwindCSS; estructura por *features*; tipos del backend compartidos vía `packages/shared-types` para evitar drift.
- **Alternativas:** JS sin tipos (rechazado: drift de contratos), otro framework (sin ventaja clara dado el stack pedido).
- **Consecuencias:** front y back hablan el mismo contrato; refactors de API rompen el build del front (deseable: detección temprana).

## ADR-0012 — Extensión: análisis on-page iniciado por el usuario (no scraping)

- **Contexto:** analizar ofertas en LinkedIn/GetOnBoard roza los Términos de Servicio. El scraping masivo es un riesgo legal y de reputación serio (ver `RISK_ANALYSIS.md`).
- **Decisión:** la extensión solo lee la oferta que el usuario **ya está viendo** en su sesión autenticada, **a petición explícita** del usuario; no recolecta en segundo plano ni en masa.
- **Alternativas:** scraping masivo de ofertas (rechazado: riesgo legal/ToS y desalineado con los no-goals).
- **Consecuencias:** menor riesgo legal, coherente con HITL; Market Intelligence se alimenta de lo que los usuarios analizan voluntariamente y de fuentes permitidas, no de scraping.

## ADR-0013 — Docker + Docker Compose

- **Contexto:** reproducibilidad de entornos y simplicidad de despliegue inicial.
- **Decisión:** contenerizar cada servicio; Compose para local y despliegues simples; camino abierto a orquestación mayor (K8s) cuando el SaaS lo justifique.
- **Consecuencias:** "funciona en mi máquina" deja de ser un problema; onboarding rápido; base para escalar.

## ADR-0014 — Testing y evaluación de IA

- **Contexto:** un sistema con IA tiene dos clases de corrección: la determinista (código) y la probabilística (calidad de salidas de IA). Ambas necesitan estrategia.
- **Decisión:**
  - **Pirámide de tests** para el código: unitarios (dominio, sin IO), de integración (repos + DB), de contrato (API), y E2E selectivos.
  - **Evaluación de IA con golden datasets:** ofertas etiquetadas a mano (para Job Analyzer), perfiles de ejemplo (golden profiles) y casos de match esperado; métricas (precisión/recall/F1, tasa de violaciones de veracidad) corridas en CI contra versiones de prompt/modelo.
  - **El Veracity Guard tiene tests dedicados:** debe atrapar afirmaciones inventadas inyectadas a propósito.
- **Consecuencias:** las regresiones de IA se detectan como cualquier otro bug; los cambios de prompt/modelo se validan antes de salir.

---

## Estrategia transversal para evitar deuda técnica

(Resumen; el detalle operativo y de riesgos está en `RISK_ANALYSIS.md`.)

1. **Contratos explícitos entre módulos.** Ningún dominio toca las tablas de otro; se comunican por servicios/eventos. Esto evita el acoplamiento que más deuda genera.
2. **Migraciones disciplinadas.** Todo cambio de esquema = migración Alembic revisada. Cero cambios manuales.
3. **Definition of Done que incluye documentación.** Una feature no está hecha si su ADR/doc no refleja la realidad (ver `ARCHITECTURE.md` §13).
4. **IA versionada y evaluada.** Prompts y modelos versionados; golden datasets en CI; nada de "tocar el prompt y rezar".
5. **El dominio no depende de detalles.** Arquitectura hexagonal: cambiar DB, proveedor de IA o framework de API no toca las reglas de negocio.
6. **Feature flags para fases de riesgo.** Assisted Apply y Automation salen detrás de flags y gates de revisión legal, no se mezclan con el core.
7. **Presupuestos explícitos (coste/latencia) por tarea de IA.** Se miden y se vigilan; un cambio que los rompe es un bug.
8. **Refactor continuo sobre límites estables.** Como los contratos son estables, refactorizar el interior de un módulo es seguro y barato.

---

### Documentos relacionados
- `ARCHITECTURE.md` — cómo se implementan estas decisiones.
- `DOMAIN_MODEL.md` — eventos, inmutabilidad y bounded contexts.
- `RISK_ANALYSIS.md` — riesgos que estas decisiones mitigan.