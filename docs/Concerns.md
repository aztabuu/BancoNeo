---
title: Concerns
---
# Concern 1: Seguridad en la Validación de Identidad

## 1. Identificación y explicación del concern.

El cliente requiere que solo usuarios legítimos puedan solicitar créditos en el sistema. Esto implica autenticación robusta mediante RUT, Clave Única y verificación biométrica (foto). Dado que la plataforma maneja operaciones financieras con consecuencias legales y económicas reales, una identidad mal validada puede resultar en fraude crediticio.

### ¿Por qué le importa al banco?

1. **Prevención de Fraude Financiero**: Evita pérdidas debido al otorgamiento de créditos aprobados a suplantadores que retiran los fondos y nunca los devuelven.
2. **Cumplimiento Regulatorio estricto**: En Chile, la Comisión para el Mercado Financiero (CMF) (Ley General de Bancos y circulares de seguridad de la información) exigen la verificación de la identidad antes de cualquier operación de crédito.
3. **Reputación y Confianza**: La ocurrencia de casos de suplantación destruye la confianza pública en la institución financiera, provocando pérdida de clientes.

## 2. Impacto en las Decisiones de Arquitectura

El Concern 1 repercute de manera directa en el diseño del sistema mediante lo siguiente:

\-Aislamiento en Microservicios: Mantener el microservicio `API_IDENTITY` desacoplado del flujo de negocio de préstamos (`API_CREDIT`) y pagos (`API_PAYMENT`). Esto reduce el área posible de ataque del sistema.

\-Uso de tácticas de seguridad de Autenticar cliente: Validación multifactor, clave única y biometría.

\-El uso de JWT y authMiddleware también son decisiones de arquitectura que afectan fuertemente la seguridad. Estas fueron decisiones tomadas tras el análisis del punto 3.

## **3. Análisis del Diseño Actual del Sistema**

* **Almacenamiento de Credenciales**: Cuenta con base de datos que permite registro e ingreso para la persistencia de las credenciales del usuario.
* **API_IDENTYTY**: El microservicio dedicado `API_IDENTITY` esta separado de la lógica del negocio, lo que es arquitectónicamente correcto.
* **Login hasheado**: Existe una tabla login con passwords hasheadas en `SHA-256` en el frontend.
* **Validación Biométrica**: Implementada en `validateFoto()` de `User.js`. retorna valid:true para cualquier imagen dada sin aplicar análisis real sobre la imagen. Su debilidad, no hay una validación biométrica real, dado que es una simulación, por ende no esta conectada a ningún servicio real.
* **Control de Acceso y Sesión**: El controlador `identityController.js` retorna un JSON plano indicando el estado de la validación. No se emite ningún token criptográfico de sesión firmado. Esto es una debilidad en la seguridad tomando en cuenta que Los endpoints del backend de créditos confían ciegamente en el userId dado en el cuerpo del request HTTP.

## 4. Propuesta de Cambios

* Utilizar jsonwebtoken en `API_IDENTITY `para generar un token firmado tras superar la autenticación y la biometría simulada.
* Implementar un middleware de intercepcion de ruta (authMiddleware.js) en `API_CREDIT `y `API_PAYMENT `que extraiga y verifique el token provisto. Esto asegura que los microservicios transaccionales no expongan sus recursos a peticiones no autenticadas.

## 5. Trade-offs

**Seguridad vs Experiencia del usuario**

* **Impacto:** El incremento de barreras defensivas en la validación de identidad disminuye la fluidez de la experiencia del usuario final.
* **Riesgo asociado:** El usuario por ver tantos obstáculos en el proceso de validación decide abandonar el sitio y no continuar.

**Seguridad vs Rendimiento Computacional**

* **Impacto:** Mecanismos de cifrado y autenticación robusta incrementa el consumo de recursos de procesamiento del servidor local donde se ejecutan los contenedores de desarrollo.
* **Riesgo asociado:** Las operaciones de cifrado/descifrado añaden sobrecarga al servidor y aumentan la latencia de las peticiones. La gestión segura de las claves criptográficas añade complejidad a la arquitectura.

## Concern 2: Disponibilidad y Consistencia del Proceso Crediticio

### 1. Identificación y explicación del concern.

El banco necesita que el proceso de solicitud crediticia (identidad → documentos → simulación → contrato → confirmación) se complete de forma consistente incluso ante fallos parciales del sistema. Una transacción interrumpida a mitad del flujo puede dejar al usuario sin crédito ni respuesta, generando pérdida de confianza y posibles reclamaciones legales si el contrato ya fue aceptado.

**¿Por qué le importa al banco?**

**Riesgo legal:** Si el usuario firmó el contrato (HU04) pero la confirmación en backend falló, existe ambigüedad jurídica sobre si el crédito fue o no otorgado.

**Pérdida de confianza operacional:** Un usuario que pierde su progreso en el paso 4 de 4 difícilmente reintenta el proceso.

**Cumplimiento regulatorio:** La CMF exige trazabilidad y registro auditado de cada operación crediticia. Una transacción interrumpida sin log lo viola directamente.

### 2. Impacto en las Decisiones de Arquitectura

El Concern 2 repercute de manera directa en el diseño del sistema mediante lo siguiente:

**Gestión de estado distribuido:** El flujo atraviesa `API_IDENTITY → API_CREDIT → API_PAYMENT` sin mecanismo de compensación entre servicios. Esto exige una decisión arquitectónica explícita: un identificador único de solicitud (`creditRequestId`) que permita detectar y recuperar estados inconsistentes entre microservicios.

**Persistencia de sesión entre pasos:** El estado del formulario vive en variables JavaScript en memoria del browser (`userData`, `creditData`). Un cierre de pestaña o recarga reinicia el flujo completo, lo que exige persistencia mínima en `sessionStorage`.

**Idempotencia de endpoints:** Sin identificador único de solicitud, reintentar una petición fallida puede crear créditos duplicados en `API_CREDIT`. Los endpoints transaccionales deben soportar el mismo request múltiples veces sin efectos adicionales.

### 3. Análisis del Diseño Actual del Sistema

**Estado del flujo en memoria volátil:** Las variables `userData` y `creditData` en `app.js` almacenan el progreso exclusivamente en memoria del browser. No hay persistencia. Un F5 en el paso de contrato reinicia el flujo desde cero.

**Ausencia de identificador de transacción:** Ninguna solicitud de crédito lleva un `requestId` único generado al inicio del flujo. Esto impide detectar duplicados si el usuario reintenta tras un fallo de red.

**Healthchecks insuficientes:** El `docker-compose-full.yml` solo define healthcheck para `mysql_banking_system`. Si `API_CREDIT` o `API_PAYMENT` caen, el frontend no lo detecta proactivamente — el error llega al usuario como fallo en tiempo de ejecución sin mensaje contextualizado ni acción concreta.

**Manejo de errores genérico:** Los bloques `catch` en `handleCreditConfirmation()` muestran `"Error de conexión: ${error.message}"` sin indicar si la solicitud fue procesada parcialmente ni si puede reintentarse de forma segura.

### 4. Propuesta de Cambios

Generar un `creditRequestId` al iniciar el flujo crediticio en `handleIdentityVerification()` y propagarlo en cada llamada a `API_CREDIT` y `API_PAYMENT`. Las APIs lo usan para detectar duplicados y retornar el estado de una solicitud previa en lugar de crear un registro nuevo.

Persistir el estado del flujo en `sessionStorage` al completar cada paso. Al recargar el formulario, verificar si existe un estado guardado y ofrecer al usuario continuar desde donde quedó, sin reingresar sus datos.

### 5. Trade-offs

**Disponibilidad vs. Consistencia de datos**

* **Impacto:** Permitir que el flujo continúe aunque un microservicio no confirme su operación mejora la experiencia del usuario, pero introduce riesgo de estados inconsistentes entre `API_CREDIT` y `API_PAYMENT`. Bellomo et al. (Table 2, rank 9: "Fault recovery") respalda la continuidad con registro para reconciliación posterior por sobre el bloqueo total del flujo.
* **Riesgo asociado:** Generación de transacciones huérfanas o anomalías financieras (ej. un cobro exitoso sin el registro correspondiente del pago). Existe el peligro de que los procesos asíncronos de reconciliación posterior fallen o contengan errores, requiriendo intervención operativa manual.

**Complejidad vs. Robustez**

* **Impacto:** Implementar `creditRequestId` e idempotencia en las APIs agrega complejidad al sistema. Para el prototipo actual, este mecanismo representa deuda técnica documentada que no se implementa en su totalidad, pero cuya ausencia es un riesgo conocido y aceptado.
* **Riesgo asociado:** Es posible que se procesen transacciones duplicadas (como cobros o asignaciones de crédito dobles) si ocurren fallos de red que provoquen reintentos por parte del cliente.

# Concern 3: Modificabilidad de las Reglas de Negocio Crediticio

## 1. Identificación y Explicación del Concern

Las condiciones del crédito (como las tasas de interés, los plazos disponibles y el ratio de admisibilidad) son parámetros dinámicos que el cliente necesita ajustar frecuentemente debido a cambios regulatorios, de mercado o de política interna del banco.

Este concern afecta directamente el atributo de calidad de **Modificabilidad**, el cual es la preocupación dominante en la arquitectura ágil, representando el 26% de los escenarios en el Estudio 2 de Bellomo et al. El sistema debe ser capaz de satisfacer estas variaciones sin requerir reimplementaciones mayores ni tiempos de inactividad (downtime).

## 2. Impacto en las Decisiones de Arquitectura

Para que el sistema soporte esta alta modificabilidad, las decisiones arquitectónicas deben orientarse a la **separación de responsabilidades (Separation of Concerns)**. El diseño debe evitar el acoplamiento entre la lógica algorítmica (cómo se calcula una cuota) y las políticas del negocio (cuál es el porcentaje a aplicar). Esto exige extraer la configuración del código fuente y de las variables de entorno de infraestructura, moviéndolas hacia una capa de persistencia ágil (Base de Datos) que permita su consulta dinámica en tiempo de ejecución.

## 3. Análisis del Diseño Actual

Actualmente, el sistema **no aborda de manera óptima** los requisitos derivados de este concern. Tras analizar el entorno (`docker-compose-full.yml`, `.env`) y los controladores en Node.js, se detectó un acoplamiento fuerte. Parámetros críticos como la tasa de interés base o los plazos de meses permitidos se encuentran hardcodeados dentro de los servicios (ej. `CreditRequest.js` y `creditController.js`). Cualquier modificación dictaminada por el banco requeriría alterar el código fuente, reconstruir la imagen de Docker (`docker build`) y reiniciar los contenedores.

## 4. Propuesta de Cambios Arquitectónicos

Para abordar este concern, se proponen los siguientes cambios basados en el principio de _Configurability and Composability_:

* **Externalización Dinámica:** Crear una entidad o tabla `credit_policies` en la base de datos que almacene los parámetros clave (tasa de interés, ratio máximo, plazos).
* **Inyección de Políticas (Composability):** Refactorizar el modelo de dominio para que reciba las reglas de negocio como parámetros dinámicos consultados en tiempo real por un servicio intermediario, en lugar de poseer la lógica estática en su interior.
* **Limpieza de Controladores:** Despojar a los controladores HTTP de cualquier lógica matemática, delegando la responsabilidad a servicios de dominio que integren las políticas vigentes obtenidas de la base de datos sin necesidad de reiniciar la infraestructura en Docker.

## 5. Trade-offs y Riesgos Potenciales

**Modificabilidad vs. Rendimiento (Performance)**

* **Impacto:** Extraer las reglas de negocio hacia la base de datos introduce una latencia adicional, ya que requiere ejecutar una consulta (I/O) por cada solicitud de simulación de crédito.
* **Riesgo asociado:** Si el volumen de transacciones crece, el servicio de base de datos podría convertirse en un cuello de botella. Para mitigar esto a futuro, podría ser necesario introducir una capa de caché (ej. Redis) en el contenedor de Node.js, lo que aumentaría ligeramente la complejidad de la infraestructura local y del despliegue.