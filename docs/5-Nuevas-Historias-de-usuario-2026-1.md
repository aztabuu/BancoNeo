---
title: 5 nuevas historias de usuario
---
## **HU07 - Sugerencia Proactiva de Préstamo**

**Como** cliente del banco, **quiero** ingresar mis datos financieros básicos (ingreso mensual, antigüedad laboral y deuda total actual) para que el sistema me sugiera automáticamente el monto, plazo y cuota óptimos de préstamo, **para** recibir una oferta personalizada que se ajuste a mi realidad financiera sin riesgo de sobreendeudamiento.

Criterio 1: **Dado** que el cliente ha ingresado ingreso mensual, antigüedad laboral y deuda total válidos, **cuando** el sistema procese la información, **entonces** debe mostrar visualmente una "Oferta Sugerida" con el monto recomendado, el plazo ideal y la cuota mensual calculada, garantizando que dicha cuota no supere el 25% del ingreso declarado.

Criterio 2: **Dado** que el cliente omite algún dato requerido o sus deudas actuales ya consumen el 25% o más de sus ingresos, **cuando** el sistema intente calcular la sugerencia, **entonces** debe deshabilitar el botón de cálculo y mostrar una alerta indicando el motivo específico: campo vacío o límite de endeudamiento ya alcanzado.

**Objetivos y Valor:** Apunta directamente al objetivo del cliente de obtener financiamiento seguro. Su valor es altísimo, ya que previene el sobreendeudamiento al sugerir proactivamente opciones reales basadas en su capacidad de pago (límite del 25%).

**Actores:** El actor "Cliente del banco" es totalmente consistente con el perfil de usuario solicitante ya documentado en el sistema.

**Testeable y Desacoplada:** Es testeable matemáticamente verificando que la cuota sugerida no supere el 25% del ingreso. Es débilmente acoplada porque funciona como un módulo de cálculo inicial que solo requiere pocas variables de entrada, sin depender de que exista una solicitud formal creada.

HU07 vinculada a post-it: P-18 "Sugerencia de monto y plazo óptimo", P-30 "Vista de sugerencia de préstamo"

## **HU08 - Visualización de Probabilidad de Aprobación**

**Como** cliente, **quiero** conocer mi probabilidad de aprobación antes de enviar la solicitud formal, **para** tener una expectativa clara sobre el resultado del proceso y no perder tiempo en solicitudes inviables.

Criterio 1: **Dado** que el cliente ha ingresado sus datos financieros y configurado una simulación de crédito, **cuando** el sistema finalice las validaciones preliminares de riesgo, **entonces** debe mostrar en pantalla un indicador visual de probabilidad de aprobación clasificado como "Alta", "Media" o "Baja", con su respectivo color identificador.

Criterio 2: **Dado** que la probabilidad calculada es clasificada como "Baja", **cuando** el usuario visualice el resultado, **entonces** el sistema debe mostrar un mensaje advirtiendo que enviar la solicitud formal tiene altas chances de rechazo y sugerir ajustar el monto o plazo simulado antes de continuar.

**Objetivos y Valor:** Cumple el objetivo de reducir la incertidumbre del usuario. Su valor es evidente: le ahorra tiempo al cliente gestionando sus expectativas de éxito antes de que invierta esfuerzo en un proceso largo.

**Actores:** El actor "Cliente" se mantiene fiel a lo documentado para los flujos de simulación.

**Testeable y Desacoplada:** Es testeable comprobando en la interfaz si se renderizan los colores e indicadores según los umbrales de riesgo. Está débilmente acoplada porque es una capa visual e informativa que no interfiere ni bloquea la lógica de evaluación crediticia posterior.

HU08 esta vinculada a post-it: P-20 "solicitud de credito", P-25 "Simulacion de credito", P-48 "Calculo probabilidad de aprobacion"

## **HU09 - Precalificación Express**

**Como** cliente, **quiero** que el sistema me indique de forma inmediata si no califico para ningún préstamo antes de completar todo el proceso de solicitud, **para** no perder tiempo ingresando documentos y datos en una solicitud que será rechazada.

Criterio 1: **Dado** que el cliente ingresa sus datos básicos (ingreso y deuda actual) y su nivel de endeudamiento ya supera el 25% de sus ingresos, **cuando** el sistema evalúe la carga financiera, **entonces** debe mostrar de inmediato un mensaje indicando que no califica para un préstamo y detener el flujo sin solicitar más información.

Criterio 2: **Dado** que el cliente sí califica según sus datos básicos, **cuando** el sistema complete la precalificación exitosamente, **entonces** debe habilitarle el acceso al flujo completo de simulación y solicitud, mostrando un mensaje de confirmación de elegibilidad.

**Objetivos y Valor:** El objetivo es la eficiencia del proceso. Aporta valor inmediato al evitar que clientes que matemáticamente no califican pierdan tiempo subiendo documentos y llenando formularios

**Actores:** El actor "Cliente" corresponde al usuario en la etapa más temprana del embudo de conversión documentado.

**Testeable y Desacoplada:** Es fácil de testear inyectando un perfil con más de un 25% de deuda y verificando el bloqueo del flujo. Su acoplamiento es muy débil, ya que actúa como una "puerta" o filtro inicial independiente del origen del crédito.

HU09 esta vinculada a post-it: P-15 "Calculo de tasa de interes", P-22 "Cuota mensual",

## **HU10 - Extracción Automática de Datos desde Documentos**

**Como** solicitante, **quiero** subir mis documentos en formato PDF (liquidación de sueldo, certificado AFP, informe CMF/DICOM, carnet de identidad) **para** que el sistema capture la información automáticamente, para evitar tener que digitar datos manualmente y reducir errores de ingreso.

Criterio 1: **Dado** que el cliente se encuentra en el paso de adjuntar documentos y sube su liquidación de sueldo en PDF, **cuando** el sistema procese el archivo, **entonces** debe extraer automáticamente los campos clave (nombre del empleador, RUT y sueldo líquido) y pre-rellenar los campos correspondientes del formulario.

Criterio 2: **Dado** que el cliente sube un archivo irreconocible, ilegible o en un formato no soportado, **cuando** el sistema intente ejecutar la extracción y esta falle, **entonces** debe notificar al usuario con un mensaje de error claro y permitirle reintentar la subida del documento.

**Objetivos y Valor:** El objetivo es mejorar la usabilidad (UX) del formulario. Su valor radica en la mitigación del error humano por digitación manual y en acelerar drásticamente el proceso de solicitud para el usuario.

**Actores:** El "Solicitante" (Cliente) es el actor esperado para la carga de respaldos financieros, según la arquitectura documentada.

**Testeable y Desacoplada:** Es testeable subiendo un PDF válido y comprobando el autocompletado en los campos del frontend (RUT, sueldo). Es débilmente acoplada porque su fallo no rompe el sistema completo; si el documento es ilegible, simplemente solicita al usuario que intente de nuevo o permite la entrada manual como respaldo.

HU10 vinculada a post-it: P-45 "Subida documento PDF" y P-46 "Escano Documento PDF"

## **HU11 - Validación de Integridad de Documentos**

**Como** entidad financiera, **quiero** que el sistema verifique la autenticidad de los documentos adjuntados mediante la lectura de códigos QR o códigos de barra incorporados, **para** reducir el riesgo de fraude por documentos adulterados o falsificados.

Criterio 1: **Dado** que un cliente adjunta un documento PDF que contiene un código QR oficial (ej. certificado AFP o liquidación de sueldo), **cuando** el sistema finalice la subida, **entonces** debe escanear el QR e intentar validar los datos emitidos, marcando el documento con el estado "Verificado" si la validación es exitosa.

Criterio 2: **Dado** que el sistema no puede validar el código de verificación de un documento (código ausente, ilegible o datos inconsistentes), **cuando** ejecute la rutina de validación, **entonces** debe marcar el documento como "No verificado" y notificar al analista de riesgo para revisión manual, sin bloquear el avance del cliente en el flujo.

**Objetivos y Valor:** Apunta al objetivo de seguridad del negocio. Entrega un valor crítico a la entidad financiera al mitigar activamente el riesgo de fraude operativo mediante la alteración de PDFs.

**Actores:** El actor principal es la "Entidad financiera" (o el Sistema de forma automatizada), alineado con los roles administrativos y junto a la entidad de "Sistemas verificadores emisores".

**Testeable y Desacoplada:** Es testeable inyectando un documento con un QR alterado y verificando que el estado cambie a "No verificado". Su acoplamiento es débil por diseño: si la validación falla o es inconclusa, no bloquea al cliente en el frontend, sino que permite reintentar.

HU11 vinculada a post-it: P-47 "Validación integridad Documento PDF"

## Estimaciones

Utilizando la escala de story points de 1 a 13 basada en la secuencia de Fibonacci (1, 2, 3, 5, 8, 13) como se hace en la industria, en términos de complejidad, tamaño, nivel de incertidumbre y riesgos asociados obtuvimos los siguientes resultados:

1. HU07 (5)
2. HU09 (2)
3. HU08 (5)
4. HU11 (8)
5. HU10 (13)

Consideramos que la HU07 debe ser la máxima prioridad ya que tiene un alto valor, es el gancho principal para el cliente ofrecerle un préstamo viable y seguro matemáticamente que se ajuste a su realidad financiera y lo pueda pagar, además que deja la regla base del límite del endeudamiento del 25% para las demás historias de usuario como la HU09, a diferencia de la HU10 y la HU11 que leen PDFs y escanean QRs la sugerencia del préstamo depende de matemáticas simples y nada externo. En resumen, es la que presenta baja incertidumbre con un alto valor.

El trabajo realizado en la historia de usuario HU07 se encuentra en su [Issue](https://gitlab.com/lucas.roilar.work/grupo12-2026-2/-/work_items/8) en los comentarios.

Como segundo desarrollo de HU, escogimos HU10 Extracción automática de datos desde documentos, ya que es lo segundo mas atractivo de cara a un cliente y es uno de los puntos que mas hizo énfasis el cliente en su presentación. El trabajo realizado se encuentra en su Issue en los comentarios.