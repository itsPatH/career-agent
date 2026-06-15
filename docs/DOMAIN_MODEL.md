# DOMAIN_MODEL.md

> Modelo de dominio de Career OS (Polaris) siguiendo principios de *Domain-Driven Design*. Define los *bounded contexts*, sus entidades/agregados, los eventos de dominio y el lenguaje ubicuo.
> Es un modelo **conceptual**: no hay tablas ni SQL. La persistencia se aborda en `ARCHITECTURE.md` y se versiona vía Alembic.

---

## 1. Lenguaje ubicuo (glosario)

| Término | Definición |
|---|---|
| **Master Profile** | Fuente única de verdad del usuario; colección de *claims*. |
| **Claim** | Afirmación atómica y tipada sobre el usuario (skill, logro, fecha…). |
| **Evidence** | Soporte de un *claim* (certificado, repo, documento, auto-declarado). |
| **Provenance** | Cadena que liga una afirmación de una salida → *claim(s)* → *evidence(s)*. |
| **StructuredJob** | Oferta convertida a datos estructurados (requisitos, must/nice-have…). |
| **Requirement** | Requisito atómico extraído de una oferta (skill, años, seniority…). |
| **MatchResult** | Resultado de comparar perfil vs oferta: score + sub-scores + explicación. |
| **Gap** | Requisito de la oferta (o tendencia de mercado) sin *claim* que lo respalde. |
| **ATS Plan** | Plan de optimización: qué resaltar/reformular para cubrir keywords sin inventar. |
| **GeneratedDocument** | CV o Cover Letter producido, con mapa de provenance y versión de perfil. |
| **Application** | Postulación: agrupa oferta + match + documentos + estado + historial. |
| **Veracity Guard** | Servicio que valida que toda afirmación factual tenga provenance. |
| **Skill Taxonomy** | Catálogo canónico de skills con alias y relaciones. |

## 2. Bounded contexts

El sistema se divide en contextos delimitados. Cada uno es dueño de su modelo y expone contratos; no comparte tablas con otros.

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────────┐
│   Profile     │   │    Jobs       │   │   Matching    │   │  Intelligence   │
│ (Fase 0)      │   │  (Fase 1)     │   │  (Fase 2)     │   │   (Fase 3)      │
└──────────────┘   └──────────────┘   └──────────────┘   └────────────────┘
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Documents    │   │ Applications  │   │  Automation   │
│ (Fases 5,6,7) │   │  (Fase 8)     │   │ (Fases 10,11) │
└──────────────┘   └──────────────┘   └──────────────┘

         Componentes compartidos (Shared Kernel):
         · Skill Taxonomy   · Veracity Guard   · Identidad/propiedad (owner)
```

**Mapa de relaciones (context map):**
- `Profile` es *upstream* de todos: provee los *claims*. Los demás lo consumen vía un servicio (no acceden a sus datos directamente).
- `Jobs` provee `StructuredJob` a `Matching`, `Documents` e `Intelligence`.
- `Matching` provee `MatchResult`/`Gap` a `Documents` y `Applications`.
- `Documents` produce los artefactos que `Applications` agrupa.
- `Automation` orquesta tareas sobre `Applications` con HITL.
- `Skill Taxonomy` y `Veracity Guard` son *shared kernel* (núcleo compartido), usados por varios contextos.

## 3. Agregados y entidades por contexto

> Notación: **(AR)** = Aggregate Root, **(E)** = Entity, **(VO)** = Value Object.

### 3.1 Profile (detalle ampliado en `MASTER_PROFILE.md`)
- **MasterProfile (AR)** — raíz; controla la consistencia del perfil y su versionado.
  - PersonalInfo (VO)
  - Skill (E) → referencia a Skill Taxonomy
  - Experience (E) → contiene Responsibilities/Achievements como *claims*
  - Project (E)
  - Education (E)
  - Certification (E)
  - Language (E)
  - Claim (E) — unidad atómica transversal
  - Evidence (E)
  - ProfileVersion (E)
- **Invariantes:** reglas de validación de `MASTER_PROFILE.md` §5. La generación de cualquier salida exige una versión válida del perfil.

### 3.2 Jobs
- **StructuredJob (AR)** — oferta parseada.
  - Requirement (E): tipo (skill/experiencia/seniority/educación/idioma), valor normalizado, prioridad (must-have/nice-to-have), fuente textual.
  - JobMeta (VO): empresa, título, modalidad, ubicación, rango salarial, idioma, plataforma origen.
  - RawSource (VO): texto original + fecha de captura (para trazabilidad y reproceso).
- **Invariante:** los Requirements de tipo skill se normalizan contra la Skill Taxonomy.

### 3.3 Matching
- **MatchResult (AR)** — resultado de comparar una versión del perfil con un StructuredJob.
  - Score global (VO) 0–100.
  - SubScore (VO) por dimensión: skills, experiencia, seniority, dominio.
  - Explanation (VO): justificación legible y trazable.
  - referencias: `profile_version_id`, `structured_job_id` (reproducibilidad).
- **Invariante:** un MatchResult es inmutable para un par (versión de perfil, oferta, versión de algoritmo); recalcular crea uno nuevo.

### 3.4 Intelligence
- **MarketSnapshot (AR)** — agregación de muchas ofertas con fecha de corte.
  - SkillDemand (VO), SalaryBand (VO), TrendPoint (VO), RoleProfile (VO).
- **Invariante:** todo snapshot declara su ventana temporal y el N de ofertas; los insights son reproducibles.

### 3.5 Documents
- **GeneratedDocument (AR)** — CV o Cover Letter.
  - DocumentType (VO): resume | cover_letter.
  - ContentBlock (E): bloque de contenido con referencias a *claims* (provenance).
  - ProvenanceMap (VO): afirmación → claim(s).
  - referencias: `profile_version_id`, `structured_job_id`, `ats_plan_id`.
- **ATSPlan (AR)** — plan de optimización para una oferta.
  - KeywordCoverage (VO), HighlightInstruction (VO), RephraseInstruction (VO), GapList (referencia a Gaps).
- **Invariante (crítico):** ningún ContentBlock puede contener una afirmación factual sin entrada en el ProvenanceMap. El Veracity Guard lo verifica antes de marcar el documento como válido.

### 3.6 Applications
- **Application (AR)** — la postulación.
  - referencias: `structured_job_id`, `match_result_id`, documentos generados.
  - ApplicationStatus (VO): saved → preparing → submitted → in_process → interview → offer → rejected/withdrawn.
  - StatusHistory (E): transiciones con timestamp.
  - Note (E), Reminder (E).
- **Invariante:** las transiciones de estado siguen una máquina de estados definida; "submitted" requiere documentos válidos y, si vino por Assisted Apply, aprobación humana registrada.

### 3.7 Automation
- **AutomationTask (AR)** — tarea en segundo plano.
  - TaskType (VO): re-análisis, refresco de match, generación batch de borradores, recordatorio.
  - ApprovalRequirement (VO): none (idempotente/reversible) | human (efecto externo).
  - AuditTrail (E).
- **Invariante:** ninguna tarea con efecto externo se ejecuta sin una aprobación humana registrada.

## 4. Eventos de dominio

La comunicación entre contextos es por **eventos**, no por llamadas acopladas, lo que permite que cada fase evolucione sola.

| Evento | Emisor | Consumidores | Efecto |
|---|---|---|---|
| `ProfileUpdated(version)` | Profile | Matching, Documents | Invalida matches y documentos cacheados ligados a versiones previas |
| `JobAnalyzed(job)` | Jobs | Matching, Intelligence | Habilita el cálculo de match y alimenta snapshots |
| `MatchCalculated(result)` | Matching | Documents, Applications | Habilita generación priorizada y guardar postulación |
| `GapsDetected(gaps)` | Matching/Intelligence | Profile (sugerencias), Documents | Reporta brechas; nunca crea claims |
| `DocumentGenerated(doc)` | Documents | Applications | Adjunta artefacto a la postulación |
| `VeracityViolationDetected(doc, items)` | Veracity Guard | Documents, UI | Bloquea/mar­ca afirmaciones sin provenance |
| `ApplicationStatusChanged(app, status)` | Applications | Automation, UI | Dispara recordatorios/automatizaciones |
| `AutomationTaskRequiresApproval(task)` | Automation | UI/Usuario | Pausa hasta aprobación humana (HITL) |

## 5. Diagrama de relaciones (conceptual)

```
                         ┌───────────────┐
                         │ MasterProfile  │ (versionado)
                         │   = claims      │
                         └───────┬────────┘
                                 │ proyecta
        ┌────────────────────────┼─────────────────────────────┐
        ▼                        ▼                              ▼
 ┌──────────────┐        ┌──────────────┐               ┌──────────────┐
 │StructuredJob │──────▶ │ MatchResult   │ ───────────▶ │  ATSPlan      │
 │ (+Requirements)       │ (+SubScores,  │   detecta    │ (+coverage,   │
 └──────┬───────┘        │   Explanation)│   Gaps       │   highlights) │
        │                └──────┬────────┘               └──────┬───────┘
        │                       │                               │
        │                       ▼                               ▼
        │                ┌──────────────────────────────────────────┐
        │                │  GeneratedDocument (CV / Cover Letter)     │
        │                │  + ProvenanceMap  ⟶  Claims  ⟶  Evidence    │
        │                └───────────────────┬──────────────────────┘
        │                                    │
        └──────────────────────┬─────────────┘
                               ▼
                       ┌──────────────┐
                       │ Application   │ (estado, historial, recordatorios)
                       └──────┬───────┘
                              ▼
                       ┌──────────────┐
                       │AutomationTask │ (HITL para efectos externos)
                       └──────────────┘

  Transversal:  Skill Taxonomy (normaliza skills/requirements)
                Veracity Guard (valida provenance de GeneratedDocument)
```

## 6. Decisiones de modelado destacables

- **Inmutabilidad de resultados derivados.** Matches y documentos referencian la versión de perfil y la versión de algoritmo con que se generaron. Recalcular no muta: crea una nueva versión. Esto da reproducibilidad y auditoría.
- **Claims como ciudadanos de primera clase.** Modelar la verdad a nivel de afirmación atómica (no de texto) es lo que hace técnicamente posible la Veracidad. Es la decisión de dominio más importante del producto.
- **Brechas como salida legítima.** El modelo trata la *ausencia* de respaldo como información valiosa (Gap), no como un hueco a rellenar. Esto alinea el dominio con el principio de veracidad.
- **Máquina de estados explícita en Application.** Las transiciones válidas están modeladas; "enviado" sin documentos válidos o sin aprobación (cuando aplica) es un estado imposible.

---

### Documentos relacionados
- `MASTER_PROFILE.md` — detalle del agregado Profile y la provenance.
- `ARCHITECTURE.md` — cómo se implementan los contextos como módulos y la capa de IA.
- `DECISIONS.md` — por qué eventos, inmutabilidad y salidas estructuradas.