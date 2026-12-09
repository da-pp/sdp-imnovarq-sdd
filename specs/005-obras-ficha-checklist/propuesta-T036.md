# Propuesta T036: devolución o cobro final de la liquidación de cancelación

- **Estado:** Borrador, pendiente de aprobación (N-017).
- **Qué cambia:** CA-7.2 de la spec y §cancelar del plan.

Cuando se apruebe, el texto se pasa a `spec.md` y `plan.md`, y este archivo se borra.

## Cambio en la spec (CA-7.2, segunda oración)

> Administración revisa el saldo propuesto y lo confirma.
> - **Si el cliente debe**, al confirmar se genera una cuota «Saldo por cancelación» por ese monto, ya habilitada. El cliente la paga como cualquier otra: sube el comprobante, Administración lo valida y se emite el recibo.
> - **Si el estudio devuelve**, Administración registra la devolución (monto, medio, fecha y comprobante de su transferencia). Se emite una **constancia de devolución** numerada, que el cliente recibe por email y ve en Mis pagos.
> - **Cuando se paga la cuota o se registra la devolución**, la liquidación queda **saldada**. Si el saldo es cero, queda saldada al confirmarla.

**Por qué una constancia y no un recibo:** el recibo dice que el estudio recibió dinero, y en una devolución pasa lo contrario.

## Cambio en el plan

### Modelo (migración que solo agrega)
- **`EstadoLiquidacion`:** se agrega `SALDADA`. El ciclo queda `PROPUESTA → CONFIRMADA → SALDADA`.
- **`liquidaciones_cancelacion`:** se agregan `cuota_id` (la cuota de saldo, si el cliente debe) y `saldada_en`.
- **Tabla nueva `devoluciones`:**
  - `id`
  - `liquidacion_id`, único: una devolución por liquidación, sin devoluciones parciales, como pasa con los pagos (D-008)
  - `monto`, `moneda`, `medio` (TRANSFERENCIA | EFECTIVO), `fecha`
  - `adjunto_id`: el comprobante de la transferencia del estudio
  - `numero`: `DEV-AAAA-NNNN`, con la misma numeración correlativa que los recibos
  - `pdf_id`
  - `registrada_por`, `created_at`

### Comportamiento
1. **Confirmar** (`POST …/liquidacion-cancelacion/confirmar`, ya existe) según el sentido del saldo:
   - **Cobrar:** en la misma transacción crea la cuota «Saldo por cancelación».
     - Va en la moneda de la liquidación, con `obraId`, habilitada y con el número siguiente del plan.
     - Se avisa al cliente por el circuito de siempre (`cuota-habilitada`).
     - **Excepción a T035:** si se rechazan sus comprobantes, esta cuota vuelve a Habilitada en lugar de anularse.
   - **Devolver:** queda Confirmada, a la espera de la devolución.
   - **Saldo cero:** pasa directo a Saldada.
2. **Cuota de saldo pagada** (consumidor de `cobros.cuota-pagada`): la liquidación pasa a Saldada.
3. **Registrar la devolución:** `POST /obras/{id}/liquidacion-cancelacion/devolucion` (multipart: `moneda`, `medio`, `fecha`, `adjunto`).
   - Solo Administración (`comprobantes-recibos` APROBAR).
   - Exige una liquidación Confirmada con sentido Devolver. El monto es el saldo, sin parciales.
   - En una transacción: guarda la devolución, la numera, deja la liquidación Saldada, audita (`DEVOLUCION_REGISTRADA`) y emite el evento `obras.devolucion-registrada`, con clave propia (N-022).
4. **Constancia:** el worker de PDF la arma con una plantilla nueva, `constancia-devolucion`, con el mismo estilo que el recibo. Después se envía por email al titular del cliente.
5. **Lectura:**
   - `GET /obras/{id}/liquidacion-cancelacion` suma `cuotaId`, `devolucion` y `saldadaEn`.
   - `GET /devoluciones/{id}/pdf` lo pueden pedir el estudio y el cliente dueño.
   - `GET /estado-de-cuenta` suma `devoluciones` por cliente.

### Web
- **Carpeta de la obra, panel de liquidación (Administración):**
  - botón «Registrar devolución», con formulario y comprobante;
  - estado «Saldada», con el enlace a la cuota o a la constancia.
- **Mis pagos:** una sección «Devoluciones» con el PDF de cada constancia.

### Pruebas
- **Unit:** sentido del saldo y estado de la liquidación según el sentido.
- **e2e:**
  - confirmar con saldo a cobrar crea la cuota; pagarla deja la liquidación saldada;
  - confirmar con saldo a devolver y registrar la devolución emite la constancia (PDF y email) y deja la liquidación saldada;
  - el saldo cero queda saldado al confirmar;
  - sin permiso da 403, y una liquidación que no está confirmada no admite devolución;
  - el cliente ve su constancia y no la de otro cliente.
- **Web:** unit de los textos de estado; el Playwright de cobros y obras sigue en verde.

### Tamaño
Medio día, en 5 commits: modelo, cobro final, devolución y constancia, web, Playwright.
