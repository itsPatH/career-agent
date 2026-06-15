# ROADMAP.md

> **Roadmap del MVP de 30 días de Career OS (Polaris).**
> Este documento describe el slice ejecutable del producto. La visión completa (fases avanzadas, SaaS, automatización) vive en `PROJECT_BIBLE.md` y `MVP_DEFINITION.md` §"Fuera del MVP"; **no forma parte de este roadmap**.
> El MVP contiene **6 componentes** y nada más. Cada fase tiene objetivo, alcance, dependencias y **criterios de aceptación** verificables.

---

## Principio de simplificación

Un solo desarrollador (o equipo muy pequeño), un solo usuario, 30 días. La regla de corte: **si algo no es necesario para que un usuario vaya de "tengo una oferta" a "tengo un CV y una cover letter veraces listos para enviar y registrados", queda fuera.**

El único principio no negociable que se conserva del producto completo es la **Veracidad**: el sistema nunca inventa información sobre el usuario. Todo lo demás se simplifica.

## Componentes del MVP (los únicos)

| # | Componente | Resultado para el usuario |
|---|---|---|
| F1 | **Master Profile** | Tiene su información profesional estructurada en un solo lugar (fuente de verdad). |
| F2 | **Job Analyzer** | Pega una oferta y la convierte en requisitos estructurados. |
| F3 | **Match Engine** | Ve un score de compatibilidad explicable y qué keywords cubre o le faltan. |
| F4 | **Resume Generator** | Genera un CV veraz y adaptado a la oferta, exportable a PDF. |
| F5 | **Cover Letter Generator** | Genera una cover letter veraz y adaptada a la oferta. |
| F6 | **Application Tracker** | Registra y sigue el estado de cada postulación. |

> **Nota sobre keywords / "gaps":** la cobertura de keywords (cubierta / parcial / faltante) es una **salida del Match Engine (F3)**, no un componente aparte. Lo que falta se reporta como *keyword-gap*. No existe un "ATS Optimization Engine" ni un "Career Gap Analysis" separados en el MVP.

## Flujo objetivo del MVP

```
Master Profile (una vez)
      │
      ▼
Pegar oferta → Job Analyzer → Match Engine (score + keyword coverage)
                                   │
                 ┌─────────────────┴─────────────────┐
                 ▼                                     ▼
          Resume Generator                     Cover Letter Generator
                 │                                     │
                 └──────────────┬──────────────────────┘
                                ▼
                       Application Tracker (estado + artefactos)
```

## Cómo se garantiza la veracidad en el MVP (sin sobreingeniería)

No hay un "Veracity Guard" automático con entailment. La veracidad se logra de forma barata y fiable con tres capas:

1. **Generación restringida:** al modelo solo se le entregan los hechos estructurados del perfil y se le instruye usar **exclusivamente** esos. No recibe libertad para introducir hechos.
2. **Provenance-lite:** por cada afirmación factual generada, el modelo declara qué campos del perfil usó; esas referencias se muestran al usuario.
3. **Revisión humana (HITL):** el usuario revisa, edita y aprueba antes de exportar o registrar.
4. **Regla dura:** una skill/keyword ausente del perfil **no** aparece en el CV/carta; se reporta como *keyword-gap*.

---

## F1 — Master Profile

- **Objetivo:** estructurar la información profesional del usuario como fuente única de verdad.
- **Alcance:** CRUD de información personal, skills, experiencia (con responsabilidades y logros como texto estructurado), proyectos, educación, certificaciones e idiomas. Normalización ligera de skills mediante un mapa de alias ("JS" → "JavaScript"). Validaciones básicas (fechas coherentes, campos obligatorios). **Sin** versionado del perfil, **sin** entidad de evidencia separada (basta un campo opcional de enlace/nota), **sin** claims atómicos formales.
- **Dependencias:** ninguna.
- **Criterios de aceptación:**
  - El usuario puede representar un CV real completo sin perder información.
  - Las skills equivalentes se normalizan a una forma canónica (no hay "JS" y "JavaScript" como dos skills).
  - Guardar una experiencia con fecha de fin anterior a la de inicio es rechazado.
  - El perfil completo se puede consultar como un objeto estructurado (la fuente que consumen F3–F5).

## F2 — Job Analyzer

- **Objetivo:** convertir el texto de una oferta en requisitos estructurados.
- **Alcance:** una llamada al modelo con **salida estructurada (JSON validado)** que extrae skills requeridas (must-have / nice-to-have), seniority, años de experiencia, título y modalidad si están presentes. Las skills se normalizan contra el mismo mapa de alias de F1. Se guarda el texto original de la oferta.
- **Dependencias:** F1 (mapa de skills compartido).
- **Criterios de aceptación:**
  - Pegar una oferta de LinkedIn o GetOnBoard produce un objeto estructurado con skills, must/nice-have y seniority.
  - Las skills extraídas se normalizan igual que las del perfil (comparables 1:1).
  - El texto original queda almacenado para reproceso.
  - Si la salida del modelo no cumple el schema, el sistema lo detecta y reporta error en vez de guardar datos corruptos.

## F3 — Match Engine

- **Objetivo:** calcular compatibilidad oferta–perfil de forma explicable y reportar cobertura de keywords.
- **Alcance:** solapamiento **determinista** de skills normalizadas (cubierta / parcial / faltante) que produce un score 0–100 con sub-scores (skills, seniority/experiencia). Una llamada al modelo **solo** para redactar la explicación legible. Reporte de keyword coverage; las faltantes son *keyword-gaps*. **Sin** embeddings, **sin** versionado de algoritmo.
- **Dependencias:** F1, F2.
- **Criterios de aceptación:**
  - El mismo (perfil, oferta) produce el mismo score (reproducible).
  - El score viene acompañado de una explicación que cita skills/requisitos concretos.
  - La cobertura de keywords lista correctamente qué requisitos de la oferta están en el perfil y cuáles no.
  - Las keywords faltantes se reportan como gaps, nunca como cubiertas.

## F4 — Resume Generator

- **Objetivo:** generar un CV veraz y adaptado a la oferta a partir del perfil.
- **Alcance:** generación restringida (solo hechos del perfil) priorizando lo relevante para la oferta según F3; provenance-lite por afirmación; UI de revisión/edición; export a **PDF** (un formato). Control básico de longitud.
- **Dependencias:** F1, F3.
- **Criterios de aceptación:**
  - Toda afirmación factual del CV corresponde a un dato del perfil (verificable por las referencias de provenance-lite y por revisión).
  - Una skill que no está en el perfil **no** aparece en el CV (test: perfil sin "Kubernetes" + oferta que lo pide → el CV no lo menciona; aparece como gap).
  - El CV se exporta a PDF y abre correctamente con la maquetación intacta.
  - El usuario puede editar el borrador antes de exportar.

## F5 — Cover Letter Generator

- **Objetivo:** generar una cover letter veraz y personalizada a la oferta.
- **Alcance:** generación restringida (solo hechos del perfil) conectando encaje del usuario con la oferta; tono configurable básico; provenance-lite; revisión/edición; export.
- **Dependencias:** F1, F2 (y F4 para coherencia con el CV).
- **Criterios de aceptación:**
  - Ninguna afirmación factual sin respaldo en el perfil.
  - Dos ofertas distintas producen cartas distintas (no es una plantilla genérica).
  - La carta es coherente con el CV generado para la misma oferta.
  - El usuario puede editar antes de exportar.

## F6 — Application Tracker

- **Objetivo:** registrar y seguir las postulaciones.
- **Alcance:** una postulación agrupa oferta + match + CV + cover letter + estado + notas. Estados: `guardada → en preparación → enviada → entrevista → cerrada`. Lista/tablero simple. **Sin** máquina de estados formal, **sin** recordatorios, **sin** automatización.
- **Dependencias:** F2, F3, F4, F5.
- **Criterios de aceptación:**
  - Una postulación enlaza su oferta, su match y sus documentos generados.
  - El usuario puede cambiar el estado y ver todas sus postulaciones en una vista.
  - Pasar a "enviada" requiere que existan los documentos asociados.

---

## Secuencia y dependencias

```
F1 Master Profile ──► F2 Job Analyzer ──► F3 Match Engine
                                              │
                          ┌───────────────────┴───────────────────┐
                          ▼                                         ▼
                  F4 Resume Generator                      F5 Cover Letter Generator
                          │                                         │
                          └──────────────────┬──────────────────────┘
                                             ▼
                                   F6 Application Tracker
```

Grafo **acíclico**. Sin eventos de dominio: las dependencias son llamadas directas entre servicios. Ver `ARCHITECTURE.md`.

## Plan orientativo (4 semanas)

| Semana | Foco | Entregable verificable |
|---|---|---|
| 1 | Scaffold + **F1** | Compose levanta api+db+front; CRUD de perfil con normalización de skills. |
| 2 | **F2** + **F3** | Pegar oferta → ver match, sub-scores y keyword coverage. |
| 3 | **F4** + **F5** *(semana de mayor riesgo)* | Generar CV+carta restringidos, con provenance-lite, revisión y export PDF. |
| 4 | **F6** + pulido + tests de veracidad | Tracker funcional; test adversarial mínimo (skill ausente nunca aparece). |

**Riesgos del plan a vigilar:** (1) el export a PDF suele consumir más tiempo del esperado; (2) la generación restringida + provenance-lite es donde se gana o pierde el producto — prototípala feo en la semana 1 para validar el enfoque "solo hechos del perfil" cuanto antes.

---

## Hitos y Definition of Done

Cada componente F1–F6 es a la vez un **hito**. Sus **criterios de aceptación** son los listados arriba en cada fase. A esto se añade un hito de arranque (M0) y una Definition of Done global.

### Definition of Done global (aplica a todo hito)
- Código revisado y tests verdes (incluidos los de veracidad donde aplique).
- Migración Alembic creada y revisada si hubo cambios de esquema.
- Documentación (`ROADMAP.md` / `ARCHITECTURE.md` / `MVP_DEFINITION.md`) actualizada si la realidad cambió.
- Ninguna afirmación inventada introducida en las salidas (regla de veracidad).

### M0 — Setup (previo a F1)
- **Cubre:** monorepo mínimo, Docker Compose (`frontend` + `api` + `db`), esqueleto del backend (api/servicios/repos/ai), conexión a Postgres, health-check, lint+test vacíos en verde.
- **DoD:** `docker compose up` levanta los tres servicios y el health-check responde; el frontend carga y llama al backend.
- **Bloquea:** todo lo demás.

### Hito ↔ componente ↔ semana
| Hito | Componente | DoD resumido | Semana |
|---|---|---|---|
| M0 | Setup | Entorno levanta con Compose; health-check OK | 1 |
| M1 | F1 Master Profile | Perfil completo, skills normalizadas, validaciones; expuesto como objeto estructurado | 1 |
| M2 | F2 Job Analyzer | Oferta → JSON estructurado normalizado; schema validado | 2 |
| M3 | F3 Match Engine | Score reproducible + sub-scores + keyword coverage con gaps | 2 |
| M4 | F4 Resume Generator | CV veraz, editable, export PDF; **test adversarial** (skill ausente nunca aparece) | 3 |
| M5 | F5 Cover Letter Generator | Carta veraz, personalizada, coherente con el CV | 3 |
| M6 | F6 Application Tracker | Postulación enlaza artefactos; estados; vista de lista → **fin del MVP** | 4 |

> El **test adversarial de M4 es obligatorio** antes de cerrar el MVP: perfil sin una skill + oferta que la exige → el CV no la menciona, aparece como gap.

---

### Documentos relacionados
- `MVP_DEFINITION.md` — qué entra y qué queda explícitamente fuera.
- `ARCHITECTURE.md` — arquitectura simplificada del MVP y estructura del repositorio.
- `PROJECT_BIBLE.md` — visión completa del producto a largo plazo (north star, no es el roadmap del MVP).