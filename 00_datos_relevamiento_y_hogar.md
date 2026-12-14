# 00. Datos de Relevamiento y Dimensión 1: Hogar e Integrantes

## 1. Datos de Relevamiento (Pantalla 1)

- **Barrio y Relevador/a:** seleccioná tu barrio y tu nombre desde el desplegable.
  - ⚠️ **Atención:** el barrio y tu nombre determinan a qué **cupo** suma la encuesta en el Bot de seguimiento. Si marcás un barrio equivocado, la encuesta no te sumará a tu meta.

---

## 2. Cantidad de integrantes del hogar

- **Quién cuenta como integrante:** todas las personas que viven en la vivienda y **comen de la misma olla o comparten gastos diarios**, contando a la persona entrevistada.
  - Si vive sola, poné **`1`**.
  - Si hay más de **12 integrantes**, aparece un aviso de verificación en pantalla para confirmar que no fue un error de tipeo.
- 🚨 **Cuidado clave:** **NO reduzcas este número después de haber cargado las fichas de integrantes.** Si pusiste `5`, cargaste 5 personas y luego volvés atrás y lo bajás a `4`, KoboCollect **borra la última ficha cargada**.

---

## 3. Ficha de cada integrante

El formulario abre una pantalla por cada integrante:

- **Integrante N° 1 = siempre es la persona entrevistada ("vos").**
  - Edad mínima obligatoria: **14 años** (entre 14 y 110).
  - La edad y el género de esta ficha 1 son los que **consumen tus cupos** de seguimiento:
    - Género: Mujeres (`Mujer`, `Mujer trans/travesti`) y Varones (`Varón`, `Varón trans`).
    - Franjas de edad: `14–29` (`n1`), `30–59` (`n2`) y `60+` (`n3`).
  - Solo para la ficha 1 se pregunta el **máximo nivel educativo** cursado o finalizado.
- **Integrantes N° 2 en adelante:**
  - Si es un bebé menor de 1 año, poné **`0`**.
  - El parentesco siempre es **respecto de la persona entrevistada**.
  - La pregunta de **ingresos propios** aparece automáticamente para la persona entrevistada y para todo integrante de **14 años o más**.
- **Nombre o apodo:** es **opcional**; sirve solo para no perderse durante la entrevista (ej. al elegir quién es el principal sostén del hogar) y no se publica en los datos.
- **Identidad de género:** respetar siempre la autopercepción; si la persona no desea responder, existe la opción **"Prefiere no contestar"**.

---

## 4. Composición y sostén económico del hogar

- Si el hogar tiene **2 o más personas**, aparece un resumen con todos los integrantes y se pregunta **quién es el principal sostén económico** (la persona que aporta más ingresos).
- ⚠️ **Atención para evitar alerta en el Bot:** si la persona entrevistada dice ser el **principal sostén económico**, asegurate luego en las dimensiones de Trabajo e Ingresos de registrar correctamente sus ingresos (laborales y/o no laborales). Declarar ser sostén con **\$0 de ingresos** dispara una alerta de invalidez.

---

⬅️ [Volver al índice](README.md) · ➡️ [Siguiente: 01. Empleo y Trabajo Remunerado](01_empleo_y_trabajo.md)
