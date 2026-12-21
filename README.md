# Amortiguador Pasivo de Impacto con Fluido STF para Prótesis Transtibiales

**Asignatura:** Unit 4002 — Engineering Mathematics (2026/2027)  
**Institución:** MSMK — The University of Science & Technology (UCS Madrid)  
**Titulación:** Bachelor's Degree in Mechanical and Industrial Mechatronics Engineering  
**Autor:** Ignacio Ortiz de Salido Del Corral  
**Tutor:** Ángel Manuel García Carmona  

---

## Descripción del proyecto

Este repositorio reúne los cuadernos reproducibles, conjuntos de datos, tablas de auditoría numérica y gráficas del estudio acumulativo (**LO1, LO2 y LO3**) sobre el modelado matemático, reológico, estructural, estadístico y vectorial de un **amortiguador monoaxial pasivo** basado en un fluido espesante por cizallamiento (**STF:** suspensión coloidal de nanopartículas de SiO₂ en PEG-400) para prótesis transtibiales bajo requisitos inspirados en la norma **UNE-EN ISO 10328:2017**.

El flujo metodológico sigue un enfoque ***paper-first***: derivación analítica manual previa, validación computacional reproducible en Python (`NumPy`, `Pandas`, `SciPy` y `Matplotlib`) y auditoría de discrepancias frente a precisión IEEE 754.

---

## Estructura del repositorio

| Archivo | Etapa | Descripción |
| :--- | :---: | :--- |
| `LO2_simulacion_y_analisis.ipynb` | LO2 | Simulación paramétrica (`SEED = 42`, `N = 150`), estadística descriptiva, correlaciones, modelos probabilísticos y contrastes de hipótesis. |
| `stf_prosthesis_fatigue_dataset.csv` | LO2 | Dataset sintético balanceado de 150 ensayos simulados inspirados en ISO 10328 (Lote A: Φ = 0.58 vs. Lote B: Φ = 0.60). |
| `LO3_validacion_trigonometria_vectores.ipynb` | LO3 | Validación numérica de cinemática sinusoidal con desfase (P6), superposición de ondas (M3), descomposición vectorial 3D (P7) y auditoría D2. |
| `LO3_tabla_discrepancias.csv` | LO3 | Tabla comparativa de auditoría entre valores manuales redondeados y resultados numéricos en Python (D2). |
| `LO3_convergencia_malla_P6.csv` | LO3 | Estudio de convergencia de malla temporal en P6 (N ∈ {10², 10³, 10⁴, 10⁵}). |
| `fig_LO3_P6_sinusoidal.png` | LO3 | Gráfica de desplazamiento axial con desfase φ = -π/3 rad frente a topes (±15.0 mm). |
| `fig_LO3_M3_superposicion.png` | LO3 | Gráfica de superposición en cuadratura y onda equivalente reducida (R = 10.77 mm). |
| `fig_LO3_P7_vectores_3D.png` | LO3 | Descomposición 3D de la fuerza GRF en componente axial y transversal. |
| `README.md` | General | Documentación principal y guía de reproducibilidad. |
| `CHANGELOG.md` | General | Registro incremental de versiones (v1.0 → v3.0). |

*(Nota: si las figuras `.png` se alojan en una subcarpeta como `figuras/`, actualice las rutas según corresponda).*

---

## Resumen de resultados clave

* **LO1 (Modelado determinista):** Camisa en aluminio 6061-T6 (Dᵢ = 25 mm, t_diseño = 2.00 mm, rosca M28×1), factor de seguridad S_real ≈ 9.42 (cuasiestático, 40.74 bar) y 4.80 (pico dinámico de 80 bar); vida útil estimada del retén de poliuretano de 2.5 × 10⁶ ciclos (preventivo a 2.0 × 10⁶); techo térmico asintótico de 45.0 °C; holgura de carrera de 3.00 mm y tiempo de relajación nominal de 0.555 s.
* **LO2 (Simulación estadística y probabilidad):** Dataset reproducible (N = 150, `SEED = 42`). Correlación de Pearson `fuerza_impacto_N` vs. `presion_pico_bar`: r = 0.8262 (R² = 0.6826); Spearman `cadencia_hz` vs. `tiempo_relajacion_s`: ρ = 0.1441 (p = 0.0786, no significativa). Contraste unilateral *t* de Welch entre Lote B (Φ = 0.60, media 0.5700 s) y Lote A (Φ = 0.58, media 0.5502 s): t = 5.3377, p = 1.74 × 10⁻⁷ (U de Mann-Whitney: U = 4182.0, p = 1.33 × 10⁻⁷). Superan el umbral de 0.60 s el 3.59% teórico (Normal) y el 4.67% observado.
* **LO3 (Trigonometría avanzada, vectores 3D y auditoría D2):**
  * **P6:** t_pico = 5/36 s ≈ 0.1389 s, retraso de 55.6 ms y holgura libre de 3.00 mm.
  * **M3:** R = √116 ≈ 10.77 mm, α ≈ 0.3805 rad (21.80°) y margen libre de 4.23 mm.
  * **P7:** ||F|| ≈ 1951.92 N (F_axial ≈ 1938.79 N [99.33%]; F_trans ≈ 226.04 N aislada por rótulas Uniball).
  * **D2:** Discrepancia relativa máxima inferior al 0.012% (propagación de redondeo intermedio en F_trans); error de discretización O(Δt) en P6 (0.0006% con N = 100 000 puntos); precisión IEEE 754 en identidad M3 (7.11 × 10⁻¹⁵ mm) y ortogonalidad P7 (3.64 × 10⁻¹¹ N²).

---

## Cómo reproducir los resultados

1. Abra `LO2_simulacion_y_analisis.ipynb` o `LO3_validacion_trigonometria_vectores.ipynb` en **Google Colab** o **Jupyter Notebook**.
2. Dependencias estándar de Python 3: `numpy`, `pandas`, `scipy` y `matplotlib` (preinstaladas en Google Colab).
3. Ejecute todas las celdas secuencialmente (**Entorno de ejecución → Ejecutar todas** / *Runtime → Run all*).
4. Compruebe que los archivos `.csv` y `.png` regenerados coinciden con los almacenados en este repositorio.

---

## Alcance, limitaciones y uso de IA

* El dataset `stf_prosthesis_fatigue_dataset.csv` es una **simulación paramétrica reproducible** inspirada en ISO 10328 y no sustituye ensayos destructivos reales en banco hidráulico.
* Los modelos de LO3 asumen marcha armónica pura, superposición lineal y equilibrio cuasiestático con rótulas esféricas ideales sin fricción.
* Se declara el uso de IA generativa (Google Gemini) exclusivamente como apoyo en la estructuración de código, scripts gráficos y revisión editorial. Todas las derivaciones analíticas, decisiones de diseño y auditorías D2 han sido verificadas de forma independiente por el autor. código, scripts gráficos y revisión editorial. Todas las derivaciones analíticas, decisiones de diseño y auditorías D2 han sido verificadas de forma independiente por el autor.
