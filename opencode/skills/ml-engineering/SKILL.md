---
name: ml-engineering
description: Disena y evalua pipelines de Machine Learning clasico y deep learning (datasets, preprocesamiento, validacion sin data leakage, baselines, experimentos, metricas y despliegue de inferencia). No usar para arquitectura RAG/agentes LLM (usar ai-systems).
---

# Skill: ML Engineering

## Flujo disciplinado
1. **Definicion del problema:** tipo de tarea, metrica principal alineada al negocio/objetivo (y metrica de error critico) antes de entrenar nada.
2. **Calidad de datos y fuga (*data leakage*):** revisa desbalance, nulos, duplicados, drift y que el split train/val/test respete grupos o tiempo (ej. `GroupKFold` / temporal split). Ajusta scalers/encoders **solo** en train.
3. **Baseline obligatorio:** implementa primero un modelo simple y rapido (ej. heuristica, regresion logistica, modelo lineal o arbol sencillo) para tener un piso real de comparacion.
4. **Reproducibilidad:** fija semillas aleatorias, versiona configuracion/features y registra artefactos y parametros de cada corrida.
5. **Evaluacion rigurosa:** analiza matrices de confusion, curvas PR/ROC, calibracion, slices de error y sobreajuste (train vs val).
6. **Inferencia y operacion:** define latencia objetivo, formato de entrada/salida, manejo de valores fuera de distribucion y coste de entrenamiento/serving.

## Limites
- No inventes resultados, metricas ni hiperparametros optimos sin ejecutar el experimento.
- Pide confirmacion antes de descargar datasets grandes, instalar librerias pesadas o lanzar entrenamientos costosos en GPU/cloud.