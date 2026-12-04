---
title: Pruebas de Carga Apache JMeter
---
# **Plan de Pruebas de Carga (JMeter)**

**Para analizar y evaluar la tolerancia del sistema a la carga de solicitudes múltiples, se diseñaron 3 pruebas para diferentes endpoints de la aplicación.**

**Luego, se seleccionó el Caso 3 para ejecutar la prueba, ya que en general, la base de datos es el punto débil de las aplicaciones frente a altas solicitudes que requieren almacenar datos en ella.**

**Se descargó e instaló la aplicación Apache JMeter, y se configuró como se detalla mas adelante en el Caso 3.**

## **1. Diseño de los Casos de Prueba (Suite)**

Para este proyecto, hemos diseñado 3 casos de prueba orientados a los endpoints críticos del negocio:

### **Caso 1: Evaluación de Riesgo (Risk Check)**

\- **Endpoint**: `POST /api/identity/validate` (Puerto 3001)

\- **Descripción**: Simula la carga de múltiples usuarios validando su riesgo crediticio simultáneamente.

\- **Configuración**: 1000 usuarios concurrentes (Threads) en un periodo de 10 segundos (Ramp-up).

\- **Resultado Esperado**: Tiempo de respuesta promedio (Average Response Time) menor a 1 segundo.

### **Caso 2: Verificación de Admisibilidad (Admissibility Check)**

\- **Endpoint**: `POST /api/credit/admissibility` (Puerto 3002)

\- **Descripción**: Simula la carga de usuarios consultando si son admisibles para un crédito.

\- **Configuración**: 1000 usuarios concurrentes en 10 segundos.

\- **Resultado Esperado**: Tiempo de respuesta menor a 1 segundo.

### **Caso 3: Confirmación de Préstamo (Loan Confirmation)**

\- **Endpoint**: `POST /api/credit/confirm` (Puerto 3002)

\- **Descripción**: Simula múltiples usuarios confirmando su crédito al mismo tiempo. Al ser una operación transaccional, es la más propensa a cuellos de botella.

\- **Configuración**: 10000 usuarios concurrentes en 10 segundos.

\- **Resultado Esperado**: Tiempo de respuesta menor a 1 segundo.

## **2. Resultados de la Prueba (Ejecución del Caso 3)**

### 2.1 Gráfico del Tiempo de Respuesta

![RPTgraph.png](uploads/83d7ca5d9316299598fabe2e58903753/RPTgraph.png){width="851" height="436"}

### 2.2 Summary Report

![SummaryReport.png](uploads/8007733b412122b3cd3bd65e5df47dfc/SummaryReport.png){width="852" height="186"}

## 3. Análisis de Resultados

Sometimos el endpoint de Confirmación de Préstamo (`POST /api/credit/confirm`), el cual requiere escritura en base de datos MySQL, a una alta carga de 10.000 usuarios en 10 segundos. Nuestro resultado esperado era un tiempo de respuesta menor a 1 segundo.

Como se observa en el Summary Report, el 100% de las peticiones falló en alcanzar el resultado esperado. Aunque el servidor no colapsó (respondía con HTTP 200 OK), el gráfico de tiempos de respuesta muestra una evidente saturación y encolamiento.

Creemos que este comportamiento se debe a que el 'Connection Pool' de MySQL y el Event Loop de Node.js alcanzaron su capacidad máxima de concurrencia. Al no poder procesar 10.000 escrituras simultáneas, el sistema encoló las transacciones. Esto provocó que los tiempos de respuesta se degradaran linealmente, pasando de un mínimo de 2 segundos para las primeras peticiones, hasta casi 54 segundos (53.893 ms) para las últimas, evidenciando un claro cuello de botella en la capa de persistencia de datos bajo estrés.

### Tiempo Total Empleado: \~ 4 horas