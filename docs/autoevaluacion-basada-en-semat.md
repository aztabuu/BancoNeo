<table>
<tr>
<th>Alpha (SEMAT)</th>
<th>Estado actual estimado</th>
<th>Justificación breve</th>
</tr>
<tr>
<td>Opportunity</td>
<td>

Solución necesitada

(2/6)
</td>
<td>

El problema objetivo está identificado (flujo de créditos, pagos e historial) y existe una solución funcional implementada en microservicios (`PBM/readme.md`, `PBM/FRONTEND/public/index.html`). Sin embargo, no se tienen todavía criterios de éxito claros.
</td>
</tr>
<tr>
<td>Stakeholders</td>
<td>

Reconocidos

(1/6)
</td>
<td>Existen actores claros (cliente bancario) y casos de uso visibles en UI, pero no se observa gestión formal y trazable de feedback de stakeholders, ni tampoco una forma de trabajo establecida y aceptada por el stackeholder.</td>
</tr>
<tr>
<td>Requirements</td>
<td>

Concebidos

(1/6)
</td>
<td>

Hay funcionalidades implementadas y evidenciables, aunque sin trazabilidad formal HU-\>test y con brechas (p. ej. plazos limitados) (`preguntas_de_negocio.txt`, `PBM/FRONTEND/public/index.html`). Aún no hay criterios claros que nos permitan determinar si el proyecto es exitoso o no.
</td>
</tr>
<tr>
<td>Software System</td>
<td>(0/6)</td>
<td>

El sistema corre con Docker Compose, separa dominios por microservicio y expone flujos end-to-end (`PBM/docker-compose-full.yml`, `PBM/FRONTEND/public/app.js`). Sin embargo, aún no hemos analizado qué podría fallar técnicamente.
</td>
</tr>
<tr>
<td>Work</td>
<td>

Iniciado

(1/6)
</td>
<td>Hay evidencia de trabajo técnico acumulado, pero no se observa backlog operativo actualizado dentro del repo para planificar iteraciones de IS. Además, tampoco hay estimaciones acerca de cuánto tiempo tomará hacer cada tarea.</td>
</tr>
<tr>
<td>Team</td>
<td>(0/5)</td>
<td>

El equipo está definido en `README.md` y existe un producto funcional del semestre previo; falta explicitar acuerdos de trabajo para este semestre.
</td>
</tr>
<tr>
<td>Way of Working</td>
<td>

Principios Establecidos

(1/6)
</td>
<td>Se usa Git + Docker + Node/Express, pero faltan prácticas de calidad más maduras (testing automatizado, DoD formal, criterios de aceptación trazables).</td>
</tr>
</table>

---

## Identificación de Alphas Críticos

| Alpha | ¿Por qué es importante? | Acciones para avanzar al siguiente estado |
|-------|-------------------------|-------------------------------------------|
| **Requirements** | Define el alcance del desafío entregado por el cliente y evita desviaciones técnicas. | Realizar una reunión de validación para asegurar que los requisitos son coherentes (sin contradicciones). |
| **Software System** | Es el núcleo técnico del proyecto (Node.js/Docker) y lo que finalmente será evaluado. | Ejecutar pruebas de integración iniciales para demostrar que los microservicios se comunican correctamente y que el sistema puede ser instalado/desplegado de forma consistente en diferentes entornos. |
| **Way of Working** | Fundamental para coordinar las entregas y evitar conflictos de código en GitLab. | Formalizar la selección de herramientas (GitLab/Docker) y definir las prácticas no negociables (como estándares de código) para cerrar las brechas de capacidad del equipo. |

