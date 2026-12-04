---
title: Actualización artefactos del proyecto(Diagrama de contexto y actores)
---
## Diagrama de contexto

Diagrama de contexto de Análisis y diseño de software **2025-2:**

![Captura de pantalla 2025-09-24 173522.png](uploads/faa644f6d34e5f681dfbf79e1dc79df8/Captura_de_pantalla_2025-09-24_173522.png){width="900" height="439"}

Diagrama de contexto actualizado de ingeniería de software **2026-1:**

**![image.png](uploads/1d68dadebed09284d429b330b31f595b/image.png){width="900" height="388"}**

#### **Cambios realizados:**

1. **Inclusión del "Servicio de extracción de datos(OCR/IA)"**

   **_Cambio_**: Se añade una nueva entidad "Servicio de extracción de datos(OCR/IA) junto a sus acciones

   **_Justificación_**: Este cambio es debido al nuevo requisito del cliente, en el que se solicita que el sistema pueda procesar PDFs (liquidaciones, certificados) y capture datos clave automáticamente, eliminando la digitación manual.
2. **Inclusión de "Sistemas verificadores emisores(Previred, afp, etc.)"**

   **_Cambio_**: Se añade una nueva entidad "Sistemas verificadores emisores(Previred, afp, etc.)" junto a sus acciones

   **_Justificación_**: Derivado del requisito solicitado por cliente de "Validación de Integridad de documentos". Para que el sistema pueda marcar un documento como "Verificado" legalmente, necesita contrastar los códigos QR, de barras o algún indicativo de verificación con la fuente emisora(AFP, Registro civil, etc.), mitigando el riesgo de fraude por documentos adulterados.
3. **Adición de acciones entre Cliente y Sistema institución financiero**

   **_Cambio_**: Se añaden "Sube documento PDF" y "Recibe sugerencias y probabilidades"

   **_Justificación_**: En los nuevos requisitos del cliente, se solicita que el cliente sea capaz de subir documentos PDF. Además de que con los datos entregados por el cliente, el sistema debe de entregarle sugerencias con un monto, plazo y cuotas optimos; junto con una probabilidad de aprobación.

## Actores relevantes

Se añadieron 2 nuevos actores:

* Sistemas verificadores emisores(previred, afp, etc): Confirman la validez de los documentos subidos.
* Servicio de extracción de datos(OCR/IA): Extraen la información escaneando archivos pdf.

  Ambos son fundamentales para cumplir con los nuevos requisitos entregados por el cliente

Actualizaciones sobre el modelo de dominio se encuentran en su propia pagina