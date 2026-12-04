## 4. Índice de Documentación (Orden Cronológico)

La documentación de ingeniería está organizada siguiendo la progresión del ciclo de vida del proyecto:

### Fase I: Fundamentos, Modelado y Prototipo Base
1. [Objetivos y Criterios de Éxito (KPIs y SLAs)](./Objetivos-y-criterios-de-éxito.md) — Contexto de negocio, visión objetivo y métricas operacionales.
2. [Actores Relevantes y Diagrama de Contexto](./Actores-relevantes-y-Diagrama-de-contexto.md) — Entidades externas (ClaveÚnica, Biometrika, DICOM, eCert, Core) e interacciones.
3. [Modelo de Dominio](./Modelo-de-dominio.md) — Entidades centrales, enumeraciones y reglas del negocio crediticio.
4. [Evidencia del Proyecto Base](./Evidencia-proyecto-base.md) — Antecedentes de entrevistas con el cliente y levantamiento inicial[cite: 31].
5. [Diagramas de Secuencia](./Diagramas-de-secuencia.md) — Flujos detallados de interacción (`HU01a` a `HU06`).
6. [Relación Prototipo — Historias de Usuario](./Relación-Prototipo---Historias-de-Usuario-(fotos).md) — Trazabilidad visual entre interfaces y requisitos.
7. [Servicios del Sistema Bancario](./Servicios.md) — Especificación técnica de endpoints REST, payloads y reglas de negocio.
8. [Resultados Finales (Fase Base)](./Resultados-finales.md) — Matriz de trazabilidad y balance de cumplimiento.

### Fase II: Evaluación SEMAT, Nuevos Requisitos y Evolución Ágil
9. [Autoevaluación Basada en SEMAT](./autoevaluacion-basada-en-semat.md) — Diagnóstico de madurez por Alphas e identificación de brechas técnicas.
10. [Revisión de Requisitos](./Revision-de-requisitos.md) — Auditoría funcional de las historias base.
11. [Análisis de Cumplimiento y Nuevos Objetivos](./Analisis-cumplimiento-de-objetivos-y-nuevos-objetivos-2026-1.md) — Brechas detectadas y objetivos de automatización.
12. [Actualización de Artefactos de Arquitectura](./Actualización-artefactos-del-proyecto(Diagrama-de-contexto-y-actores).md) — Incorporación de servicios OCR/IA y entidades verificadoras.
13. [5 Nuevas Historias de Usuario (`HU07`–`HU11`)](./5-Nuevas-Historias-de-usuario-2026-1.md) — Criterios de aceptación (Gherkin), desacoplamiento y estimación inicial.
14. [Proceso Digital Descrito por el Cliente](./Proceso-descrito-por-el-cliente.md) — Flujo operativo end-to-end actualizado.

### Fase III: Arquitectura, Calidad de Software y Verificación
15. [Concerns Arquitectónicos y Trade-offs](./Concerns.md) — Análisis de Seguridad (JWT), Disponibilidad/Idempotencia y Modificabilidad.
16. [Pruebas de Carga con Apache JMeter](./Pruebas-de-Carga-Apache-JMeter.md) — Diseño de suite de estrés y análisis de cuellos de botella en MySQL/Node.js.
17. [Inspección y Re-inspección de Código con SonarQube](./Inspección-de-código-con-Sonarqube.md) — Detección y remediación de vulnerabilidades de seguridad (`Quality Gate: Passed`).
18. [Análisis de Precisión de Estimación e Integración Final](./Análisis-de-precisión-de-estimación-e-integración-final.md) — Calibración de velocidad real (~2 h/SP) y sesión de Planning Poker.
