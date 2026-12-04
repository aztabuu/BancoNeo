---
title: Análisis de precisión de estimación e integración final
---
## Inventario de HU del Hito 2 y su estado real

| HU | Descripcion | Estimacion Hito 2 | Estado (Label Issue) |
|----|-------------|-------------------|----------------------|
| HU07 | Sugerencia proactiva de Prestamos | 5 | Desarrollado |
| HU08 | Visualización de Probabilidad de Aprobación | 5 | Sin Desarrollar |
| HU09 | Precalificación Express | 2 | Desarrollado |
| HU10 | Extracción Automática de Datos desde Documentos | 13 | Desarrollado |
| HU11 | Validación de Integridad de Documentos | 8 | Sin Desarrollar |

Implementadas: HU07, HU09, HU10

No implementadas: HU08, HU11

## Analisis de precisión - HU implementadas

| HU | Estimacion (SP) | Esfuerzo real | ¿Coincide con lo estimado? | Resultado |
|----|-----------------|---------------|----------------------------|-----------|
| HU07 | 5 | Lógica del cálculo y la estructura base(3 horas) - Interfaz y visualización de la oferta(2 horas) - Integración con el flujo existente(4 horas) . Total: 9 horas | \~1.8 horas por punto | Estimacion correcta |
| HU09 | 2 | Desarrollo de flujo, interfaz, logica e integracion. Total: 4 horas | \~2.0 horas por punto | Estimacion correcta |
| HU10 | 13 | Configuración de la interfaz y eventos de usuario (3 horas) - Lógica de extracción de datos y autocompletado(4 horas) - Interfaz de carga de documentos y autocompletado(2 horas). Total: 9 horas | No, se estimo como la mas compleja pero costo lo mismo que HU07 | Sobreestimada |

A partir de las HU bien alineadas (HU07 y HU09) la "velocidad" del equipo es de aproximadamente 2 horas por Story Point. Siguiendo esta linea la HU10 se estimaria en 26 horas, lo cual esta lejos de la realidad de 9 horas que tomo realizarla, por ende la HU10 queda sobreestimada.

## Re-estimación mediante Planning Poker — HUs no implementadas del Hito 2

### Contexto y motivación

Durante el Hito 2 el equipo no alcanzó a implementar HU08 (Visualización de Probabilidad de Aprobación) y HU11 (Validación de Integridad de Documentos). Con la experiencia acumulada en ese hito —especialmente la sobreestimación de HU10 (estimada en 13 SP pero ejecutada en \~9 horas, equivalente a \~4-5 SP reales)— el equipo coordinó una nueva sesión de Planning Poker para re-estimar estas historias con mayor precisión.

---

### Escala utilizada

Se mantiene la secuencia de Fibonacci reducida: **1 — 2 — 3 — 5 — 8 — 13**

Sin embargo, a partir del Hito 2 el equipo acordó calibrar los valores con la referencia empírica obtenida:

| Story Points | Referencia empírica (horas aprox.) | Descripción de complejidad |
|--------------|------------------------------------|----------------------------|
| 1 | \~2 h | Cambio trivial, sin lógica nueva |
| 2 | \~4 h | Lógica simple, sin dependencias externas (ej. HU09) |
| 3 | \~6 h | Lógica moderada o integración sencilla |
| 5 | \~10 h | Lógica compleja o múltiples capas (ej. HU07) |
| 8 | \~16 h | Alta complejidad con incertidumbre técnica |
| 13 | \~26 h | Máxima incertidumbre o investigación necesaria |

> Esta calibración surgió de las HUs bien estimadas del Hito 2 (HU07: 5 SP → 9 h ≈ 1.8 h/SP; HU09: 2 SP → 4 h = 2 h/SP), fijando una velocidad promedio de **\~2 horas por Story Point**.

---

### Sesión de Planning Poker

**Participantes:** Cristóbal Aguilera, Matías Carrasco, Lucas Roilar, Matías Santibanez, Amaro Vergara\
**Modalidad:** Asíncrona vía chat del equipo, con votación simultánea y ronda de consenso\
**Fecha:** Hito 3 — 2026-1

---

#### HU08 — Visualización de Probabilidad de Aprobación

> _Como cliente, quiero conocer mi probabilidad de aprobación antes de enviar la solicitud formal, para tener una expectativa clara sobre el resultado del proceso._

**Estimación Hito 2:** 5 SP

**Ronda de votación:**

| Integrante | Voto Ronda 1 | Voto Ronda 2 |
|------------|--------------|--------------|
| Cristóbal Aguilera | 5 | 3 |
| Matías Carrasco | 3 | 3 |
| Lucas Roilar | 5 | 3 |
| Matías Santibanez | 3 | 3 |
| Amaro Vergara | 5 | 3 |

**Discusión ronda 1:** Los votos se dividieron entre 3 y 5. Quienes votaron 5 argumentaron que la lógica de clasificación de riesgo (Alta/Media/Baja) requiere integrar variables del flujo de simulación ya existente. Quienes votaron 3 señalaron que, tras implementar HU07 y HU09, los umbrales del 25% ya están definidos y la mayor parte de la lógica de riesgo está resuelta; HU08 es esencialmente una capa visual sobre cálculos ya hechos.

**Consenso:** Tras discusión, el equipo convergió en **3 SP**, reconociendo que la experiencia con HU10 mostró que las HUs de "visualización sobre lógica ya construida" tienden a sobreestimarse.

**Nueva estimación HU08: 3 SP**

---

#### HU11 — Validación de Integridad de Documentos

> _Como entidad financiera, quiero que el sistema verifique la autenticidad de los documentos adjuntados mediante QR o código de barras, para reducir el riesgo de fraude._

**Estimación Hito 2:** 8 SP

**Ronda de votación:**

| Integrante | Voto Ronda 1 | Voto Ronda 2 |
|------------|--------------|--------------|
| Cristóbal Aguilera | 8 | 8 |
| Matías Carrasco | 13 | 8 |
| Lucas Roilar | 8 | 8 |
| Matías Santibanez | 8 | 8 |
| Amaro Vergara | 13 | 8 |

**Discusión ronda 1:** La mayoría votó 8 SP, pero dos integrantes votaron 13 argumentando que la lectura de QR en PDFs depende de librerías externas con comportamiento incierto (algunos QRs de AFP y CMF no son estándares universales) y que el flujo de notificación al analista de riesgo añade complejidad de integración. El resto del equipo contrarrestó señalando que, habiendo implementado HU10 (extracción desde PDF), ya existe la base de manejo de documentos; la incertidumbre real es la lectura del QR, no la infraestructura completa.

**Consenso:** Se mantuvo en **8 SP**. La HU11 conserva su estimación original porque la incertidumbre técnica del escáner QR sobre PDFs de organismos externos (AFP, CMF) es genuina y no fue reducida por el trabajo del Hito 2.

**Nueva estimación HU11: 8 SP**

---

### Resumen comparativo de estimaciones

| HU | Descripción | Estimación Hito 2 | Nueva estimación (Hito 3) | Cambio | Justificación |
|----|-------------|-------------------|---------------------------|--------|---------------|
| HU08 | Visualización de Probabilidad de Aprobación | 5 SP | 3 SP | ↓ −2 SP | La lógica de riesgo (umbrales 25%) ya fue construida en HU07/HU09. HU08 es una capa visual sobre trabajo existente, similar al patrón sobreestimado de HU10. |
| HU11 | Validación de Integridad de Documentos | 8 SP | 8 SP | = Sin cambio | La incertidumbre técnica del escáner QR sobre PDFs de organismos externos (AFP, CMF) se mantiene intacta. La infraestructura de HU10 ayuda, pero no elimina el riesgo principal. |

---

### Análisis: ¿Cambió la escala o los valores?

**La escala no cambió** (Fibonacci 1-2-3-5-8-13 se mantiene). Lo que cambió fue la **calibración** de lo que cada valor significa para este equipo, gracias a la evidencia empírica del Hito 2:

1. **Aprendizaje de HU10:** Una HU estimada en 13 SP tomó solo 9 horas reales (\~4-5 SP equivalentes). Esto reveló que el equipo sobreestima HUs que involucran tecnología "nueva pero conocida" (PDFs, extracción de texto). La incertidumbre percibida fue mayor que la incertidumbre real.
2. **Impacto en HU08:** Con este aprendizaje, el equipo reconoció que HU08 fue estimada como "nueva" en el Hito 2, pero en el Hito 3 ya existe toda la lógica de riesgo implementada. Estimar 5 SP sería ignorar la experiencia acumulada; la re-estimación en 3 SP refleja que el trabajo real restante es principalmente de interfaz.
3. **Estabilidad de HU11:** La estimación de 8 SP no cambió porque la dependencia de servicios externos (QR de AFP/CMF sin estándar garantizado) constituye una incertidumbre genuina que el Hito 2 no redujo. Mantener 8 SP es honesto con el riesgo real.

**Conclusión:** El equipo usa la misma escala con mayor madurez en su aplicación. La experiencia del Hito 2 no cambió los números de la escala, pero sí redujo el sesgo de sobreestimación en HUs con componentes visuales o de integración sobre código propio ya existente.

---

### Registro de tiempo empleado en esta actividad

| Actividad | Tiempo estimado |
|-----------|-----------------|
| Revisión de HUs no implementadas y contexto del Hito 2 | 30 min |
| Sesión de Planning Poker (2 rondas, 2 HUs) | 45 min |
| Documentación de estimaciones y análisis | 80 min |
| **Total** | **\~2h 35min** |

