# 02. Dimensión 3 (Cuidados) y Dimensión 4 (Ingresos del Hogar)

## 1. Trabajo No Remunerado y Cuidados (1 pantalla)

- **Tareas del hogar** (limpiar/cocinar, compras/trámites, arreglos/mantenimiento): elegí la frecuencia en la escala horizontal.
- **Cuidado de personas:** incluye niños/as, personas mayores o con discapacidad, **vivan o no en el hogar**.
  - Si cuida a alguien que **no vive en el hogar**, se habilita la pregunta de frecuencia.
- **Comedor o espacio comunitario:** leer las opciones antes de marcar.

---

## 2. Ingresos no laborales y del hogar (1 pantalla)

### Fuentes no laborales (`ingresos_fuentes`)
- Leer todas las opciones (AUH, Tarjeta Alimentar, programas sociales, jubilación/PUAM, cuota alimentaria recibida, ayuda familiar, etc.) y marcar **todas las que correspondan**.
- **"Ninguna de las anteriores"** es excluyente (no se puede combinar con otras opciones).
- 🚨 **Alerta del Bot (Jubilación / PUAM):** si la persona entrevistada es **menor de 60 años** y marcás **"Jubilación / PUAM"**, el Bot dispara alerta de invalidez. Verificá si en realidad cobra una **pensión** o asignación distinta (o avisá a coordinación si es un caso real verificado, ej. retiro por invalidez).

### Monto no laboral vs. Ingreso Total del Hogar (ITH)
- **Monto no laboral (`ingresos_monto_no_laboral`):** suma aproximada del mes pasado **solo** de esas fuentes no laborales de la persona entrevistada.
- **Ingreso Total del Hogar (`ingreso_total_hogar`):** suma aproximada de **TODOS los ingresos del mes pasado de TODAS las personas que viven en la casa** (trabajos + changas + planes + jubilaciones + ayudas).

🚨 **Regla crítica de consistencia (causa frecuente de invalidez en el Bot):**
- El **Ingreso Total del Hogar** **NUNCA** puede ser menor que los ingresos individuales de la persona entrevistada (su ingreso laboral de Dimensión 2 + su ingreso no laboral de Dimensión 4).
- *Ejemplo:* si en Dimensión 2 cargaste un trabajo de \$600.000 y en Dimensión 4 planes por \$200.000 (total propio = \$800.000), el Ingreso Total del Hogar debe ser como mínimo el tramo de **\$700.000–\$800.000 o superior** (nunca \$400.000–\$500.000).
- Si ves que el entrevistado dice un total del hogar menor a lo que ya declaró ganar él/ella mismo/a, **repreguntá suavemente** (*"Antes me dijiste que entre tu trabajo y los planes sumás alrededor de $X, contando también lo de los demás en tu casa, ¿en qué rango estaría el total?"*).

---

⬅️ [Anterior: 01. Empleo y Trabajo Remunerado](01_empleo_y_trabajo.md) · ➡️ [Siguiente: 03. Endeudamiento](03_endeudamiento.md)
