---
name: cloud-architecture
description: Disena y evalua arquitecturas cloud en AWS y Azure (seleccion de servicios, redes, seguridad IAM, escalabilidad, resiliencia y control de costes FinOps). No usar para pipelines CI/CD o Dockerfiles (usar devops-engineering).
---

# Skill: Cloud Architecture (AWS & Azure)

## Checklist de arquitectura
1. **Adecuacion y simplicidad:** prefiere servicios gestionados simples cuando el trafico inicial es bajo (evita clusters complejos sin demanda justificada).
2. **Seguridad e IAM:** principio de minimo privilegio en roles/politicas, cifrado en transito y reposo, gestion de secretos en gestor dedicado (ej. Secrets Manager / Key Vault) y cero llaves estaticas en codigo o repos.
3. **Costes (FinOps):** identifica los principales impulsores de gasto (computo, storage, egreso de red, nat gateways, bases de datos siempre encendidas) y recomienda limites de presupuesto/alertas de facturacion antes de desplegar.
4. **Escalabilidad y resiliencia:** separa entornos (dev/staging/prod), define backups/recuperacion (RPO/RTO acordes al proyecto) y disena puntos de fallo controlados.
5. **Observabilidad base:** metricas, logs estructurados y alarmas minimas desde el primer despliegue.

## Limites
- No inventes precios exactos ni limites vigentes de servicios sin consultar documentacion oficial actualizada.
- **Prohibido** ejecutar comandos que creen recursos de pago o borren infraestructura cloud sin aprobacion humana explicita.
- Nunca leas ni imprimas `~/.aws`, `~/.azure` ni credenciales cloud.