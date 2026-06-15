# RISK_ANALYSIS.md

> Análisis de riesgos de Career OS (Polaris): técnicos, de producto, específicos de IA y legales/cumplimiento. Cada riesgo lleva probabilidad, impacto y mitigación. Cierra con la estrategia para evitar deuda técnica.
> Escala: Probabilidad/Impacto = Baja / Media / Alta.

---

## 1. Matriz resumen (top riesgos)

| ID | Riesgo | Prob. | Impacto | Categoría |
|---|---|---|---|---|
| R-01 | Alucinación / invención de datos en salidas | Alta | Alta | IA / Producto |
| R-02 | Coste de IA fuera de control | Media | Alta | IA / Negocio |
| R-09 | Scraping/ToS de plataformas (extensión) | Media | Alta | Legal |
| R-12 | Manejo de PII y cumplimiento (GDPR) | Media | Alta | Legal / Técnico |
| R-04 | Calidad insuficiente del parsing de ofertas | Media | Alta | IA / Técnico |
| R-15 | Construir features avanzadas antes de validar el core | Media | Alta | Producto |
| R-03 | Latencia de IA degrada la UX | Media | Media | IA / UX |
| R-13 | Automatización daña la reputación del candidato | Baja | Alta | Producto / Legal |

---

## 2. Riesgos de IA

### R-01 — Alucinación / invención de datos *(crítico)*
- **Descripción:** un LLM puede generar experiencia, skills o logros que el usuario no tiene, violando el principio rector de Veracidad.
- **Prob./Impacto:** Alta / Alta.
- **Mitigación:**
  - Modelo de **claims atómicos + provenance** (`MASTER_PROFILE.md`): la verdad existe a nivel de afirmación, no de texto.
  - **Veracity Guard** post-generación (ADR-0008): valida que cada afirmación factual resuelve a un claim; bloquea o marca lo demás.
  - **Separación contenido/presentación:** los hechos están bloqueados; la IA solo controla framing y redacción.
  - **Tests adversariales** (ADR-0014): se inyectan afirmaciones falsas a propósito; el Guard debe atraparlas en CI.
  - HITL: el usuario revisa antes de exportar/enviar.
- **Riesgo residual:** bajo si el Guard se mantiene y se evalúa continuamente.

### R-02 — Coste de IA fuera de control
- **Descripción:** llamadas a modelos caros por-oferta (sobre todo en Market Intelligence con miles de ofertas) disparan el coste.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** determinista primero; embeddings (baratos) para similitud y batch; LLM caro solo donde aporta; caching por (input+prompt+modelo); presupuestos de coste por tarea medidos y vigilados; routing por coste vía `LLMProvider` (ADR-0005).

### R-03 — Latencia degrada la UX
- **Descripción:** generar CV/cover letter o analizar una oferta puede tardar y frustrar.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** trabajo pesado asíncrono con feedback de progreso; caching; pre-cálculo de matches al actualizar perfil/oferta; streaming de la parte textual.

### R-04 — Parsing de ofertas insuficiente
- **Descripción:** ofertas mal redactadas o con formatos raros producen `StructuredJob` incorrectos, contaminando match y generación.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** salidas estructuradas validadas (ADR-0006); golden dataset etiquetado + métricas en CI (M2); guardar el texto original (`RawSource`) para reproceso al mejorar el parser; señalar baja confianza al usuario en vez de fallar en silencio.

### R-05 — Drift de prompts/modelos
- **Descripción:** cambiar un prompt o que el proveedor actualice un modelo degrada salidas sin avisar.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** Prompt Registry versionado (ADR-0007); versión de prompt+modelo registrada en cada artefacto; golden tests de regresión en CI antes de promover cambios.

### R-06 — Sesgo en match/generación
- **Descripción:** la IA puede introducir sesgos (de redacción, de evaluación) que perjudiquen a ciertos perfiles.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** scores con sub-scores explicables y auditables (no caja negra); evaluación con perfiles diversos; el match prioriza señales objetivas (taxonomía) sobre juicio libre del LLM.

## 3. Riesgos técnicos

### R-07 — Acoplamiento entre módulos (deuda estructural)
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** arquitectura hexagonal y contratos explícitos (ADR-0004); ningún dominio toca tablas de otro; comunicación por servicios/eventos. (Ver §6.)

### R-08 — Migraciones de datos riesgosas a medida que evoluciona el esquema
- **Prob./Impacto:** Media / Media.
- **Mitigación:** toda evolución es migración Alembic revisada (ADR-0003); JSONB para partes flexibles reduce migraciones; versionado del perfil amortigua cambios de forma.

### R-14 — Complejidad del versionado del perfil
- **Descripción:** versionar el perfil y referenciarlo desde matches/documentos añade complejidad.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** mantener el versionado simple (snapshots inmutables referenciados por id); no sobre-ingenierizar (no necesitamos diffs granulares en el MVP).

## 4. Riesgos legales y de cumplimiento

### R-09 — Scraping / Términos de Servicio (extensión) *(crítico)*
- **Descripción:** analizar ofertas de LinkedIn/GetOnBoard puede violar sus ToS; el scraping masivo es un riesgo legal y de reputación real.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** **análisis on-page iniciado por el usuario, no scraping** (ADR-0012); la extensión solo lee lo que el usuario ya ve en su sesión, a su petición; sin recolección en segundo plano. **Gate legal** explícito antes de publicar la extensión (M10). Market Intelligence se alimenta de fuentes permitidas y de lo que los usuarios analizan voluntariamente.
- **Acción:** revisar ToS de cada plataforma soportada y las políticas de Chrome Web Store antes de release.

### R-12 — PII y GDPR *(crítico)*
- **Descripción:** el perfil contiene datos personales sensibles.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** cifrado en reposo de campos sensibles; PII nunca en logs/URLs; mínimos privilegios; export/borrado de datos habilitado por la estructura JSON canónica (derechos del usuario); aislamiento de datos preparado para multi-tenant (ADR-0010).

### R-13 — La automatización daña la reputación del candidato
- **Descripción:** Assisted Apply / Automation mal usadas podrían enviar postulaciones de baja calidad o no deseadas a nombre del usuario.
- **Prob./Impacto:** Baja / Alta.
- **Mitigación:** HITL estricto (ADR-0012 y modelo de dominio): ningún envío sin aprobación humana registrada; automatización limitada a tareas reversibles/idempotentes; auditoría completa; salida detrás de feature flags y gates legales (M11–M12).

### R-16 — Responsabilidad por decisiones de carrera
- **Descripción:** el usuario podría atribuir al sistema malas decisiones (no conseguir empleo, salario sugerido).
- **Prob./Impacto:** Baja / Media.
- **Mitigación:** el sistema informa y asiste, no decide ni garantiza; lenguaje de producto claro sobre su rol; insights con fecha de corte y supuestos explícitos.

## 5. Riesgos de producto

### R-15 — Construir lo avanzado antes de validar el core *(crítico para el foco)*
- **Descripción:** la tentación de saltar a la extensión/automatización (lo "cool") antes de validar que el match y la generación veraz aportan valor.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** roadmap por dependencias y MVP acotado, con gates por hito (`ROADMAP.md`); las fases avanzadas (extensión, asistencia, automatización) detrás de flags; North Star centrado en *postulaciones de calidad aprobadas*, no en automatización.

### R-17 — Fricción de creación del Master Profile (adopción)
- **Descripción:** estructurar el perfil completo es trabajo; si es tedioso, el usuario abandona antes de ver valor.
- **Prob./Impacto:** Media / Alta.
- **Mitigación:** import asistido desde CV existente (parseo + revisión humana de claims); creación progresiva (el perfil mejora con el uso); mostrar valor temprano (un match útil con perfil parcial); reglas de completitud que guían sin bloquear.

### R-18 — Calidad percibida de CV/cover letters
- **Descripción:** si los borradores requieren mucha edición, el valor cae.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** métrica de tasa de edición como proxy de calidad (`PROJECT_BIBLE.md`); golden profiles + evaluación; plantillas profesionales; iteración guiada por feedback.

### R-19 — Veracidad como desventaja percibida
- **Descripción:** competidores que "inflan" perfiles podrían parecer más efectivos a corto plazo.
- **Prob./Impacto:** Media / Media.
- **Mitigación:** posicionar la veracidad como ventaja sostenible (pasar filtros y *también* las entrevistas); maximizar la presentación honesta para que el usuario compita sin mentir; comunicar el riesgo de mentir (fracaso en entrevista, daño reputacional).

## 6. Estrategia para evitar deuda técnica

La deuda técnica se previene por diseño, no se "limpia" después. Pilares:

1. **Fronteras antes que features.** Los *bounded contexts* y sus contratos (ADR-0004) se respetan siempre; el interior de un módulo se puede reescribir sin afectar al resto. Esto convierte el refactor en algo barato y seguro.
2. **El dominio no depende de detalles.** DB, proveedor de IA y framework de API están detrás de puertos (ADR-0003, 0005, 0002). Cambiarlos no toca las reglas de negocio.
3. **Migraciones y datos disciplinados.** Cero cambios manuales de esquema; todo por Alembic revisado; JSONB donde la rigidez sería contraproducente.
4. **IA tratada como código de producción.** Prompts versionados, salidas estructuradas, golden datasets en CI, Veracity Guard con tests adversariales. Nada de "tocar el prompt y rezar".
5. **Definition of Done que incluye documentación.** Doc/ADR desactualizado = bug. La arquitectura "real" y la documentada no divergen (`ARCHITECTURE.md` §13).
6. **Presupuestos medidos.** Coste y latencia de IA tienen presupuesto por tarea; superarlo es un fallo a corregir, no a normalizar.
7. **Riesgo aislado por flags.** Las capacidades sensibles (Assisted Apply, Automation) viven detrás de feature flags y gates legales; no contaminan el core ni se mezclan con el MVP.
8. **Pirámide de tests sana.** Mucho test unitario de dominio (rápido, sin IO), integración sobre repos/DB, contrato sobre API, E2E selectivo. Evita la inversión de la pirámide que ralentiza el desarrollo.

> Principio: **la modularidad y la veracidad no son features, son restricciones de diseño.** Toda decisión se evalúa contra ellas; lo que las viola no entra, sin importar cuánto "valor rápido" prometa.

---

### Documentos relacionados
- `DECISIONS.md` — ADRs que mitigan estos riesgos.
- `ROADMAP.md` — gates de hito y secuenciación que controlan el riesgo de producto.
- `MASTER_PROFILE.md` / `ARCHITECTURE.md` — provenance y Veracity Guard (mitigación de R-01).