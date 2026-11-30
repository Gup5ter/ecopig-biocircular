# EcoPig / Cooperativa Bio-Circular

Proyecto de **Ciencia de Datos para Negocios y Economía Circular** enfocado en la valorización de residuos porcinos en **Chimalhuacán, Estado de México**, combinando analítica de datos, simulación, viabilidad operativa y visualización interactiva.

## Propuesta del proyecto
* **Tambos Inteligentes de doble cámara:** Separación sólido-líquido con enfoque de cero vertidos bajo **NOM-001-SEMARNAT** y sistema de incentivos por **Eco-Puntos**.
* **Co-peletización térmica:** Transformación de residuos sólidos en pellets biocombustibles ($16\text{ MJ/kg}$, $85\text{–}120\,^\circ\text{C}$, rendimiento del $85\%$) y biochar/fertilizante orgánico.
* **Enfoque de negocio y normativa:** Evaluación de simulación de **Monte Carlo** ($100{,}000$ iteraciones, percentiles 50 y 95), punto de equilibrio ($7{,}102\text{ kg/mes}$ de pellets) y marco regulatorio/operativo (**NOM-001-SEMARNAT**, **NOM-052-SEMARNAT**, **LGEC**, **SAS/RESICO**).

## Estructura del repositorio
* `Codigo_Prototipico.ipynb` — Modelo base de estimación de estiércol en Python (`pandas`, `scikit-learn`) a partir de variables zootécnicas y climáticas.
* `docs/` — Reporte técnico del proyecto (`Reporte Tecnico e investigacion Puerquitos_PP FINAL.pdf`).
* `dashboard/` — Interfaz web interactiva (`ecopig_completo (12).html`) con visualización de datos y métricas.

> **Nota sobre material audiovisual:** Los videos promocionales y explicativos del proyecto se mantienen fuera de este repositorio por privacidad/resguardo de propiedad intelectual y por el peso de los archivos multimedia.

## Cómo verlo en tu computadora
1. Clona o descarga este repositorio.
2. Abre `dashboard/ecopig_completo(12).html` en tu navegador (o usa la extensión *Live Server* en VS Code).
3. Si quieres revisar el código en Python, abre el cuaderno en `notebooks/` usando VS Code o Google Colab.
