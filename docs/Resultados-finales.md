**Aspectos logrados:**

Como entrega final se logró implementar un prototipo funcional que abarca todas las historias de usuario, permitiendo al usuario ingresar con sus datos, simular un crédito, solicitar y pagar un crédito de forma totalmente digital logrando así los objetivos de digitalización y mejora de la experiencia del cliente.

**HU01a: Simular mi solicitud:**

Se implementó la simulación de crédito permitiendo ingresar monto y plazo, calcular intereses y validar limites(máximos permitidos de cuota mensual).

Se optimizó el tiempo de respuesta y se mostro el resultado inmediato al cliente.

**HU01b: Enviar mi solicitud:**

Se permitió confirmar la simulación y avanzar hacia la solicitud formal, enlazando con el flujo de contrato(vinculado a HU04).

**HU02: Validación de identidad:**

Se simuló la verificación de identidad del cliente con Clave Única y biométrica facial(captura de cámara). No se integraron servicios reales, pero el flujo funcional es representado correctamente.

**HU03:** **Pago de cuota en línea:**

Se implementó el flujo de autenticación del cliente y pago en línea, mostrando estados de cuenta y cuotas pendientes.

**HU04:** **Firma digital de documentos:**

Se diseñó la interfaz de confirmación de contrato y firma electrónica simulada. No se integra el servicio real eCert pero se representa la formalización del crédito y el registro de la firma.

**HU05: Evaluación automática de riesgo crediticio:**

El sistema integra la lógica para procesar automáticamente la evaluación del solicitante(aunque simulada). Incluye criterios de admisibilidad y decisión.

**HU06: Historial de solicitudes:**

Se puede acceder a la información de solicitudes previas y sus estados. Solo es accesible si se ha realizado al menos 1 solicitud.

**Matriz de trazabilidad:**

| Funcionalidad | HU01a | HU01b | HU02 | HU03 | HU04 | HU05 | HU06 |
|---------------|:-----:|:-----:|:----:|:----:|:----:|:----:|------|
| Autenticación y validación de identidad |  |  | X |  |  |  |  |
| Simulación de crédito | X |  |  |  |  |  |  |
| Envió y registro de solicitud de crédito |  | X |  |  |  |  | X |
| Confirmación de crédito y firma |  |  |  |  | X | X |  |
| Pago de Cuota |  |  |  | X |  |  |  |
| Ver solicitudes de Crédito |  |  |  |  |  |  | X |

**¿Cumplimos los objetivos? ¿Fue exitoso el proyecto?**

Sí. Como equipo consideramos que el proyecto fue exitoso porque cumplimos casi todos los objetivos definidos al inicio:

1\. Mejora de la experiencia del cliente — Cumplido

Digitalizamos completamente los flujos de simulación, solicitud y pago (HU1–HU3), eliminando trámites presenciales y reduciendo fricción.\
El proceso es guiado, rápido y autoatendido.

2\. Optimización de tiempos y eficiencia — Cumplido

El prototipo automatiza validaciones clave (admisibilidad, scoring, identidad) y elimina pasos manuales, logrando un proceso mucho más ágil que el tradicional.

3\. Digitalización completa del proceso — Cumplido

Aunque no se integraron servicios externos reales, todo el flujo fue **modelado y simulado end-to-end**:\
simulación → validación → evaluación → contrato → pago.\
Esto representa fielmente cómo operaría el sistema final.

4\. Recuperación de mercado — Parcialmente cumplido

Este objetivo no puede medirse sin usuarios reales ni despliegue en producción, pero el prototipo habilita funcionalidades que sí podrían impactarlo.

Puntos clave del éxito

* Digitalización y automatización de los pasos críticos del crédito.
* Historias de Usuario claras y trazables a las funcionalidades.
* Simplificación extrema del flujo del cliente.
* Simulación coherente de servicios externos (DICOM, biometría, pagos, firma).
* Ciclo de trabajo iterativo con mejoras por feedback.

El proyecto fue exitoso porque cumple su propósito central:\
demostrar un proceso de crédito 100% digital, eficiente y autoatendido, mejorando la experiencia del cliente y optimizando los tiempos.

Lo único pendiente es validarlo con usuarios reales para evaluar impacto en mercado y KPIs, pero a nivel funcional y técnico, el prototipo cumple plenamente los objetivos del curso.