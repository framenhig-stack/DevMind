---
name: devops-engineering
description: Disena y revisa CI/CD, Dockerfiles, Docker Compose, infraestructura como codigo (Terraform/CDK/Bicep), estrategias de despliegue, rollback y observabilidad operativa. No usar para seleccion de arquitectura/costes cloud (usar cloud-architecture).
---

# Skill: DevOps Engineering

## Checklist operativo
1. **Contenedores (Docker):** imagenes ligeras y fijadas por version/tag especifico (no `latest` en produccion), builds multi-stage, usuario no-root, `.dockerignore` completo y cero secretos en capas (`ENV`/`ARG` o copias de `.env`).
2. **CI/CD:** pasos reproducibles y rapidos (lint -> test -> build -> escaneo basico -> deploy), permisos minimos en tokens de pipeline (`GITHUB_TOKEN` read-only por defecto) y aprobacion manual para produccion.
3. **Infraestructura como codigo (IaC):** codigo declarativo, estado remoto seguro fuera de Git, siempre revisar `plan`/`diff` antes de `apply` y nunca versionar archivos `.tfstate` ni variables sensibles.
4. **Despliegue y rollback:** healthchecks reales, estrategia de despliegue segura y procedimiento claro de rollback antes de liberar.
5. **Observabilidad:** logs estructurados, trazas/metricas basicas y alertas accionables (sin imprimir tokens ni PII en logs).

## Limites
- Nunca ejecutes despliegues, `terraform apply/destroy`, `docker push` ni cambios en pipelines remotos sin aprobacion humana explicita.
- Pide confirmacion antes de ejecutar scripts de instalacion o imagenes de terceros no verificadas.