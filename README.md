# Conversor Bolsa → Control de Operaciones Diarias FIP

Página estática (GitHub Pages) que convierte el CSV diario de la Bolsa de Comercio en el Excel `Control_Operaciones_Diarias_FIP_DD.MM.YYYY.xls`.

- Todo se procesa en el navegador; no usa servidor.
- Código 832 = Compra (monto en Cargo); otro = Venta (monto en Abono).
- Fecha de pago: T+2 hábil (PM = T+1, PH = T+0), con feriados de api.boostr.cl.
- Historial guardado en el navegador (localStorage).
