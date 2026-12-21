# Changelog

Todos los cambios notables de este proyecto se documentan de forma incremental siguiendo las fases evaluables de **Unit 4002 — Engineering Mathematics**.

---

## [v3.0] — 2026-12-21 (LO3 + Consolidación final)

### Añadido
- Cuaderno reproducible `LO3_validacion_trigonometria_vectores.ipynb` con validación numérica en Python (`NumPy`, `Pandas`, `Matplotlib`).
- Análisis analítico y computacional de cinemática sinusoidal con desfase (**P6**), superposición en cuadratura por ángulos compuestos (**M3**) y descomposición vectorial 3D de fuerza GRF (**P7**).
- Protocolo de auditoría de discrepancias y precisión IEEE 754 (**D2**), incluyendo estudio de convergencia de malla temporal en P6 (`LO3_convergencia_malla_P6.csv`) y tabla comparativa (`LO3_tabla_discrepancias.csv`).
- Exportación de figuras de validación (`fig_LO3_P6_sinusoidal.png`, `fig_LO3_M3_superposicion.png`, `fig_LO3_P7_vectores_3D.png`).
- Secciones finales del informe acumulativo (2.5, 3.6, actualización de 4.1 con Tabla 4.1 integrada de LO1–LO3, Conclusiones, Cláusula de IA y Referencias en formato Harvard incluyendo bibliografía base).
- Documentación de repositorio (`README.md` y `CHANGELOG.md`).

### Corregido y refinado
- Eliminación de cifras incoherentes en la tabla resumen de síntesis (Sección 4.1), verificando valores reales de LO1 (`Di = 25 mm`, `t_diseño = 2.00 mm`, `2000 N`, `45.0 °C`), LO2 (`r = 0.8262`, `rho = 0.1441`, `t = 5.3377`, `U = 4182.0`, `3.59% / 4.67% > 0.60 s`) y etiquetas de criterios (`P1–P3, M1` y `P4, P5, M2, D1`).
- Incorporación de bloque introductorio Markdown en `LO2_simulacion_y_analisis.ipynb` documentando objetivos, semilla (`SEED = 42`) y ejecución.
- Ajustes editoriales en el documento PDF v3 (notación de unidades de desgaste `mm/10^5 ciclos`, limpieza de delimitadores LaTeX y unificación de referencias Harvard).

---

## [v2.0] — 2026-12 (LO2 — Simulación y estadística)

### Añadido
- Cuaderno reproducible `LO2_simulacion_y_analisis.ipynb` y dataset `stf_prosthesis_fatigue_dataset.csv` (`N = 150`, `SEED = 42`, inspirado en ISO 10328).
- Estadística descriptiva, correlaciones de Pearson y Spearman, regresión lineal OLS (`P0(F) = 0.0243F + 34.63 bar`) y modelos probabilísticos (Normal, Binomial y Poisson).
- Contraste de hipótesis unilateral *t* de Welch respaldado por Shapiro-Wilk y prueba no paramétrica U de Mann-Whitney entre Lote A (`Phi = 0.58`) y Lote B (`Phi = 0.60`).
- Auditoría crítica de recomendaciones generadas por IA (Sección 4.2) y traducción operativa para audiencia no técnica (Sección 4.3).

---

## [v1.0] — 2026-11 (LO1 — Fundamentos y modelado determinista)

### Añadido
- Planteamiento biomecánico, arquitectura mecánica/reológica del amortiguador STF (`SiO2` / PEG-400) y rol externo de IA (RAG + Pydantic).
- Verificación dimensional (M, L, T) y cálculo estructural mediante la ecuación de Barlow para camisa de Al 6061-T6.
- Progresión aritmética de desgaste del retén de PU y serie geométrica de equilibrio térmico estacionario.
- Modelado de carrera sinusoidal básica, decaimiento exponencial de relajación viscoelástica y transición reológica hiperbólica (`tanh`).
