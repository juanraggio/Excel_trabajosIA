# 📊 Mercado Laboral en Inteligencia Artificial: Análisis y Dashboard en Excel

![Vista Previa del Dashboard](img/excel_dashboard_preview.png)

## 📌 Descripción del Proyecto
Este proyecto analiza un conjunto de datos de **15,000 ofertas de empleo en Inteligencia Artificial**, evaluando salarios, niveles de experiencia, modalidades de trabajo remoto, distribución geográfica e industrias demandantes. La solución está construida de punta a punta en **Microsoft Excel**, integrando ingesta de datos crudos, automatización de transformaciones mediante fórmulas avanzadas, resolución de 10 preguntas de negocio centrales y la creación de un tablero ejecutivo interactivo.

---

## 🏗️ Estructura del Libro de Trabajo (`TrabajosIA Skull.xlsx`)

| Pestaña | Propósito y Contenido |
| :--- | :--- |
| **`📌 Menu`** | Panel de navegación inicial con botones e hipervínculos hacia las secciones clave del libro. |
| **`🖥️ Dashboard`** | Tablero visual con gráficos dinámicos y segmentadores (*slicers*) interactivos para análisis en tiempo real. |
| **`❓ Preguntas`** | Catálogo de las 10 preguntas de negocio principales, indicando la metodología analítica y fórmulas aplicadas. |
| **`📊 Respuestas`** | Consolidación de tablas dinámicas y cálculos estadísticos que responden a cada objetivo analítico. |
| **`🗃️ Dataset`** | Base de datos limpia (15,000 filas) con 23 columnas estandarizadas y campos calculados en español. |
| **`📄 Dataset crudo`** | Datos fuente originales en formato CSV desestructurado para mantener la trazabilidad. |
| **`🛠️ Tabla aux I / II`** | Tablas de equivalencia para el mapeo de niveles de experiencia (`SE`, `EN`, `MI`, `EX`) y tamaño de empresa (`S`, `M`, `L`). |

---

## 🛠️ Fórmulas y Funciones Aplicadas

* **Búsqueda y Mapeo Relacional:** Uso de `BUSCARV` / `XLOOKUP` cruzando el dataset principal con `Tabla aux I` y `Tabla aux II` para estandarizar códigos de experiencia (`SE` ➔ **SENIOR**, `EN` ➔ **ENTRY LEVEL**) y tamaño de empresa (`M` ➔ **MEDIUM**, `L` ➔ **LARGE**).
* **Lógica Condicional Dinámica:** Aplicación de `SI` / `SI.CONJUNTO` para categorizar el ratio de trabajo remoto en rangos funcionales (**BAJO**, **INTERMEDIO**, **ALTO**).
* **Métricas Estadísticas Salariales:** Fórmulas `MAX`, `MIN` y `PROMEDIO` para calcular remuneraciones anuales e ingresos mensuales divididos por período (`Salario / 12`).
* **Modelado Dinámico:** Tablas dinámicas entrelazadas con segmentadores de datos por país, nivel educativo e industria.

---

## 💡 Hallazgos e Insights de Negocio

* **Estructura Salarial Global:**
  * **Salario Anual Promedio:** $115,348.97 USD ($9,612.41 USD/mes).
  * **Salario Máximo:** $399,095.00 USD/año ($33,257.92 USD/mes).
  * **Salario Mínimo:** $32,519.00 USD/año ($2,709.92 USD/mes).
* **Industrias con Mayor Oferta de Empleo:** Lideradas por **Retail** (1,063 puestos), **Media** (1,045 puestos), **Automotive** (1,020 puestos) y **Consulting** (1,020 puestos).
* **Empresas Top en Masa Salarial:** TechCorp Inc, Future Systems, Cloud AI Solutions y Quantum Computing Inc.
* **Distribución de Requisitos Educativos:** La demanda se distribuye de manera homogénea entre titulaciones de grado y posgrado (**Bachelor**: 3,789 puestos, **Associate**: 3,785 puestos, **Master**: 3,748 puestos, **PhD**: 3,678 puestos).
* **Distribución por Experiencia:** Participación equitativa en la contratación entre perfiles **Mid-Level** (3,781), **Employee Experience** (3,760), **Senior** (3,741) y **Entry Level** (3,718).

---

## 📁 Estructura del Repositorio

```text
├── datos/
│   └── TrabajosIA Skull.xlsx
├── img/
│   ├── excel_dashboard_preview.png
│   └── arquitectura_tablas.png
└── README.md
