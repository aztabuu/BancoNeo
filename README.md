# BancoNeo
<p align="center">
  <img src="docs/img/logo_banconeo.png" alt="Logo BancoNeo" width="300">
</p>


<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL_8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Microservices](https://img.shields.io/badge/Architecture-Microservices-0A66C2?style=for-the-badge)
![Scrum](https://img.shields.io/badge/Methodology-Scrum-6DB33F?style=for-the-badge)

</div>

El repositorio de BancoNeo es privado, pero este repositorio deja pública la documentación de cómo funciona la plataforma web.
La documentación está disponible en [Documentación de BancoNeo](./docs/README.md).

Primera versión por Lucas Roilar, Tomás Molina, Luis Soto. Segunda versión por Cristóbal Aguilera, Matias Carrasco, Matias Santibañez y Amaro Vergara. 

## 1. Contexto y Problema de Negocio

Una institución financiera tradicional enfrentaba una pérdida sostenida de participación de mercado frente a competidores digitales debido a altos costos operacionales y tiempos de aprobación de hasta **1 semana** para préstamos de consumo.

El objetivo del proyecto fue diseñar y construir una plataforma **100% digital, autoatendida y disponible 24/7** que permitiera completar el ciclo completo (validación de identidad, precalificación, simulación proactiva, firma y desembolso) en **menos de 7 minutos**, protegiendo al cliente contra el sobreendeudamiento mediante un límite máximo de carga financiera del **25% de sus ingresos**.

---

## 2. Arquitectura y Stack Tecnológico

El sistema está diseñado bajo una **arquitectura orientada a microservicios** orquestada con **Docker Compose**, desacoplando la autenticación, la lógica crediticia y el procesamiento de pagos para aislar fallos y reducir la superficie de ataque:

| Componente | Puerto | Responsabilidad Principal |
| :--- | :---: | :--- |
| **`FRONTEND`** | `3000` | Interfaz web guiada por pasos: precalificación, simulación proactiva, carga de PDFs, firma y portal de pagos. |
| **`API_IDENTITY`** | `3001` | Validación de identidad (RUT, credenciales, biometría simulada) y evaluación inicial de scoring de riesgo. |
| **`API_CREDIT`** | `3002` | Motor de admisibilidad (regla del 25%), sugerencia proactiva de crédito, extracción OCR de documentos y desembolso. |
| **`API_PAYMENT`** | `3003` | Consulta de estado de cuenta, cálculo de comisiones y procesamiento de pagos de cuotas en línea. |
| **`mysql_shared`** | `3306` | Persistencia relacional desacoplada por dominio (`BD12_IDENTITY`, `BD12_CREDIT`, `BD12_PAYMENT`). |

---

## 3. Metodología y Evolución del Proyecto

El desarrollo se ejecutó de manera incremental a lo largo de dos etapas académicas en la **Universidad Técnica Federico Santa María (UTFSM)** bajo prácticas ágiles (**Scrum**, **SEMAT** y **Planning Poker**):

* **Fase 1 — Prototipo Base (Análisis y Diseño de Software):** Levantamiento de requisitos con stakeholder, modelado de dominio, diagramas de secuencia e implementación del flujo core (`HU01` a `HU06`: simulación, solicitud, validación de identidad, pago en línea, firma digital e historial).
* **Fase 2 — Evolución, Calidad y Escalabilidad (Ingeniería de Software):**
  * **Nuevas capacidades funcionales (`HU07` a `HU11`):** Sugerencia proactiva de préstamo, precalificación express, visualización de probabilidad de aprobación, extracción automática de datos desde PDFs (OCR) y validación de integridad mediante códigos QR.
  * **Calibración empírica de estimaciones:** Uso de escala Fibonacci (`1–13 SP`) calibrada mediante Planning Poker a una velocidad real del equipo de **~2 horas por Story Point**.
  * **Ingeniería de Calidad y Atributos Arquitectónicos:** Evaluación de *Concerns* (Seguridad, Disponibilidad/Consistencia y Modificabilidad), pruebas de estrés con **Apache JMeter** (10.000 usuarios concurrentes) y análisis estático con **SonarCloud** (remediación de vulnerabilidades críticas en `Dockerfile` y generación criptográfica de IDs con `crypto.randomBytes`).
---

### Landing
<p align="center">
  <img src="docs/img/landing.png" alt="Landing" width="1000">
</p>

### Pantalla de registro de cuenta en BancoNeo
<p align="center">
  <img src="docs/img/pantalla_registro.png" alt="Pantalla de registro" width="1000">
</p>

<details>
  <summary><h3><b><h3>Solicitar crédito: Paso a paso</b></h3></summary>
  
### Al solicitar un crédito: Paso 1 - Validación de identidad
<p align="center">
  <img src="docs/img/identidad1.png" alt="Paso de identidad 1" width="1000">
  
  <img src="docs/img/identidad2.png" alt="Paso de identidad 2" width="1000">
</p>

### Al solicitar un crédito: Paso 2 - Subida de documentos
<p align="center">
  <img src="docs/img/documentos.png" alt="Paso de documentos" width="1000">
</p>

### Al solicitar un crédito: Paso 3 - Simulación de crédito
<p align="center">
  <img src="docs/img/simulacion1.png" alt="Paso de identidad 1" width="1000">
</p>

### Al solicitar un crédito: Paso 4 - Firmar el contrato
<p align="center">
  <img src="docs/img/revision1.png" alt="Paso de revisión de crédito" width="1000">
  
  <img src="docs/img/revision2.png" alt="Paso de revisión de crédito" width="1000">
</p>

### Al solicitar un crédito: Paso 5 - Aprobación del crédito
<p align="center">
  <img src="docs/img/aprobacion.png" alt="Aprobación del crédito" width="1000">
</p>
</details>

<details>
  <summary><h3><b>Ver mi historial de créditos</b></h3></summary>

<p align="center">
  <img src="docs/img/historial.png" alt="Historial" width="1000">
</p>

</details>

<details>
  <summary><h3><b>Pagar mis cuotas</b></h3></summary>
  
Se solicitaron dos créditos más para ver la sección con cuotas.
  
<p align="center">
  <img src="docs/img/activo1.png" alt="Pagar mis cuentas 1" width="1000">
  <img src="docs/img/activo2.png" alt="Pagar mis cuentas 2" width="1000">

  Al apretar el botón de 'Pagar cuota actual' lo llevaría a una pasarela de pagos como Webpay Plus (Transbank), en este proyecto no se consideró implementar esa parte.
  
  <img src="docs/img/activo3.png" alt="Pagar mis cuentas 3" width="500">
</p>

</details>

<details>
  <summary><h3><b>Crédito sugerido</b></h3></summary>

<p align="center">
  <img src="docs/img/sugerido1.png" alt="Sugerido 1" width="600">
  
  <img src="docs/img/sugerido2.png" alt="Sugerido 2" width="600">
  
  <img src="docs/img/sugerido3.png" alt="Sugerido 3" width="600">
</p>

</details>
