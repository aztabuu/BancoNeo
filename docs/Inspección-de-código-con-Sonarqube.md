---
title: Inspección de código con Sonarqube
---
Se ejecutó una inspección de software en nuestro proyecto usando Sonarqube disponible a través de Sonarcloud.

Se obtuvieron los siguientes resultados del análisis:

![ss_analisis.png](uploads/779a02a59cd0a513128155901bfec07e/ss_analisis.png){width="900" height="465"}

Con 81 issues abiertas en el atributo de Security (Seguridad), 75 en Reliability (Fiabilidad) y 166 en Maintainability (Mantenibilidad).

Se eligieron dos quality issues que consideramos importantes:

![ss_11.png](uploads/99b0267deff630ad539e7684cb20eaec/ss_11.png){width="720" height="544"}

En todas nuestras API estamos copiando recursivamente en nuestro Dockerfile, lo que puede sin darnos cuenta añadir información sensible al contenedor. **Esto afecta directamente la seguridad con una severidad alta.**

![ss_12.png](uploads/03e3571e321600cffc000b12860e11b5/ss_12.png){width="702" height="213"}

Esto es un problema ya que las directivas de `ADD` y `COPY` soportan copiar recursivamente los directorios y patrones globales. Cuando directorios completos son copiados, podría incluirse en la imagen información sensible (credenciales, keys privadas o archivos de configuración).

Si la imagen de Docker incluyera estos archivos cualquier participante que pueda acceder a la imagen o a un contenedor corriendo podría extraer esa información, llevando a un robo de credenciales e identidad, exposición de las keys privadas o la filtración de detalles de configuración que llevarían a ataques contra nuestra aplicación.

![ss_21.png](uploads/69ac90daa00e2af40064089b7543d9ab/ss_21.png){width="660" height="600"}

En varias secciones de nuestro código donde vemos los servicios estamos usando el generador de números pseudoaleatorio que nos brinda la función `Math.random()`. **Esto afecta directamente la seguridad con una severidad media.**

![ss_22.png](uploads/f1fc9b5561e16087a7bb9dbf15b9cfc5/ss_22.png){width="712" height="365"}

El atacante que sabe o puede adivinar el estado de este generador podría predecir el siguiente valor que va a ser generado, esta función depende de un generador de números pseudoaleatorio débil y no tiene que ser usada en aplicaciones críticas de seguridad o para proteger información sensible, para estos casos hay que usar un generador de números pseudoaleatorio criptográficamente seguro.

**En Mantenibilidad daremos prioridad a las de severidad alta**, ya que en su mayoría no tardan mucho en dar solución.

![image.png](uploads/cfb24301ab0013ce6bae348b5f72502f/image.png){width="767" height="338"}

**En Seguridad daremos prioridad a las de severidad alta**, ya que ponen en riesgo nuestra infraestructura de manera crítica.

![image.png](uploads/88a8596d2a0adc1b166893da6aac8b83/image.png){width="900" height="334"}

**En Fiabilidad haremos las que más podamos**, ya que son issues de pequeños detalles que se podrían mejorar.

![image.png](uploads/cfb0bc55483056531c137a525006fd58/image.png){width="900" height="323"}

**Tiempo empleado en este ítem: 2 horas**

## **_Re-inspección — Corrección de Quality Issues_**

A partir de los quality issues identificados en la inspección inicial realizada con SonarCloud, se procedió a corregir los dos issues de mayor severidad detectados en el proyecto PBM.

---

#### Issues corregidos

##### Issue 1 — Security · Critical

**Descripción:** El uso de `COPY . .` en los Dockerfiles copiaba recursivamente todo el directorio de construcción hacia el contenedor, lo que podía incluir archivos sensibles como credenciales, claves privadas o archivos de configuración no destinados al entorno de producción.

**Archivos afectados:**

* `PBM/API_CREDIT/Dockerfile`
* `PBM/API_IDENTITY/Dockerfile`

**Corrección aplicada:** Se reemplazó la instrucción `COPY . .` por una copia explícita únicamente de los directorios y archivos necesarios para la ejecución del servicio (`src/`, `index.js`), evitando así la inclusión involuntaria de información sensible en la imagen Docker.

![image.png](uploads/9caaaa6a97c9aec8e51623b0330984c2/image.png){width="173" height="125"}

##### Issue 2 — Security · Major

**Descripción:** Se utilizaba `Math.random()` para generar IDs de transacción en `loanService.js`. Esta función no es criptográficamente segura, por lo que un atacante podría predecir los valores generados y comprometer la integridad de las transacciones.

**Archivo afectado:**

* `PBM/API_CREDIT/src/services/loanService.js`

**Corrección aplicada:** Se reemplazó `Math.random()` por `randomBytes()` del módulo nativo `crypto` de Node.js, que provee un generador de números pseudoaleatorios criptográficamente seguro (CSPRNG).

![image.png](uploads/f6dd3b712353530dd954e8f1b9fbbc18/image.png){width="482" height="95"}

#### Resultados de la re-inspección

Una vez incorporados los cambios al branch `main`, SonarCloud ejecutó automáticamente una nueva inspección a través del pipeline de CI/CD configurado en el proyecto.

![image.png](uploads/176a33b36217b8be8b7e07b06e82b763/image.png){width="875" height="317"}

Los dos issues corregidos ya no aparecen en el reporte de SonarCloud. La reducción de 3 issues en Security corresponde a las correcciones aplicadas en los dos Dockerfiles y en `loanService.js`.

Los screenshots de la re-inspección se encuentran versionados en la carpeta `inspections/` del repositorio.

#### Conclusión

Las correcciones aplicadas resolvieron los issues de mayor severidad identificados en la inspección inicial. El Quality Gate pasó a estado **Passed**, lo que indica que el nuevo código analizado cumple con los criterios de calidad establecidos por SonarCloud.

**Tiempo empleado en este ítem: 1.5 horas**