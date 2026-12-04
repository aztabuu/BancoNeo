## Proceso Digital de Solicitud y Validación

Este apartado describe el flujo operativo que seguirá el cliente dentro de la plataforma, integrando las nuevas capacidades de análisis financiero proactivo y procesamiento automatizado de documentos.

### 1. Simulación y Precalificación

El proceso comienza cuando el cliente accede al módulo de préstamos. En lugar de un formulario extenso, el sistema solicita solo **5 datos financieros básicos** **\[HU07\]**.

* **Filtro de Carga Financiera:** El sistema calcula inmediatamente el nivel de endeudamiento. Si las deudas actuales ya consumen el **25%** o más de sus ingresos, el sistema aplica la **Precalificación Express \[HU09\]**, notificando al usuario que no es apto para un nuevo crédito en este momento, protegiéndolo del sobreendeudamiento.

### 2. Recomendación Proactiva y Análisis de Probabilidad

Si el cliente califica, el sistema genera una **Sugerencia Proactiva \[HU07\]**, proponiendo un monto, plazo y cuota que se ajusten a su capacidad real de pago.

* **Gestión de Expectativas:** Junto a la oferta, se despliega un indicador visual de **Probabilidad de Aprobación** (Alta, Media o Baja) **\[HU08\]**. Esto permite al cliente saber qué tan viable es su solicitud antes de comprometerse con el envío de documentación física o digital.

### 3. Carga y Extracción Automática de Documentos

Una vez que el cliente acepta la simulación, procede a la etapa de respaldo. El usuario sube sus documentos (Liquidación de sueldo, certificado AFP, etc.) en formato PDF.

* **Automatización (OCR):** El sistema ejecuta la **Extracción Automática de Datos \[HU10\]**, "leyendo" el archivo para identificar campos clave como el RUT del empleador y el sueldo líquido. Esta información se utiliza para pre-llenar los formularios finales, eliminando la carga de digitación manual y reduciendo errores humanos.

### 4. Validación de Integridad y Cierre de Solicitud

Para garantizar la seguridad de la operación, el sistema realiza una **Validación de Integridad \[HU11\]** mediante la lectura de códigos QR o barras incorporados en los documentos oficiales.

* **Resultado del Proceso:** Si la información extraída coincide con la validación del código oficial, el documento se marca como **"Verificado"**. Si existen inconsistencias, el sistema alerta al analista de riesgo para una revisión manual, permitiendo que el cliente continúe el flujo pero bajo observación de seguridad.