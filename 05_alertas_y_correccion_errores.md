# 05. Alertas y Cómo Corregir Errores

En el relevamiento existen **dos tipos de alertas**:
1. **Avisos en pantalla dentro de KoboCollect** (aparecen *durante* la entrevista para que revises antes de seguir).
2. **Alertas del Bot de Seguimiento en Telegram** (evalúan la encuesta *después* de enviarla y pueden marcarla como **INVÁLIDA**).

---

## 1. Avisos en pantalla dentro de KoboCollect

Cuando aparece una pantalla de aviso (`acknowledge`), **no significa que el formulario se haya roto**: es un semáforo amarillo para chequear que no haya un error de tipeo.

| Aviso en pantalla | Cuándo aparece | Qué tenés que revisar |
|---|---|---|
| **Más de 12 integrantes** | `cant_habitantes > 12` | Verificar que no se tipeó un número de más (ej. `14` en vez de `4`). |
| **Confirmación de 0 deudas** | Se marcó *"Ninguna de las anteriores"* en los 10 rubros | Repasar con la persona si realmente no tiene ninguna tarjeta, cuota, fiado, préstamo familiar ni servicio vencido. |
| **Monto menor a \$5.000** | `d_monto < 5000` | Verificar que no faltaron ceros (ej. tipear `500` en vez de `50000` o `500000`). |
| **Deuda total de tarjeta menor al último resumen** | En tarjeta (sin haber pagado el total), `d_monto < tj_monto_resumen` | Recordar que la deuda total incluye el último resumen **más** las cuotas pendientes; corregir si se invirtieron los montos. |
| **Todas las cuotas pagadas (saldo \$0)** | `d_cuotas_pagadas = d_cuotas` | Verificar si la deuda sigue activa (si ya está totalmente saldada, no debería cargarse como deuda vigente). |
| **Cuotas × valor cuota menor al monto inicial** | `d_cuotas × d_valor_cuota < d_monto` | Revisar si hubo un error de tipeo en la cantidad de cuotas, el valor de la cuota o el monto inicial. |

---

## 2. Motivos de invalidez en el Bot de Telegram (`/invalidas` y `/wiki`)

El Bot revisa cada encuesta descargada de Kobo y la marca como **INVÁLIDA** si incumple alguna de estas reglas:

| Motivo de invalidez | Qué lo dispara | Cómo prevenirlo en campo |
|---|---|---|
| **Duración demasiado corta** | La entrevista duró menos de **3 minutos** (`180 seg`) | No completar formularios a las apuradas ni enviar pruebas desde el teléfono de campo. |
| **Sin deudas declaradas** | `n_deudas = 0` | Confirmar antes de encuestar que la persona/hogar tenga al menos una deuda activa. |
| **Cuota supera el monto de la deuda** | En un préstamo/cuotas, `d_valor_cuota > d_monto` | Revisar ceros al cargar el valor de la cuota y el monto inicial. |
| **Resumen de tarjeta supera la deuda total** | En tarjeta (cuando **no** se pagó el total del resumen), el último resumen supera `d_monto` | Verificar que `d_monto` incluya el resumen impago + cuotas pendientes. Si se pagó el total del resumen, esta alerta no aplica. |
| **Menor de 60 años con PUAM / Jubilación** | `edad_resp < 60` y marcó jubilación/PUAM en Dimensión 4 | Chequear si corresponde a otra prestación (pensión, AUH, etc.); si es real (ej. invalidez), avisar a coordinación. |
| **Jornada laboral excesiva** | Suma de horas semanales de todos los trabajos `> 112 hs` | Cargar **horas totales semanales**, no mensuales ni duplicadas. |
| **Inconsistencia de ingresos** | Ingreso individual (laboral + no laboral) supera en más de un **20%** el techo del tramo de **Ingreso Total del Hogar** | Confirmar que el Ingreso Total del Hogar incluya **todos** los ingresos del entrevistado + los del resto del hogar (ya se admite un 20% de margen por redondeos y tramos). |
| **Sostén del hogar sin ingresos** | Se declaró principal sostén económico pero registra **\$0** de ingresos | Revisar que no haya quedado sin cargar el ingreso laboral o no laboral. |
| **Cupo excedido (relevador/a o barrio)** | Ya se completó tu cupo (total, género o franja `14–29` / `30–59` / `60+`) | Consultar `/cuotas` o `/relevadora` en el Bot **antes** de iniciar nuevas encuestas. |

---

## 3. Cómo corregir errores sin romper la encuesta

### A. Durante la entrevista (en KoboCollect, antes de enviar)

| Situación | Qué hacer | Qué **NO** hacer |
|---|---|---|
| **Te equivocaste en un monto, cuota, edad o respuesta puntual** | Volvé atrás con la flecha `Atrás` (o desde el índice arriba a la derecha `☰`), corregí esa pregunta y avanzá de nuevo. | No borres ni reinicies toda la encuesta. |
| **Te olvidaste de marcar una entidad ANTES de empezar a cargar montos** *(estás en la pantalla de confirmación del Paso 2)* | Podés volver atrás a las Pantallas 1–3 y marcarla sin problema (todavía no hay datos cargados en `repeat_deuda`). | — |
| **Te olvidaste de una deuda DESPUÉS de haber cargado las fichas de deuda** | Avanzá hasta el resumen final y respondé **Sí** en **"¿Te acordaste de alguna otra deuda que faltó cargar?"** para agregarla al final sin tocar las anteriores. | 🚨 **NUNCA vuelvas atrás a marcar una entidad en un rubro anterior** después de cargar deudas: Kobo corre las posiciones y mezcla los montos de una deuda con otra. |
| **Cargaste un integrante de más en el hogar** | Si todavía no cargaste las fichas siguientes, podés bajar `cant_habitantes`. Si ya cargaste todas las fichas, tené en cuenta que bajar el número borra siempre la **última** ficha. | No bajes `cant_habitantes` sin revisar luego las fichas que quedaron. |

### B. Después de haber enviado la encuesta

- **Si el Bot la marcó como INVÁLIDA por un error real de carga** (ej. un cero de más en un monto o rango de ingresos mal elegido): avisá a tu **coordinador/a** con el **número de ID** (`/id ###`) para corregirlo en KoboToolbox.
- **Si el Bot la marcó como INVÁLIDA pero el caso es 100% real y verificado** (ej. una persona de 55 años que realmente cobra jubilación por invalidez, o una entrevista muy ágil pero completa): avisá a coordinación con el **ID** para que evalúe una **aprobación manual (`/aprobar <id>`)**.

---

⬅️ [Anterior: 04. Costos no monetarios y Cierre](04_costos_y_cierre.md) · 🏠 [Volver al índice](README.md)
