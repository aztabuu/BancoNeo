# Actores relevantes y Diagrama de contexto

## Actores del sistema

- Cliente: Persona natural que interactúa con el sistema: simula préstamos, envía solicitudes, firma digitalmente, recibe desembolso, paga cuotas y recibe notificaciones de cobranza si corresponde.
- Institución Financiera (nuestro sistema): orquesta reglas/scoring, integra servicios externos, gestiona firma y sincroniza con el Core.
- Servicio de Validación Biométrica (Biometrika): verifica identidad biométrica previa a la firma/operaciones sensibles.
- Servicio ClaveÚnica (autenticación): autenticar la identidad del cliente con credenciales gubernamentales antes de firmar.
- Entidad Certificadora eCert (Firma Digital Avanzada):Organismo externo que provee y valida la Firma Digital Avanzada de contratos y pagarés, asegurando validez legal.
- Servicio Estado Financiero (DICOM/Equifax): entrega antecedentes/reportes financieros para evaluación de riesgo y admisibilidad.
- Sistema Core: activa y registra la operación de crédito, cuotas y pagos; mantiene el estado del cliente y de la deuda.
- Portales de Pago (Transbank, Servipag): procesan pagos de cuotas y devuelven confirmación al sistema.
- Servicio de Mensajería Multicanal (SMS, email, WhatsApp): envía notificaciones, recordatorios de pago y mensajes operacionales.
- Servicio marketing: Áreas responsables de originar campañas y contactos, que notifican a potenciales clientes con ofertas pre-aprobadas.
- Proveedor Red de Transferencias 7×24 (Desembolso): ejecuta la transferencia del crédito a la cuenta del cliente y reporta su estado.
- Sistemas verificadores emisores(previred, afp, etc): Confirman la validez de los documentos subidos.
- Servicio de extracción de datos(OCR/IA): Extraen la información escaneando archivos pdf.

## Diagrama de contexto

![image.png](uploads/141eff0ec1db08c9e57f9df57cc52f25/image.png){width=900 height=388}