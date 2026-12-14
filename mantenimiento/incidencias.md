# Incidencias de salud

Este archivo lo rellena automáticamente el flujo **Salud semanal**
(`.github/workflows/salud-semanal.yml`) cuando encuentra problemas: compilación
fallida, enlaces externos rotos o vulnerabilidades en dependencias.
Si una semana no hay problemas, no se añade nada.

Las tareas programadas de Claude Code leen este archivo y, cuando resuelven una
incidencia, lo indican en `mantenimiento/bitacora.md`.

## 2026-12-14 23:14 (hora de Madrid) · revisión semanal

Ejecución: https://github.com/cReaM17/mi-web/actions/runs/49406027153

- ✓ Compilación correcta
- ✓ Enlaces externos correctos

### ✗ Vulnerabilidades en dependencias (npm audit --omit=dev)
```
# npm audit report

css-what  2.0.0 - 8.0.0
Severity: moderate
css-what accepts and re-emits raw CSS structural delimiters in selectors (scope-escape / CSS injection in consumers) - https://github.com/advisories/GHSA-4x64-245j-54h4
css-what: Deeply nested selectors overflow the parser call stack - https://github.com/advisories/GHSA-2xp8-p559-r942
css-what: Serializing deeply nested selector ASTs exhausts the call stack - https://github.com/advisories/GHSA-9j36-46c5-8qff
fix available via `npm audit fix --force`
Will install astro@5.15.9, which is a breaking change
node_modules/css-what
  css-select  2.1.0 - 6.0.0
  Depends on vulnerable versions of css-what
  node_modules/css-select
    svgo  >=2.0.0
    Depends on vulnerable versions of css-select
    Depends on vulnerable versions of css-what
    node_modules/svgo
      astro  >=5.16.0
      Depends on vulnerable versions of svgo
      node_modules/astro

4 moderate severity vulnerabilities

To address all issues (including breaking changes), run:
  npm audit fix --force
```
