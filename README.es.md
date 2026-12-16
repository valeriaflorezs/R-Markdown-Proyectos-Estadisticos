# 📊 R-Markdown: Proyectos de Estadística Aplicada

[English](README.md) · **Español**

Este repositorio contiene una colección de análisis estadísticos realizados en **R** y documentados con **R Markdown**. El objetivo principal es demostrar la aplicación práctica de la estadística inferencial (pruebas de hipótesis y análisis de correlación) para extraer conclusiones significativas a partir de diferentes conjuntos de datos.

## 🛠️ Habilidades Técnicas y Herramientas

* **Lenguaje de Programación:** R
* **Documentación:** R Markdown (`.Rmd`) para reproducibilidad.
* **Paquetes Clave:** `tidyverse` (manipulación de datos y visualización), `car` (diagnóstico de modelos).
* **Visualización:** Gráficos de dispersión y QQ-Plots para la exploración de datos y verificación de supuestos.

## 📈 Proyectos Incluidos

Cada taller tiene su archivo `.Rmd` (código) y su `.html` (informe renderizado).

### 1. Taller de Tablas de Contingencia y Pruebas Chi-Cuadrado ($\chi^2$)

**Archivos:** `TablaContingenciaME_VFS.Rmd` y `.html`

Este taller se enfoca en evaluar la **independencia** y la **asociación** entre variables categóricas utilizando la prueba de Chi-Cuadrado. Se realizan pruebas de hipótesis con un nivel de significancia de $\alpha = 0.05$.

| Análisis Destacado | Conclusión Principal |
| :--- | :--- |
| **Sobrevivencia Animal** | No hay evidencia suficiente para afirmar que la supervivencia por intervalo de tiempo difiera entre machos y hembras (p = 0.0556). |
| **Proyectos Sociales vs. Doctores** | Se encontró una asociación significativa: la existencia de un proyecto de trabajo social **depende** del número de doctores en la universidad (p = 0.0310). |
| **Hábitos de Sueño por Sexo** | La proporción de estudiantes que se acuestan temprano **difiere significativamente** entre hombres y mujeres (p = 0.00207). |
| **Problemas Visuales y Uso de PC** | Existe una asociación significativa: los problemas visuales **están asociados** con los hábitos de trabajar en el computador (p = 0.00072). |

---

### 2. Taller de Coeficientes de Correlación

**Archivos:** `Taller_Correlacion_VF_KB.Rmd` y `.html`

Este taller examina la **fuerza** y la **dirección** de la relación lineal o monótona entre dos variables continuas, aplicando el coeficiente de correlación de Pearson ($\rho$) y el coeficiente de Spearman.

| Análisis Destacado | Coeficiente de Correlación | Conclusión Principal |
| :--- | :--- | :--- |
| **Publicidad vs. Ventas** | Pearson ($r \approx 0.062$) | **No existe** relación lineal significativa (p = 0.8191). |
| **Proyectos vs. Ayudas (Universidades)** | Pearson ($r \approx -0.667$) | Correlación negativa significativa: **a mayor número de proyectos, menor ayuda** (p = 0.0177). |
| **Peso vs. Volumen (Recipientes)** | Pearson ($r \approx 0.792$) | Correlación positiva fuerte y significativa. |
| **Promedios de Calificaciones** | Spearman ($\rho \approx 0.807$) | Correlación positiva muy fuerte: un mejor promedio pasado se asocia fuertemente con un mejor promedio actual. |
| **Peso vs. Presión Arterial** | Pearson ($r \approx 0.773$) | Correlación positiva fuerte y significativa. |

## 💡 Cómo Ver los Archivos

Para ver los resultados completos (incluyendo gráficos, código R y resultados de pruebas), se recomienda abrir los archivos generados:

1.  Abrir el archivo `.html` (o `.pdf`) correspondiente en el navegador.
2.  Si desea ejecutar o modificar el análisis, abra el archivo `.Rmd` en RStudio.
