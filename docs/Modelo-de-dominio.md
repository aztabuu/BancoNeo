# Modelo de dominio 2025-2

El modelo de dominio representa los principales actores y reglas involucrados en el flujo digital de un préstamo de consumo en la institución financiera.

Este modelo busca reflejar de manera abstracta el flujo descrito en la entrevista: desde la campaña publicitaria, solicitud, evaluación, desembolso y posterior cobranza, siempre con foco en la digitalización, rapidez y eficiencia del proceso.

Además, vimos conveniente agregar los atributos a las entidades y darles una relación con las reglas descritas en la reunión.

![image.png](uploads/3ee3332c5b28febf46e711f36679c25e/image.png){width="422" height="600"}

## Modelo de Dominio 2026-1

![image.png](uploads/47d6b5e7e39e12517abae1015470efd9/image.png){width=424 height=600}

## Justificación de Cambios: Modelo de Dominio (Hito2)

### 1) Actualización de la entidad "Simulación"

* **Atributos de Entrada (HU07):** Se agregaron `ingresoMensual`, `antiguedadLaboral` y `deudaTotalActual`, críticos para capturar los datos del usuario al momento de hacer la simulación, permitiendo el cálculo del préstamo recomendado.
* **Atributos de Salida (HU08 y HU09):** Se agregó también los atributos `probabilidadAprobacion` `cuotaSugerida`, lo que permite al sistema entregar feedback inmediato sobre la viabilidad del crédito y asegurar que la carga financiera no supere el 25% de los ingresos, evitando el sobreendeudamiento.

### 2) Creación de la entidad "Documento_Digital"

Esta entidad centraliza la gestión de archivos PDF y la automatización de datos, requerida por los nuevos desafíos técnicos:

* **Persistencia y Trazabilidad (HU10):** Los atributos `tipo` y `urlArchivoPDF` permiten clasificar el documento (ej. liquidación, certificado AFP) y localizar el archivo físico para su procesamiento.
* **Automatización de Datos:** El atributo `datosExtraidos` (formato JSON) almacena la información recuperada mediante OCR, eliminando la necesidad de ingreso manual por parte del usuario.
* **Validación de Integridad (HU11):** El atributo `estado` permite registrar el resultado de la verificación de códigos QR o metadatos, diferenciando documentos veraces de aquellos que requieren revisión manual.

### 3) Implementación de Tipos de Datos \<\<enumeration\>\> 

Para que la lógica de la HU08 y HU11 funcione adecuadamente, se crearon los siguientes tipos de dato de enumeración: 

* **Probabilidad (ALTA, MEDIA, BAJA):** Permite almacenar la probabilidad de que un préstamo sea aprobado, permitiendo una respuesta clara al cliente sobre sus expectativas de aprobación del crédito.
* **EstadoVerificacion (VERIFICADO, NO_VERIFICADO):** Permite almacenar el estado de un documento en relación a su veracidad.

### 4) Nuevas relaciones

Para soportar el nuevo flujo de evaluación de préstamos y digitalización, se han definido las siguientes asociaciones entre entidades:

#### 4.1.- Relación `Cliente` (1) --- (1..\*) `Documento_Digital`

* **Justificación:** Un cliente debe ser capaz de adjuntar diversos tipos de archivos (Liquidaciones de sueldo, Certificados AFP, CMF) para respaldar su capacidad de pago.
* **Vínculo con HUs:** Soporta la `HU10`, centralizando todos los documentos cargados por el usuario para que el motor de extracción pueda procesarlos de forma individual pero vinculados a un único perfil de cliente.

#### 4.2.- Relación `Solicitud` (1) --- (1, \*) `Documento_Digital`

* **Justificación:** Se establece una relación de **composición o agregación** donde una solicitud de crédito formal debe contener todo el set de respaldos digitales requeridos (Liquidaciones, AFP, CMF) para ser procesada por el área de riesgo.
* **Vínculo con HUs:** Es crítica para la `HU11`. Al estar los documentos ligados a la `Solicitud`, el sistema puede ejecutar la rutina de validación de integridad sobre el "expediente digital" completo. Si un documento crítico (como la liquidación de sueldo) queda con el estado `NO_VERIFICADO`, la `Solicitud` puede ser derivada automáticamente a una "Revisión Manual" por el analista asignado, tal como indica el modelo original.