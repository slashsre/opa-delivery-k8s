# Política de seguridad

## Alcance

Este repositorio es un **laboratorio / proyecto de ejemplo** pensado para entornos locales o de prueba. No debe usarse en producción tal cual. Los certificados, claves y credenciales de ejemplo que pueda contener son **ficticios o de laboratorio**.

## Versiones soportadas

Solo se mantiene la rama `main`.

## Cómo reportar una vulnerabilidad

**No abra un issue público.** Use el reporte privado de GitHub:

1. Pestaña **Security** → **Report a vulnerability**
   (https://github.com/slashsre/opa-delivery-k8s/security/advisories/new)
2. Incluya: descripción, archivo afectado, pasos para reproducir e impacto.

Se responderá en un plazo de 7 días hábiles.

## Si encuentra un secreto real en el repositorio

Repórtelo por el canal privado anterior. Aunque se elimine del archivo, sigue en el historial de Git: el secreto debe **rotarse** y después limpiarse del historial.

## Controles activos

| Control | Qué protege |
|---|---|
| Secret scanning + push protection | Bloquea pushes que contienen credenciales conocidas |
| Dependabot (alerts, security updates y version updates) | Mantiene las dependencias al día |
| CodeQL | Análisis estático del código |
| Ruleset `protect-main` | PR obligatorio, sin force-push ni borrado de `main`, historial lineal |
| Aprobación de workflows de forks | Los PRs de contribuidores externos no ejecutan Actions sin revisión |
