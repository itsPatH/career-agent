# MVP_DEFINITION.md

> **Definición del MVP de 30 días de Career OS (Polaris).**
> Este documento es la **autoridad de alcance**: define exactamente qué funcionalidades forman parte del MVP y cuáles quedan **explícitamente fuera**. Si otro documento sugiere algo distinto para los próximos 30 días, manda éste.

---

## 1. Objetivo del MVP en una frase

Permitir que **un** usuario estructure su perfil profesional una vez y, a partir de él, convierta cualquier oferta en un **CV y una cover letter veraces, personalizados y exportables**, registrando la postulación — **sin que el sistema invente nunca información**.

## 2. Definición de éxito del MVP

El MVP se considera logrado cuando un usuario real puede, de principio a fin y sin ayuda del desarrollador:

1. Crear su Master Profile completo.
2. Pegar una oferta y obtener un análisis estructurado.
3. Ver un Match Score explicable y sus keyword-gaps.
4. Generar un CV y una cover letter veraces, revisarlos, editarlos y exportar el CV a PDF.
5. Registrar la postulación y seguir su estado.

Y cuando se cumple la prueba de veracidad: **una skill o dato que no está en el perfil nunca aparece en las salidas generadas.**

## 3. DENTRO del MVP

Estos son los **6 componentes** del MVP y nada más:

### F1 — Master Profile *(la fuente de verdad)*
**Dentro:** CRUD de info personal, skills, experiencia (responsabilidades + logros), proyectos, educación, certificaciones, idiomas. Normalización ligera de skills (mapa de alias). Validaciones básicas (fechas, obligatorios). Exposición del perfil como objeto estructurado.

### F2 — Job Analyzer
**Dentro:** parse de texto de oferta → JSON estructurado (skills must/nice-have, seniority, años, título, modalidad) con salida validada contra schema. Normalización de skills. Guardado del texto original.

### F3 — Match Engine *(incluye cobertura de keywords)*
**Dentro:** solapamiento determinista de skills (cubierta/parcial/faltante), score 0–100 con sub-scores, reporte de keyword coverage con keyword-gaps, explicación legible generada por el modelo. Reproducible.

### F4 — Resume Generator
**Dentro:** generación restringida del CV (solo hechos del perfil), priorización según la oferta, provenance-lite, revisión/edición del usuario, export a PDF.

### F5 — Cover Letter Generator
**Dentro:** generación restringida de la carta, tono básico configurable, provenance-lite, revisión/edición, coherencia con el CV.

### F6 — Application Tracker
**Dentro:** postulación = oferta + match + CV + carta + estado + notas; estados simples; vista de lista.

### Mecanismo de veracidad del MVP (transversal, dentro)
- Generación restringida (el modelo solo recibe hechos del perfil).
- Provenance-lite (qué campos del perfil usó cada afirmación, visible al usuario).
- Revisión humana obligatoria antes de exportar/registrar.
- Regla dura: lo ausente del perfil se reporta como gap, no se inventa.

### Stack del MVP (dentro)
FastAPI · PostgreSQL · SQLAlchemy 2 · Alembic · React · TypeScript · TailwindCSS · OpenAI API · Docker + Docker Compose. Backend monolítico con layering ligero (api → servicios → repos) y un único puerto para el cliente de IA.

## 4. FUERA del MVP (explícito)

Todo lo siguiente **NO** se construye en los 30 días. Se documenta aquí para que la exclusión sea deliberada, no un olvido. La justificación viene de la revisión arquitectónica (prematuro, sobreingeniería, o dependiente de escala).

### Componentes/fases excluidas
| Excluido | Por qué queda fuera | ¿Cuándo? |
|---|---|---|
| **ATS Optimization Engine** (como componente separado) | La cobertura de keywords se cubre dentro de F3; un motor aparte es innecesario ahora. | Post-MVP, si los datos lo justifican. |
| **Career Gap Analysis** (priorizado por impacto/esfuerzo, consciente del mercado) | El MVP solo necesita keyword-gap (set difference). El análisis profundo es valor incremental. | GA v1. |
| **Market Intelligence** | Requiere masa crítica de ofertas/usuarios que un MVP single-user no tiene; además choca con la regla de no-scraping. **Depende de escala, no de tiempo.** | Cuando haya volumen real de datos (fase SaaS). |
| **Browser Extension** | Distribución, no núcleo de valor; añade riesgo legal/ToS y superficie nueva. | Post-MVP, con gate legal. |
| **Assisted Apply** | Rellenar formularios de terceros con HITL es complejo y de alto riesgo legal. | v2, detrás de feature flag y revisión legal. |
| **Automation Layer** | Colas/jobs/auditoría son para tareas repetitivas a escala; el MVP no las tiene. | v2. |

### Capacidades técnicas excluidas (prematuras / sobreingeniería)
| Excluido | Motivo |
|---|---|
| **Veracity Guard automático** (verificación de implicación factual + tests adversariales en CI) | Construir un verificador de entailment fiable es un proyecto en sí. El MVP logra veracidad con generación restringida + provenance-lite + revisión humana. |
| **Versionado del Master Profile** (snapshots inmutables referenciados por matches/documentos) | Innecesario para validar el core; se regenera. |
| **Eventos de dominio / event bus** | Para 5 módulos co-ubicados, las llamadas directas entre servicios bastan. |
| **Embeddings / matching híbrido / vector store** | El match determinista + explicación por LLM rinde igual con coste mucho menor. |
| **Prompt Registry versionado** | Prompts como archivos en git es suficiente al inicio. |
| **Multi-tenancy (account_id / aislamiento por fila)** | Se conserva `owner_id` (barato); la capa de cuentas/tenants es para SaaS. |
| **Arquitectura hexagonal completa (puertos/adapters por dominio)** | Layering ligero alcanza; solo el cliente de IA va detrás de un puerto (para tests). |
| **Caching / routing de coste de IA / worker / cache service** | Optimización antes de tener tráfico; no aplica al MVP. |
| **`packages/shared-types`** | Con pocos tipos, se mantienen a mano; el paquete compartido es para cuando crezca. |

### Fuera de cualquier versión (no-goals permanentes del producto)
- Postulación automática sin aprobación humana.
- Generación de contenido no respaldado por el perfil ("di que sé X aunque no lo sepa").
- Scraping masivo de ofertas.

## 5. Inconsistencias de la documentación previa, resueltas aquí

Para trazabilidad, así queda zanjado lo detectado en la revisión arquitectónica:

1. **¿Cuándo entra la Career Gap Analysis?** Fuera del MVP. El MVP solo tiene **keyword-gap** dentro de F3. (Antes la doc la situaba a la vez en "v1.1" y "GA v1".)
2. **¿Qué es un "gap"?** En el MVP, un *keyword-gap* = requisito de la oferta ausente del perfil. No existe el "Career Gap Analysis" ni un "ATS Engine" separados.
3. **Encuadre del MVP:** el MVP son los 6 componentes F1–F6. F1 (Master Profile) es el cimiento **dentro** del MVP, no un "pre-MVP" ambiguo.
4. **Market Intelligence vs no-scraping:** se elimina la contradicción sacando Market Intelligence del MVP y declarándola dependiente de escala de datos (no de tiempo).
5. **Veracity Guard:** redefinido para el MVP como mecanismo barato (generación restringida + provenance-lite + revisión), no como verificador automático.

## 6. Criterio de cambio de alcance

Cualquier propuesta de añadir algo al MVP debe responder afirmativamente a: *"¿Es imprescindible para que un usuario complete el flujo F1→F6 con veracidad?"* Si la respuesta es no, va a la lista de §4 (Fuera del MVP), no al roadmap de 30 días.

---

### Documentos relacionados
- `ROADMAP.md` — los 6 componentes, criterios de aceptación e hitos (DoD).
- `ARCHITECTURE.md` — arquitectura simplificada del MVP.
- `PROJECT_BIBLE.md` — visión completa del producto a largo plazo (referencia, no alcance del MVP).