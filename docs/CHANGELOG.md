# CHANGELOG

Registro de cambios del proyecto **career-agent** (producto: Career OS · Polaris).

El formato se basa en [Keep a Changelog](https://keepachangelog.com/) y el versionado en [SemVer](https://semver.org/).
En esta etapa **pre-código**, las versiones corresponden a iteraciones de **diseño/documentación**, no a releases de software.

## [Unreleased]
### Planned
- Implementación del MVP (M0 setup + F1–F6) según `ROADMAP.md` y `ARCHITECTURE.md`.

## [0.3.0] — 2026-06-14 — Reestructuración del repositorio
### Changed
- Estructura del repositorio reorganizada a `career-agent/` con `docs/` en MAYÚSCULAS.
- `vision.md` → **`PROJECT_BIBLE.md`** (ahora documento canónico, con mapa de documentación).
- `milestones.md` **fusionado** dentro de `ROADMAP.md` (sección "Hitos y Definition of Done").
- `technical-decisions.md` → `DECISIONS.md`; `risk-analysis.md` → `RISK_ANALYSIS.md`; `domain-model.md` → `DOMAIN_MODEL.md`; `master-profile.md` → `MASTER_PROFILE.md`; `mvp-definition.md` → `MVP_DEFINITION.md`.
- `ARCHITECTURE.md`: estructura de repositorio actualizada (`backend/`, `frontend/`, `extension/` placeholder, `.github/`).
### Added
- `CHANGELOG.md` (este archivo).
- `README.md` raíz (entrada + índice de documentación).
- Esqueletos de carpetas: `backend/`, `frontend/`, `extension/` (placeholder post-MVP), `.github/workflows/`.
### Removed
- `docs/README.md` (su función de índice pasa al `README.md` raíz).
- Carpeta anterior `career-os/` (reemplazada por `career-agent/`).

## [0.2.0] — 2026-06-14 — Simplificación a MVP de 30 días
### Changed
- Alcance reducido a **6 componentes**: Master Profile, Job Analyzer, Match Engine, Resume Generator, Cover Letter Generator, Application Tracker.
- `ROADMAP.md`, `ARCHITECTURE.md` y los hitos reescritos al alcance del MVP (monolito modular, layering ligero).
### Added
- `MVP_DEFINITION.md`: autoridad de alcance (dentro vs fuera del MVP).
- Mecanismo de veracidad del MVP: generación restringida + provenance-lite + revisión humana (en lugar de un Veracity Guard automático).
### Removed (del alcance del MVP)
- Market Intelligence, Career Gap Analysis, ATS Optimization como componente separado, Browser Extension, Assisted Apply, Automation Layer.
- Capacidades técnicas prematuras: Veracity Guard automático, embeddings/matching híbrido, eventos de dominio, Prompt Registry, versionado de perfil, multi-tenancy (account/tenant), arquitectura hexagonal completa, caching/worker.
### Fixed
- Inconsistencia de release de la Fase 4 (estaba a la vez en "v1.1" y "GA v1").
- Ambigüedad del término "gap" (ahora keyword-gap dentro del Match Engine).
- Contradicción Market Intelligence (≥1.000 ofertas) vs regla de no-scraping (se declara dependiente de escala de datos).

## [0.1.0] — 2026-06-14 — Diseño inicial completo
### Added
- Diseño completo del producto en 8 documentos: visión, roadmap (11 fases), arquitectura, master profile, modelo de dominio, decisiones técnicas, hitos y análisis de riesgos.
- Principios fundamentales: Veracidad, Master Profile First, Human In The Loop, Modularidad, Escalabilidad.