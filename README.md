<p align="center"><img src="assets/banner.webp" alt="Quality dashboard for Fishing Engineering degrees (AUDIT/AICU)" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202024-0b1120?style=flat-square" alt="Learning project 2024"> <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# Quality dashboard for Fishing Engineering degrees (AUDIT/AICU)

> **Learning project (2024).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

A Streamlit dashboard for monitoring the quality of Fishing Engineering university programmes, framed around the AUDIT and AICU quality assurance systems. It uses simulated indicators (graduation rate, satisfaction, audit and accreditation scores, employability, skills) for four universities from 2010 to 2024. It shows annual trends, score distributions and side-by-side comparison of institutions.

### What it does

- Generation of 60 rows of synthetic KPIs (4 universities x 15 years) with random uniform values
- Annual mean trends for nine indicators
- 3x3 grid of score distributions
- Institution and indicator selectors for comparison

### Data

Simulated data: fishing_engineering_quality_data.csv (generated in Study_record.ipynb)

### Stack

`streamlit` · `pandas` · `matplotlib` · `seaborn` · `faker`

### Run it

```bash
pip install -r requirements.txt
streamlit run Dashboard.py
jupyter notebook Study_record.ipynb
```

### Notes and limitations

All data are random and synthetic, so trends carry no meaning; it is a prototype of the dashboard layout only.

## Español

# Panel de calidad para titulaciones de Ingeniería Pesquera (AUDIT/AICU)

> **Proyecto de aprendizaje (2024).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Panel en Streamlit para seguir la calidad de las titulaciones universitarias de Ingeniería Pesquera, planteado en torno a los sistemas de garantía de calidad AUDIT y AICU. Usa indicadores simulados (tasa de graduación, satisfacción, puntuaciones de auditoría y acreditación, empleabilidad, competencias) de cuatro universidades entre 2010 y 2024. Muestra tendencias anuales, distribuciones de las puntuaciones y comparación entre instituciones.

### Qué hace

- Generación de 60 filas de indicadores sintéticos (4 universidades x 15 años) con valores aleatorios uniformes
- Tendencias de la media anual de nueve indicadores
- Rejilla 3x3 de distribuciones de puntuaciones
- Selectores de institución e indicador para comparar

### Datos

Datos simulados: fishing_engineering_quality_data.csv (generado en Study_record.ipynb)

### Tecnologías

`streamlit` · `pandas` · `matplotlib` · `seaborn` · `faker`

### Cómo ejecutarlo

```bash
pip install -r requirements.txt
streamlit run Dashboard.py
jupyter notebook Study_record.ipynb
```

### Notas y limitaciones

Todos los datos son aleatorios y sintéticos, así que las tendencias no significan nada; es solo un prototipo de la estructura del panel.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · MIT</sub></p>
