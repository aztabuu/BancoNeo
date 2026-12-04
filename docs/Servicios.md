# Servicios del Sistema Bancario - Narración de Flujos

## Escenario: Cliente en la Página Principal

El cliente accede a \*\*http://localhost:3000\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\* y se encuentra con la página principal del simulador de créditos. Aquí tiene **2 opciones principales**:

1. **Simular un Crédito**
2. **Pagar una Cuota**

---

## Flujo 1: Simulación de Crédito

### Paso 1: El Cliente Selecciona "Simular Crédito"

El cliente hace clic en el botón "Simular Crédito" en la página principal.

**¿Qué sucede técnicamente?**

* El frontend transiciona a **Step 1** (Verificación de Identidad)
* Se muestra un formulario que pide:
  * **RUT** (ej: 8915361-1)
  * **Clave** (ej: clave123)
  * **Correo** (ej: usuario@example.com)
  * **Foto** (captura de cámara en base64)
  * Cuenta

---

### Paso 2: Validación de Identidad

El cliente ingresa sus datos y presiona "Validar Identidad".

**Endpoints y Validación Técnica:**

`POST /api/identity/validate Host: http://localhost:3001 Body (desde el Frontend): { "rut": "8915361-1", "clave": "clave123", "correo": "usuario@example.com", "foto": "data:image/jpeg;base64,/9j/4AAQSkZJRg..." }`

**Middleware de Validación (API_IDENTITY):**

* Verifica que RUT no esté vacío
* Verifica que Clave no esté vacía
* Verifica que Correo no esté vacío
* Verifica que Foto no esté vacía

Si falta alguno, **respuesta de error (400)**:

`{ "ok": false, "blocked": true, "reason": "Faltan campos requeridos", "errors": ["RUT es requerido", "Clave es requerida"] }`

---

### Paso 3: Cálculo de Riesgo Crediticio

Si la validación pasa, **RiskService** (en API_IDENTITY) evalúa el perfil de riesgo del cliente. En principio nosotros pediríamos los datos a una empresa que vende información de clientes y haríamos un cálculo de scoring decente y no esta payasada, pero bueno, es un mockup.

**¿Cómo se calcula el riesgo?**

El servicio comienza con un **score base de 100 puntos** y aplica penalizaciones:

\`Score Base: 100 Penalizaciones:

- Si el RUT contiene "1111" → -20 puntos
- Si la Clave \< 8 caracteres → -10 puntos
- Si el Correo no tiene ".com" → -5 puntos Ejemplo: RUT: "8915361-1" (sin "1111") → 0 puntos restados Clave: "clave123" (8 caracteres) → 0 puntos restados Correo: "usuario@example.com" (tiene ".com") → 0 puntos restados Score Final = 100 - 0 = 100 \`

**Respuesta exitosa de API_IDENTITY:**

`{ "ok": true, "blocked": false, "message": "Todas las validaciones pasaron correctamente", "user": { "rut": "8915361-1", "correo": "usuario@example.com", "riskScore": 100, "validated": true } }`

El frontend recibe esto y **transiciona al Step 2** (Simulación de Crédito).

---

### Paso 4: El Cliente Simula un Crédito

Ahora el cliente ve un formulario para simular su crédito:

* **Monto** (ej: 5,000,000)
* **Plazo** (ej: 12 meses)

El cliente ingresa estos datos. A medida que cambia los valores, el frontend **actualiza dinámicamente** el resumen mostrando:

* Cuota mensual estimada
* Total a pagar
* Tasa de interés según el plazo

**¿Qué sucede técnicamente?**

Cuando el cliente presiona "Evaluar Admisibilidad":

`POST /credit/admissibility Host: http://localhost:3002 Body: { "userId": "8915361-1", "monto": 5000000, "plazo": 12, "balance": 500000 }`

---

### Paso 5: Evaluación de Admisibilidad (API_CREDIT)

**AdmissibilityService** en API_CREDIT verifica si el cliente es elegible.

**Reglas de Negocio:**

\`1. ¿Monto válido? Monto ≤ 40 millones → VÁLIDO Monto \> 40 millones → NO VÁLIDO

2. ¿Plazo válido? Plazo entre 12-60 meses → VÁLIDO Fuera de este rango → NO VÁLIDO
3. ¿Cuota asequible? Cuota ≤ 40% del balance mensual → ASEQUIBLE Cuota \> 40% del balance → NO ASEQUIBLE

Ejemplo:

- Monto: 5,000,000 (\< 40M)
- Plazo: 12 meses (dentro de 12-60)
- Cuota: 5,000,000 / 12 = 416,667
- 40% de balance: 500,000 \* 0.4 = 200,000
- ¿416,667 ≤ 200,000? NO Resultado: NO ADMISIBLE \`

**Respuesta de API_CREDIT (No Admisible):**

`{ "ok": true, "admissible": false, "suggestion": { "suggestedTerm": 24, "suggestedMonthlyPayment": 208333 } }`

**¿Qué ve el cliente?**

* "Lamentablemente no eres admisible con estos parámetros"
* "Te sugerimos: Plazo de 24 meses con cuota de $208,333"

**Si fuera admisible**, la respuesta sería:

`{ "ok": true, "admissible": true, "monthlyPayment": 425890, "summary": { "requestId": "REQ_123", "userId": "8915361-1", "monto": 5000000, "plazo": 12, "cuotaMensual": 425890, "totalAPagar": 5110680, "tasaInteres": "2.99%" } }`

---

### Paso 6: Confirmación del Préstamo (Firma Digital)

Si es admisible, el cliente llega a **Step 2.5** donde **lee los términos** y marca un checkbox que dice:

* "Acepto los términos y condiciones"

Luego presiona **"Confirmar Crédito"**.

**¿Qué sucede técnicamente?**

El frontend envía a API_CREDIT:

`POST /credit/confirm Host: http://localhost:3002 Body: { "monto": 5000000, "cuenta": "12345678", "plazo": 12, "userId": "8915361-1" }`

---

### Paso 7: Desembolso y Guardado en BD (API_CREDIT)

**LoanService** en API_CREDIT procesa el préstamo:

1. **Genera un ID único para la transacción:**

`transactionId = "TXN_1699344300000_abc123" loanId = "LOAN_001"`

2. **Busca la solicitud de crédito aprobada** del usuario en BD12_CREDIT
3. **Crea un préstamo activo en la tabla `active_loans`:**

`INSERT INTO active_loans ( request_id, user_id, principal_amount, interest_rate, monthly_payment, term_months ) VALUES ( 'REQ_123', '8915361-1', 5000000, 0.0299, 425890, 12 );`

4. **Retorna confirmación:**

`{ "ok": true, "deposited": true, "message": "Crédito confirmado y depositado en cuenta 12345678", "transactionId": "TXN_1699344300000_abc123", "loanId": "LOAN_001", "database_saved": true, "data": { "numeroOperacion": "TXN_1699344300000_abc123", "monto": 5000000, "cuenta": "12345678", "plazo": 12, "cuotaMensual": 425890, "tasaInteres": 7, "totalPagar": 5110800, "primerVencimiento": "07/12/2025" } }`

---

### Paso 8: Pantalla de Confirmación Final

El cliente ve **Step 3** con el mensaje:

* "¡Crédito confirmado exitosamente!"
* Número de operación: TXN_1699344300000_abc123
* Monto: $5,000,000
* Primer vencimiento: 07/12/2025
* Cuota mensual: $425,890

El cliente tiene **2 opciones:**

1. **"Volver al Inicio"** → Regresa a Step 0
2. **"Simular Otro Crédito"** → Va a Step 2 para simular otro

---

---

## Flujo 2: Pago de Cuota

### Paso 1: Cliente Selecciona "Pagar Cuota"

En la página principal, el cliente hace clic en **"Pagar Cuota"**.

**¿Qué sucede técnicamente?**

* El frontend transiciona a **Step 1b** (Autenticación para Pagos)
* Se muestra un formulario pidiendo:
  * **RUT** (ej: 8915361-1)
  * **Clave** (ej: clave123)

---

### Paso 2: Validación de Credenciales

El cliente ingresa RUT y clave, presiona "Autenticar".

**Endpoints y Validación:**

`POST /api/identity/validate Host: http://localhost:3001 Body: { "rut": "8915361-1", "clave": "clave123", "correo": "default@example.com", "foto": "data:image/jpeg;base64,..." }`

Si la validación **falla**:

`{ "ok": false, "blocked": true, "reason": "Credenciales inválidas", "errors": ["Clave incorrecta"] }`

Si **pasa**:

`{ "ok": true, "blocked": false, "user": { "rut": "8915361-1", "validated": true } }`

---

### Paso 3: Obtener Estado de la Cuenta

Una vez autenticado, el frontend consulta **API_PAYMENT** para obtener el estado del préstamo:

`GET /loan/8915361-1 Host: http://localhost:3003`

**¿Qué sucede técnicamente en API_PAYMENT?**

El servicio **consulta la BD12_PAYMENT** para buscar el préstamo activo:

`SELECT loan_id, principal_amount, outstanding_balance, monthly_payment, next_payment_date, status FROM active_loans WHERE user_rut = '8915361-1' AND status = 'active' LIMIT 1;`

**Respuesta de API_PAYMENT:**

`{ "success": true, "data": { "loan_id": "LOAN_001", "principal_amount": 5000000, "outstanding_balance": 4574110, "monthly_payment": 425890, "next_payment_date": "2025-12-07", "status": "active" }, "message": "Datos de préstamo obtenidos correctamente" }`

---

### Paso 4: Pantalla de Estado de Cuenta (Step 2b)

El cliente ve **información de su préstamo**:

* Préstamo ID: LOAN_001
* Deuda Actual: $4,574,110
* Cuota Mensual: $425,890
* Próximo Vencimiento: 07/12/2025
* Estado: Activo

El cliente tiene **2 opciones:**

1. **"Volver al Inicio"** → Regresa a Step 0
2. **"Pagar Cuota Ahora"** → Va al formulario de pago

---

### Paso 5: Cliente Realiza el Pago

El cliente presiona **"Pagar Cuota Ahora"** y ve el monto sugerido: **$425,890**

Puede editar el monto si quiere pagar más. Presiona **"Confirmar Pago"**.

**¿Qué sucede técnicamente?**

El frontend envía a **API_PAYMENT**:

`POST /loan-payment Host: http://localhost:3003 Body: { "rut": "8915361-1", "paymentAmount": 425890 }`

---

### Paso 6: Procesamiento del Pago (API_PAYMENT)

**PaymentService** en API_PAYMENT procesa el pago:

1. **Valida los datos:**

\`- ¿RUT presente?

- ¿Monto \> 0? (425,890 \> 0)
- ¿Fondos disponibles (mockup)? \`

2. **Genera un ID de transacción:**

`transactionId = "TXN_1699344500000_def456"`

3. **Calcula comisión:**

`Base: 0.5% de 425,890 = 2,129.45 Mínimo: $1,000 Máximo: $10,000 Fee = $2,129.45 (dentro del rango)`

4. **Actualiza la BD12_PAYMENT:**

\`-- Registra la transacción INSERT INTO transactions ( loan_id, amount, fee, transaction_date, status ) VALUES ( 'LOAN_001', 425890, 2129, NOW(), 'completed' );

\-- Actualiza la deuda UPDATE active_loans SET outstanding_balance = outstanding_balance - 425890, next_payment_date = DATE_ADD(next_payment_date, INTERVAL 1 MONTH) WHERE loan_id = 'LOAN_001'; \`

5. **Retorna confirmación:**

`{ "success": true, "data": { "transactionId": "TXN_1699344500000_def456", "paymentAmount": 425890, "fee": 2129, "totalDebited": 427019, "remainingBalance": 4148220, "nextPaymentDate": "2026-01-07", "updatedLoan": { "loan_id": "LOAN_001", "outstanding_balance": 4148220, "status": "active" } }, "message": "Pago procesado correctamente" }`

---

### Paso 7: Confirmación en Pantalla

El cliente ve la pantalla de **Pago Exitoso**:

* "¡Pago procesado correctamente!"
* Número de transacción: TXN_1699344500000_def456
* Monto pagado: $425,890
* Comisión: $2,129
* Nueva deuda: $4,148,220
* Próximo vencimiento: 07/01/2026

---

### Paso 8: Opciones Finales

El cliente tiene **2 opciones:**

1. **"Volver al Inicio"** → Regresa a Step 0 (página principal)
2. **"Ver Estado de Cuenta"** → Regresa a Step 2b para ver actualizado

---

---

## Ciclo Completo: El Cliente Regresa a Inicio

En cualquier momento, si el cliente hace clic en **"Volver al Inicio"**, regresa a **Step 0** donde puede elegir nuevamente:

* Simular otro crédito
* Pagar otra cuota
* O simplemente salir

---

### Resumen de Flujos

#### Flujo de Simulación de Crédito

Cliente en Inicio\
↓ Hace clic en **"Simular Crédito"**\
↓ **Step 1:** Ingresa RUT, Clave, Correo, Foto\
↓ Presiona **"Validar Identidad"**\
↓ `POST /api/identity/validate (API_IDENTITY)`\
↓ RiskService calcula score\
↓ **Step 2:** Ingresa Monto y Plazo\
↓ Presiona **"Evaluar Admisibilidad"**\
↓ `POST /credit/admissibility (API_CREDIT)`\
↓ AdmissibilityService verifica reglas\
↓ **Step 2.5:** Lee términos y acepta\
↓ Presiona **"Confirmar Crédito"**\
↓ `POST /credit/confirm (API_CREDIT)`\
↓ LoanService guarda en `BD12_CREDIT`\
↓ **Step 3:** Ve confirmación\
↓ Puede volver a Inicio o simular otro

#### Flujo de Pago de Cuota

Cliente en Inicio\
↓ Hace clic en **"Pagar Cuota"**\
↓ **Step 1b:** Ingresa RUT y Clave\
↓ Presiona **"Autenticar"**\
↓ `POST /api/identity/validate (API_IDENTITY)`\
↓ **Step 2b:** Ve estado de cuenta\
↓ `GET /loan/:rut (API_PAYMENT)`\
↓ PaymentService consulta `BD12_PAYMENT`\
↓ Cliente ve deuda y cuota mensual\
↓ Presiona **"Pagar Cuota Ahora"**\
↓ **Step Pago:** Ingresa monto (sugerido o personalizado)\
↓ Presiona **"Confirmar Pago"**\
↓ `POST /loan-payment (API_PAYMENT)`\
↓ PaymentService actualiza `BD12_PAYMENT`\
↓ **Step Final:** Ve confirmación de pago\
↓ Puede volver a Inicio o ver estado actualizado

---

## Resumen: Lo Que el Cliente Ve vs. Lo Técnico

| Acción del Cliente | Lo que ve | Lo que sucede técnicamente |
|--------------------|-----------|----------------------------|
| Ingresa RUT y clave | Validación en curso... | POST a API_IDENTITY con validación middleware |
| Ingresa monto y plazo | Cuota sugerida actualizada | AdmissibilityService evalúa 4 reglas de negocio |
| Acepta términos | Crédito confirmado | LoanService genera ID, guarda en BD12_CREDIT |
| Autoriza pago | Pago procesado | PaymentService actualiza saldo en BD12_PAYMENT |
| Ve estado actualizado | Deuda: $4,148,220 | Consulta SELECT de BD12_PAYMENT en tiempo real |

---

## Puntos de interés

**Reglas de Negocio:** AdmissibilityService evalúa 4 criterios de admisibilidad {Se lo juro que para la última entrega hacemos un modelo de scoring medianamente decente.

**Persistencia:** Datos se guardan en 3 bases de datos independientes

**Transacciones Únicas:** Cada pago/crédito tiene ID único con timestamp

**Flujos Circulares:** Cliente siempre puede volver al inicio