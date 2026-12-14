# 03. Dimensión 5: Endeudamiento

Es el bloque central de la encuesta. Funciona en **4 pasos ordenados**.

---

## Paso 1 — Selección de entidades (3 pantallas, 10 rubros)

Marcá todas las entidades con las que la persona tenga **alguna deuda, tarjeta, préstamo, cuota, fiado o factura vencida impaga** (esté al día o atrasada).
- Si en un rubro **NO** tiene deuda, marcá obligatoriamente **"Ninguna de las anteriores"** (es excluyente).
- Marcá cada entidad **UNA SOLA VEZ** (en el Paso 2 se indican los productos que tiene ahí).

### Orden de las 3 pantallas
1. **Pantalla 1:** Bancos · Billeteras virtuales · Financieras / tarjetas no bancarias / cooperativas · Prestamistas particulares.
   - 📌 **Cuenta DNI** va dentro de **Banco Provincia**; **BNA+** va dentro de **Banco Nación** (no marcarlos dos veces).
   - 📌 **Brubank** y **Reba** están en **Billeteras virtuales**.
2. **Pantalla 2:** Cadenas de supermercados y retail · Comercios de cercanía, venta directa y oficios · **Redes personales** (Familiar, Amigo/a o conocido/a, Patrón/a o empleador/a, Otro vínculo).
3. **Pantalla 3:** **Servicios y vivienda** (solo si tiene facturas vencidas impagas o equipo en cuotas) · Estado e impuestos · Otras deudas.

> ⚠️ **Si marcó "Ninguna de las anteriores" en los 10 rubros (0 deudas):** aparece una pantalla de confirmación. Recordá que para este relevamiento las encuestas **sin ninguna deuda** disparan alerta en el Bot: verificá bien si no tiene ni una tarjeta en cuotas, ni fiado, ni préstamo familiar, ni servicios vencidos.

---

## Paso 2 — Qué productos tiene en cada entidad marcada

Para cada entidad (excepto **Prestamistas particulares** y **Redes personales**, que pasan directo como Préstamo sin mostrar esta pantalla):
- Marcá **todos** los tipos de deuda que tenga con esa entidad (ej. en Banco Galicia puede marcar **Tarjeta VISA** + **Préstamo**).
- Cada opción marcada genera una ficha independiente en el Paso 3 (1 deuda por entidad y tipo).
- Al terminar el Paso 2, aparece una pantalla de confirmación con el listado total de deudas a relevar. **Es el mejor momento para verificar si faltó alguna entidad antes de cargar los montos.**

---

## Paso 3 — Detalle de cada deuda (3 rutas automáticas)

Según el tipo de deuda, el formulario lleva automáticamente por una de estas **3 rutas**:

### 💳 Ruta A — Tarjetas de crédito tradicionales
*(Aplica a VISA, MASTERCARD y tarjetas propias de Bancos o Billeteras.)*

1. **Monto total del último resumen:** si no recuerda exacto, **dejalo en blanco** → aparece un desplegable obligatorio en tramos de \$100.000.
2. **Qué pudo pagar en ese último resumen:** total / más que el mínimo / solo el mínimo / **"No pude pagar o pagué menos del mínimo"**.
   - Si elige *"No pude pagar o pagué menos del mínimo"*, pregunta inmediatamente si **le bloquearon o inhabilitaron la tarjeta**.
3. **Deuda total acumulada hoy:** ⚠️ **Aclarar siempre** que incluye el **último resumen MÁS todas las cuotas que faltan vencer de compras anteriores**. Si no recuerda exacto, dejalo en blanco para elegir el rango de \$100.000.
   - *Ojo:* si el total acumulado queda **menor** al último resumen (y no pagó el total), aparece un aviso para revisar ambos números.

### 🏦 Ruta B — Préstamos, compras en cuotas y tarjetas propias de cadenas/financieras
*(Aplica a préstamos formales, compras en cuotas sin tarjeta, crédito de tienda, tarjetas propias de supermercados/financieras, y préstamos informales/redes que se paguen en cuotas.)*

- **4 datos núcleo OBLIGATORIOS** (si la persona no recuerda el número exacto, ayudale a dar una **estimación aproximada**):
  1. **Monto inicial** del préstamo o compra (en pesos).
  2. **Cantidad total de cuotas** (si es un solo pago con fecha fija, poné **`1`**).
  3. **Cuántas cuotas ya pagó** (si todavía no pagó ninguna, poné **`0`**).
  4. **Valor de cada cuota** (en pesos).
- **Frecuencia de pago:** diario, semanal, quincenal, mensual, semestral u otro.
- *(En esta ruta **no** se pide fecha de inicio ni saldo restante: el formulario los calcula automáticamente.)*
- ⚠️ **Cuidado con las alertas:** verificá que el **valor de la cuota no sea mayor al monto total** de la deuda (error típico de agregar un cero de más), y que `cuotas × valor cuota` no dé menor al monto inicial.

### 🧾 Ruta C — Deudas abiertas sin cuotas fijas
*(Aplica a fiado/libreta, descubierto bancario, facturas/impuestos vencidos, y préstamos de prestamistas/redes/otras sin cuotas fijas.)*

- **En fiado, descubierto y boletas/impuestos vencidos:** pide el **monto total acumulado** que debe hoy (opcional → si no recuerda, rango de \$100.000) y mes/año aproximado.
- **En préstamos/redes abiertos:** pide **monto inicial** pedido + mes/año aproximado + **cuánto le falta pagar hoy** (opcional → rango de \$100.000).

---

### Bloques comunes (al final de cada deuda)
- **Destino:** para qué usó el dinero o qué compró (se omite automáticamente en servicios, impuestos, multas, cuota escolar y salud).
- **Situación de pago hoy (`d_estado_pago`):**
  - En **tarjetas**, cuenta como **vencida** si hoy debe al menos un resumen vencido sin haber cubierto el pago mínimo.
  - *"No tiene fecha de vencimiento pactada"* solo aparece en **Ruta C (Deudas abiertas)**.
  - Si está **vencida**, pregunta hace cuánto tiempo no puede pagar (1 semana, 2 semanas, 1 mes, 2 meses…); solo si responde *"No sabe"* pide cantidad de cuotas/resúmenes vencidos.
  - Si está **al día**, pregunta si tuvo algún atraso en los últimos 12 meses.
- **Cobranza y presión:** aparece solo si está vencida hoy o tuvo atraso en los últimos 12 meses (quién contactó, si hubo hostigamiento/escrache a terceros/amenazas y si exigieron o embargaron algo).

---

## Paso 4 — Revisión final y deudas olvidadas

Al terminar todas las deudas aparece un **resumen** con cada deuda, el **total de saldos vigentes** y la **cuota mensual estimada**:
- Si hay un **monto mal tipeado** en una deuda ya cargada, podés volver atrás a esa ficha puntual y corregirlo.
- 🚨 **Si la persona se acordó de una deuda que faltó cargar:** **NO vuelvas atrás a marcar entidades en las Pantallas 1–3.** Avanzá una pantalla y respondé **Sí** en **"¿Te acordaste de alguna otra deuda que faltó cargar en la lista anterior?"** — ahí podés cargar todas las deudas faltantes de forma segura sin desordenar las anteriores.

---

⬅️ [Anterior: 02. Cuidados e Ingresos](02_cuidados_e_ingresos.md) · ➡️ [Siguiente: 04. Costos no monetarios y Cierre](04_costos_y_cierre.md)
