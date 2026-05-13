# 📊 Estadísticas – Acompañamiento Docente para mayores de 25 años

Dashboard interactivo y responsivo que visualiza los datos del padrón oficial del proyecto “Acompañamiento docente a mayores de 25 años sin secundaria” (Ley 24.521 / Decreto 2759/11). Muestra indicadores clave y gráficos estadísticos sobre 57 personas inscriptas.

## 🚀 Vista previa de funcionalidades

- **KPIs rápidos**: total de inscriptos, edad promedio, distribución por género y disponibilidad horaria más frecuente.
- **Gráficos interactivos** (Chart.js):
  - 🎯 Preferencias de carrera (gráfico de torta).
  - ⏰ Disponibilidad horaria (gráfico de barras).
  - 📆 Distribución etaria por rangos (barras).
  - ⚧ Proporción por género (gráfico dona).
- **Datos complementarios**: edad mínima/máxima, mediana, dobles intereses.
- **Diseño responsive** – se adapta a móviles, tablets y escritorio.

## 📁 Estructura del proyecto

El proyecto consta de un único archivo `index.html` que contiene:

- HTML semántico.
- CSS embebido (estilos modernos, sistema de grillas flex).
- JavaScript nativo + **Chart.js** (CDN) para generar los gráficos.

## 📋 Fuente de datos

Los datos fueron extraídos del archivo `listadoInteresadosHoraCarr.pdf` (listado definitivo de 57 inscripciones). Las métricas calculadas incluyen:

- **Total de menciones a carreras**: 60 (3 personas con doble interés).
- **Edad**: promedio 31.8 años, mediana 31, rango 24–48.
- **Género**: 46 mujeres (80.7%) y 11 varones (19.3%).
- **Disponibilidad horaria**: mayormente “Total” (34 personas, 59.6%).

## 🛠️ Tecnologías utilizadas

- HTML5
- CSS3 (Flexbox, Grid, media queries)
- JavaScript (vanilla)
- [Chart.js](https://www.chartjs.org/) v4.4.0 – gráficos interactivos.

## 💻 ¿Cómo ejecutarlo?

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Edge, Safari).
3. No se requiere servidor local ni dependencias adicionales (Chart.js se carga vía CDN).

## 📐 Personalización

- Los datos estadísticos están definidos en el bloque `<script>` dentro de arrays como `careerData`, `availData`, `ageData`, `genderData`. Puedes modificarlos si dispones de un listado actualizado.
- Los colores de los gráficos y estilos generales se pueden cambiar en la sección `<style>`.

## 📌 Notas

- El gráfico de carreras considera **60 menciones** porque hay tres personas que indicaron dos carreras de interés.
- Un registro no contiene edad (N°30), por lo que los cálculos etarios se basan en 56 personas.

## 📄 Licencia

Este proyecto es de uso libre para fines educativos y de difusión institucional.

---

_Desarrollado como herramienta de visualización de datos para el programa de acompañamiento docente._
