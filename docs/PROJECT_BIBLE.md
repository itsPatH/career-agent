# PROJECT_BIBLE.md

> **Producto:** Career OS (nombre en clave: **Polaris**)
> **Repositorio / código:** `career-agent`
> **Tagline:** El sistema operativo de carrera profesional para perfiles tecnológicos.
> **Estado:** Fase de diseño (pre-código). MVP de 30 días definido.
> **Última actualización:** mantener al editar (registrar cambios en `CHANGELOG.md`).

Este es el documento canónico del proyecto: el "porqué", el "qué" y los principios que gobiernan todas las decisiones. Para el **alcance ejecutable** consulta los docs del MVP; este documento describe el **destino** (north star), no la siguiente entrega.

### Mapa de documentación
| Documento | Para qué sirve |
|---|---|
| `PROJECT_BIBLE.md` (este) | Visión canónica, problema, principios, evolución a SaaS. |
| `MVP_DEFINITION.md` | Autoridad de alcance: qué entra y qué queda fuera del MVP. |
| `ROADMAP.md` | Los 6 componentes del MVP, criterios de aceptación e hitos. |
| `ARCHITECTURE.md` | Arquitectura del MVP y estructura del repositorio `career-agent`. |
| `MASTER_PROFILE.md` | Modelo conceptual completo de la fuente única de verdad. |
| `DOMAIN_MODEL.md` | Bounded contexts y modelo de dominio (producto completo). |
| `DECISIONS.md` | Decisiones técnicas (ADRs). |
| `RISK_ANALYSIS.md` | Riesgos técnicos, de producto, de IA y legales. |
| `CHANGELOG.md` | Bitácora de evolución del diseño y, luego, del código. |

> **Regla de prioridad:** para los próximos 30 días, donde los docs de visión y los del MVP difieran, **mandan los del MVP**.

---

## 1. El problema

La búsqueda de empleo en tecnología está rota en tres frentes simultáneos:


1. **El profesional no se conoce a sí mismo en formato estructurado.** Tiene su experiencia repartida en un CV desactualizado, un LinkedIn incompleto, recuerdos y proyectos sin documentar. No existe una *fuente única de verdad* sobre lo que realmente sabe hacer.
2. **Cada postulación exige re-trabajo manual.** Adaptar el CV a cada oferta, escribir una cover letter creíble, identificar qué keywords pide el ATS y qué le falta al perfil es un trabajo lento, repetitivo y de baja calidad cuando se hace deprisa.
3. **Las herramientas existentes resuelven el síntoma equivocado.** Los *ATS checkers* solo cuentan keywords. Los *auto-apply bots* disparan postulaciones masivas de baja calidad que dañan la reputación del candidato y, con frecuencia, **inventan información** para "encajar".

El resultado: candidatos cualificados quedan fuera por presentación deficiente, y candidatos que exageran o mienten pasan filtros pero fracasan después.

## 2. La visión

Construir un **Sistema Operativo de Carrera Profesional** que ayude a un profesional tecnológico a entender su perfil, analizar el mercado y postular con material veraz, personalizado y de alta calidad — manteniendo siempre el control humano sobre cada decisión.

El sistema acompaña todo el ciclo:

```
Oferta → Análisis de requisitos → Match Score → Detección de brechas →
Optimización ATS → Generación de CV → Generación de Cover Letter → Preparación de postulación
```

Y lo hace sobre un cimiento no negociable: **todo lo que el sistema afirma sobre el usuario es verdad y es trazable a información real que el usuario proporcionó.**

## 3. Qué ES y qué NO ES

| Career OS **ES** | Career OS **NO ES** |
|---|---|
| Una fuente única de verdad del perfil profesional (Master Profile) | Un repositorio de currículums sueltos |
| Un motor de análisis y compatibilidad explicable | Un ATS checker que cuenta keywords |
| Un generador de CV/cover letters veraces y personalizados | Un generador de texto que rellena huecos inventando |
| Un copiloto que prepara y asiste postulaciones | Un bot que postula solo, en masa y sin supervisión |
| Un sistema de inteligencia de mercado para tomar decisiones de carrera | Una bolsa de empleo o agregador de ofertas |
| Modular y preparado para escalar a SaaS | Un script monolítico de un solo uso |

## 4. Usuarios objetivo (personas)

- **Persona primaria — "El profesional en transición" (Daniela, Backend Sr.).** Busca cambio activo, postula a 5–15 ofertas/semana, valora calidad sobre cantidad y odia el re-trabajo manual. Es el centro del MVP.
- **Persona secundaria — "El explorador pasivo" (Marco, Data Engineer).** No busca activamente pero quiere entender su posición en el mercado, qué le falta para el siguiente nivel y cuánto vale su perfil. Consume sobre todo *Market Intelligence* y *Gap Analysis*.
- **Persona terciaria — "El junior orientado" (Sofía, recién egresada).** Necesita estructurar un perfil con poca experiencia sin caer en la tentación de inflarlo. La veracidad le protege.
- **Futuro (SaaS B2B) — Career coaches y bootcamps.** Gestionan varios candidatos. Definen el camino de multi-tenant más allá del MVP (ver `ARCHITECTURE.md`).

## 5. Propuesta de valor

> "Convierte tu experiencia real en la mejor versión postulable de ti mismo, sin mentir y sin perder horas."

Tres promesas concretas:

1. **Veracidad con ventaja.** El usuario presenta lo mejor de su perfil real, optimizado para cada oferta, sin inventar nada. La honestidad deja de ser una desventaja competitiva.
2. **Tiempo recuperado.** Lo que antes tomaba una hora por postulación (CV + cover letter + análisis) se reduce a minutos de revisión.
3. **Decisiones informadas.** El usuario entiende su compatibilidad, sus brechas y el mercado — no solo "aplica a ciegas".

## 6. Principios fundamentales (no negociables)

Estos principios gobiernan todas las decisiones de producto y arquitectura. Cualquier feature que los viole se rechaza.

### 6.1 Veracidad (*Truthfulness*)
El sistema **nunca** inventa experiencia, certificaciones, estudios, tecnologías, logros ni responsabilidades. Toda afirmación generada debe ser trazable a un dato real del Master Profile. La optimización (incluida la de keywords) puede **reformular, seleccionar y resaltar** información existente, pero **jamás crear hechos nuevos**. Cuando el perfil no cubre un requisito, el sistema lo señala como brecha — no lo rellena.

### 6.2 Master Profile First
Todo se genera a partir de un **perfil maestro estructurado**, que es la **fuente única de verdad**. CVs, cover letters, análisis y matches son *proyecciones* del Master Profile, nunca fuentes independientes de datos.

### 6.3 Human In The Loop (HITL)
El usuario tiene siempre la decisión final. El sistema **nunca postula automáticamente sin aprobación explícita**. La automatización asiste; el humano aprueba.

### 6.4 Arquitectura modular
Cada componente (perfil, análisis de oferta, matching, generación, etc.) evoluciona de forma independiente, con contratos claros entre módulos. Una fase puede reescribirse sin romper a las demás.

### 6.5 Escalabilidad
La arquitectura se diseña desde el día uno pensando en una posible evolución a SaaS multi-tenant, aunque el MVP sea de un solo usuario. Las decisiones tempranas no deben cerrar esa puerta.

## 7. Diferenciadores

- **Provenance / trazabilidad de afirmaciones:** cada frase del CV generado apunta a la evidencia del perfil que la respalda (ver `MASTER_PROFILE.md`).
- **Match Score explicable:** no es una caja negra; el usuario ve *por qué* el score es ese y qué lo sube o baja (ver `DOMAIN_MODEL.md`).
- **Separación contenido vs. presentación:** los hechos están bloqueados; la IA solo controla framing, orden y redacción.
- **Inteligencia de mercado real:** decisiones basadas en el análisis de cientos/miles de ofertas, no en intuición.

## 8. North Star Metric y métricas de apoyo

- **North Star:** *Postulaciones de alta calidad enviadas con aprobación del usuario* (calidad = generadas desde el Master Profile, revisadas y aprobadas por el humano).
- **Métricas de apoyo:**
  - % de afirmaciones generadas con provenance verificada (objetivo: 100%).
  - Tiempo medio de oferta-a-postulación-lista.
  - Tasa de edición del usuario sobre el CV generado (proxy de calidad: menos edición = mejor borrador).
  - Match Score medio de las ofertas a las que el usuario decide postular.
  - Retención semanal (W1/W4).

## 9. No-goals (explícitos)

Para proteger el foco, en el horizonte actual **no** construimos:
- Un agregador o scraper masivo de ofertas (la extensión analiza lo que el usuario ya ve en su sesión).
- Postulación automática sin revisión humana.
- Una red social, mensajería o features de comunidad.
- Generación de contenido no respaldado por el perfil ("redacta que sé Kubernetes aunque no sepa").
- Soporte a dominios no tech en el MVP (se evaluará después).

## 10. Visión a largo plazo (evolución a SaaS)

El producto nace como herramienta de un solo profesional, pero el camino estratégico es:

1. **MVP (single-user):** un usuario, su Master Profile, su flujo oferta→postulación.
2. **Multi-perfil / SaaS B2C:** cuentas, suscripción, límites de uso, panel.
3. **SaaS B2B:** workspaces para coaches/bootcamps que gestionan varios candidatos con aislamiento de datos.
4. **Plataforma:** API pública, marketplace de plantillas de CV, integraciones.

Las decisiones de arquitectura (multi-tenancy lógica desde el modelo de datos, abstracción del proveedor de IA, modularidad por dominios) se toman hoy para que esa evolución sea **migración incremental, no reescritura**. Ver `DECISIONS.md` y `ARCHITECTURE.md`.

---

### Documentos relacionados
- `ROADMAP.md` — fases del MVP, criterios de aceptación e hitos (DoD).
- `ARCHITECTURE.md` — arquitectura técnica y estructura de repositorio.
- `MASTER_PROFILE.md` — la fuente única de verdad.
- `DOMAIN_MODEL.md` — modelo de dominio y lenguaje ubicuo.
- `DECISIONS.md` — decisiones técnicas (ADRs).
- `RISK_ANALYSIS.md` — riesgos y estrategia anti-deuda técnica.