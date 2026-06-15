# MASTER_PROFILE.md

> El **Master Profile** es la **fuente única de verdad** del usuario. Todo artefacto del sistema (match, CV, cover letter, análisis) es una *proyección* de este perfil. Nada factual se genera fuera de él.
> Este documento define su representación conceptual, su modelo de evidencia/provenance, sus reglas de validación y su versionado. No contiene esquema SQL ni código (ver `DOMAIN_MODEL.md` para entidades y relaciones).

---

## 1. Principio rector: el perfil como conjunto de *claims* atómicos

En lugar de tratar el perfil como un blob de texto ("mi CV"), lo modelamos como una colección de **afirmaciones atómicas y tipadas** (*claims*). Cada *claim* es una unidad mínima de verdad sobre el usuario.

> **Ejemplo:** "Lideré la migración de un monolito a microservicios en Acme (2021–2023), reduciendo el tiempo de despliegue de 2h a 10min" no es un texto: es un *claim* de tipo logro, ligado a la experiencia "Acme · Backend Lead", con métricas estructuradas y, opcionalmente, evidencia.

Esto es lo que hace posible la **Veracidad por diseño**: cuando el generador de CV produce una frase, esa frase debe poder mapearse a uno o más *claims*. El **Veracity Guard** (ver `ARCHITECTURE.md`) lo verifica.

## 2. Estructura del Master Profile

El perfil se compone de los siguientes bloques. Cada elemento listable es, en el fondo, un *claim* o un agregado de *claims*.

### 2.1 Información personal (`PersonalInfo`)
- Nombre, headline/título profesional, ubicación, modalidad preferida (remoto/híbrido/presencial), disponibilidad.
- Datos de contacto (email, teléfono, enlaces: LinkedIn, GitHub, portfolio).
- **Sensibilidad:** PII — cifrado en reposo, nunca en logs/URLs (ver seguridad en `ARCHITECTURE.md`).
- Preferencias de búsqueda: roles objetivo, seniority objetivo, expectativa salarial, sectores de interés/exclusión.

### 2.2 Skills (`Skill`)
- Skill **normalizada** contra la **Taxonomía de Skills** canónica (ver §4). Evita duplicados ("JS"/"JavaScript").
- Atributos: categoría (lenguaje, framework, herramienta, cloud, soft skill, dominio), nivel auto-declarado, años de uso, última vez usada, ¿es "core" para el usuario?
- **Evidencia opcional:** ligada a experiencias/proyectos donde se usó (esto refuerza la veracidad: una skill "respaldada" vale más que una auto-declarada).

### 2.3 Experiencia (`Experience`)
- Empresa, rol/título, fechas (inicio, fin o "actual"), modalidad, ubicación, industria.
- **Responsabilidades** (claims) y **logros** (claims con métricas cuando existan).
- Skills usadas (referencias a §2.2).
- Tipo de empleo (full-time, contractor, freelance, prácticas).

### 2.4 Proyectos (`Project`)
- Nombre, descripción, rol, contexto (laboral, personal, open source, académico).
- Tecnologías usadas, enlaces (repo, demo), resultados/impacto (claims).
- Relación opcional con una experiencia.

### 2.5 Educación (`Education`)
- Institución, título/grado, campo de estudio, fechas, estado (completado/en curso), logros académicos relevantes.

### 2.6 Certificaciones (`Certification`)
- Nombre, entidad emisora, fecha de obtención, fecha de expiración (si aplica), ID/credencial verificable, enlace.

### 2.7 Idiomas (`Language`)
- Idioma, nivel (marco estándar tipo CEFR), ¿certificado? (referencia a certificación si existe).

### 2.8 Evidencias (`Evidence`)
- El mecanismo de **provenance**. Una evidencia respalda uno o más *claims*.
- Tipos: certificado, enlace verificable (repo, artículo, demo), referencia, documento adjunto, declaración del usuario (el nivel más débil de evidencia, pero explícito).
- Cada evidencia tiene un **nivel de fuerza** (verificable externamente > documento > auto-declarado).

### 2.9 Reglas de validación (`ValidationRules`)
- El conjunto de invariantes que mantienen el perfil consistente y veraz (ver §5).

## 3. Modelo de Provenance (clave de la veracidad)

```
                 ┌─────────────┐
                 │   Claim      │  (afirmación atómica: logro, skill, fecha…)
                 └──────┬──────┘
                        │ respaldado por (0..n)
                        ▼
                 ┌─────────────┐
                 │  Evidence    │  (certificado, repo, doc, auto-declarado)
                 └─────────────┘

  Documento generado (CV / Cover Letter)
        │ cada afirmación factual
        ▼
   referencia ⟶ Claim(s)  ⟶  Evidence(s)
        ▲
        │ El Veracity Guard recorre esta cadena: si una afirmación del
        │ documento no resuelve a un Claim del perfil ⇒ se bloquea/marca.
```

Reglas de provenance:
- **Toda afirmación factual de cualquier salida** debe resolver a ≥1 *claim* del perfil.
- Un *claim* **puede** existir sin evidencia (auto-declarado), pero queda etiquetado como tal y el sistema puede sugerir reforzarlo.
- La optimización ATS y la generación **nunca crean claims**; solo seleccionan, reordenan y reformulan los existentes.
- Las **brechas** son la contrapartida honesta: cuando una oferta pide algo que no existe como *claim*, se reporta como brecha en vez de inventarse.

## 4. Taxonomía de Skills (normalización)

Un componente compartido (no exclusivo del perfil; lo usan también Job Analyzer y Match Engine):

- **Catálogo canónico** de skills con: nombre canónico, alias/sinónimos ("JS", "ECMAScript" → "JavaScript"), categoría, y relaciones (p. ej. "React" *is-a* framework de "JavaScript").
- **Función:** toda skill entrante (del perfil o de una oferta) se normaliza a su forma canónica antes de comparar. Sin esto, el matching produce falsos negativos.
- **Evolución:** el catálogo crece con el tiempo; las skills no reconocidas se registran como candidatas a revisión (no se descartan).

## 5. Reglas de validación (invariantes)

El motor de validación impide estados imposibles o no veraces. Ejemplos de reglas:

- **Temporales:** fecha de fin ≥ fecha de inicio; no solapamientos imposibles según el tipo de empleo; "actual" implica sin fecha de fin.
- **Referenciales:** una skill referida por una experiencia debe existir en el catálogo de skills del perfil; una evidencia debe respaldar al menos un *claim*.
- **De veracidad:** un *claim* de logro con métrica debe tener la métrica estructurada (no "mucho" sino un valor); las certificaciones con expiración pasada se marcan como caducadas (no se ocultan).
- **De completitud (no bloqueante):** el sistema señala vacíos que reducen la calidad de las salidas (p. ej. experiencia sin logros), pero no inventa para rellenarlos.
- **De consistencia de niveles:** un idioma "certificado" debe enlazar a una certificación real.

Las reglas se dividen en **duras** (bloquean el guardado / la generación) y **blandas** (advertencias que guían al usuario).

## 6. Versionado del perfil

- El Master Profile es **versionado**: cada cambio significativo produce una versión consultable.
- Beneficios: trazabilidad ("¿con qué versión del perfil se generó este CV?"), reproducibilidad de salidas, y posibilidad de revertir.
- Los artefactos generados (CV, match) guardan la **referencia a la versión del perfil** con la que se produjeron.

## 7. Representación canónica e interoperabilidad

- El perfil se puede exportar/importar como **JSON canónico** versionado (un *schema* de perfil con número de versión).
- Esto habilita: portabilidad de datos (derecho del usuario), pruebas con perfiles de ejemplo (golden profiles para evaluar la IA), e importación inicial desde un CV existente (parseo asistido, siempre con revisión humana antes de aceptar los *claims*).

## 8. Ciclo de vida de un dato del perfil

```
Captura (manual o import asistido)
   → Normalización (skills a taxonomía)
   → Validación (reglas duras/blandas)
   → Almacenamiento como Claim (+Evidence opcional)
   → Disponible para proyección (match, CV, cover letter)
   → El Veracity Guard lo usa como autoridad al validar salidas
```

## 9. Cómo este diseño cumple los principios

| Principio | Cómo lo materializa el Master Profile |
|---|---|
| Veracidad | Claims atómicos + provenance + Veracity Guard; generación nunca crea hechos |
| Master Profile First | Es la única fuente; todo lo demás es proyección con referencia de versión |
| Human In The Loop | Import y cambios pasan por validación y aceptación del usuario |
| Modularidad | Taxonomía de skills y perfil son componentes con contratos propios |
| Escalabilidad | Estructura JSON canónica + propiedad por usuario lista para multi-tenant |

---

### Documentos relacionados
- `DOMAIN_MODEL.md` — entidades, agregados, value objects y eventos.
- `ARCHITECTURE.md` — Veracity Guard, taxonomía y capa de IA.
- `PROJECT_BIBLE.md` — principios fundamentales.