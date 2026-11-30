# Paso 5.1 — Introducción a la Gestión de Riesgos

> **Líder del ejercicio de *tailoring*:** Manuel Restrepo
> **Revisor :** 


## 1. Introducción

### 1.1 Propósito del documento

Este documento define cómo el equipo llevará a cabo la **gestión de riesgos** de PetTracker , adaptando la ISO/IEC/IEEE 12207:2017 y CMMI al proyecto. Establece la estrategia, los roles, los parámetros de análisis, el tratamiento y monitoreo. 
#### Insumos: 
* línea base de requisitos (Paso 2)
* el mapa de procesos (*Gestión de riesgos 6.3.4* quedó seleccionado como proceso estratégico) 
* la declaración de alcance, la EDT y el modelo de ciclo de vida concurrente.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[02b-Actores]], [[02e-Requisitos-Interfaz]] e Issues `tipo:funcional` / `tipo:no-funcional` | Interesados, requisitos de interfaz (RI-01 a RI-09), RF y RNF | Insumo: los umbrales de los RNF definen qué significa "impacto alto" |
| [[03a-Mapa-Procesos-Caracterizacion]] | Caracterización de *Gestión de riesgos (6.3.4)* | Insumo: entradas, actividades, salidas y recursos del proceso |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones, exclusiones y EDT (paquete **1.1.3**) | Insumo: contexto de riesgos y fronteras del alcance |
| [[04c-Modelo-Ciclo-Vida]] | Modelo concurrente en dos ramas (firmware / plataforma-app) | Insumo: ubica los riesgos en etapas y en el punto de integración |
| Issues con label `riesgo` + vista **Registro de Riesgos** del Project | Un issue `[RSG-XX]` por riesgo u oportunidad | Resultado de este proceso (perfil y línea base de riesgos) |
| [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]] | Estimación, cronograma y reservas | Consumidor: las acciones preventivas se vuelven actividades `[ACT-XX]` y los riesgos altos dimensionan la reserva de contingencia |
| [[08b-Contrato]] | Contrato | Consumidor: los riesgos con estrategia *Evitar* o *Transferir* se convierten en cláusulas |
