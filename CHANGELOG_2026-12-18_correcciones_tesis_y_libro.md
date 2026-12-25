# Correcciones de la tesis y del libro Springer (18 dic 2026)

Fuente autoritativa: `D:\Dropbox\PHD\THESIS\SLIMA_Thesis_Research_ver_2026_rev_11` (tesis) y su subproyecto `BOOK_Springer` (libro).
Copia de seguridad previa a los cambios: `_backup_pre_book_fixes_20261218\` (incluye `main_pre_fixes.pdf` y `book_pre_fixes.pdf`).

## 1. Tablas y cifras corregidas contra los logs de ejecución

Logs usados: `LCHAI v2/oncology-xai/Thesis/logs/pattern_classifier_results/output_ablation_loss_functions.txt`,
`output_kfold_statistical_validation.txt`, `logs/mutation_5fold_results/summary_table.csv`, `fold_statistics_auroc.csv`,
y el código `ablation_loss_functions.py` (parámetros reales de cada pérdida).

| Dónde | Antes | Ahora |
|---|---|---|
| Cap. 2 §2.4.2–2.4.5, §2.6.x y tabla `tab:loss_variants_bg` | Pérdidas inventadas (Focal/LS standalone, Combined Arc+Cos, Triplet+Angular, Center Loss, FuzzyCosFace, FuzzySphereFace) | Las 18 pérdidas realmente ejecutadas (Softmax, ArcFace, CosFace, SphereFace, SphereFace2, VPL, UniFace, AdaptiveFace + 10 variantes FuzzyArcLoss) |
| Cap. 5 tabla 5.2 (`tab:loss_variants`) | ídem | 18 pérdidas con sus parámetros de ejecución |
| Cap. 6 tabla 6.1 (`tab:singlerun_all18`) | Valores inventados (p.ej. V2 Optuna 94.48, ArcFace 93.38, Softmax 92.87) | Valores del log: SphereFace 95.03, V2 Optuna 93.95, V2.5 SubCenters 93.82, AdaptiveFace 93.46, CosFace 93.46, V2 ClassParams 93.03, V3 SC 92.94, …, Softmax 91.31, UniFace 89.08 |
| Cap. 6 narrativa de selección para K-fold | — | Justifica por paradigma la selección de ArcFace (rango 11), Softmax (14) y V3 SubCenters (7) |
| Cap. 4 §ClassParams y Fig. 4.6 | 12 ó 15 hiperparámetros (inconsistente), τ_k inventados (0.55/0.30), "~300 trials" | 18 hiperparámetros (s_k, m_k, τ_k × 6 clases), τ_k reales del código (0.35 micropap./papilar, 0.45 cribriforme, 0.50 lepídico, 0.60 sólido, 0.65 acinar), rango 6 de 18 con 93.03 % |
| Figuras `singlerun_18losses_bar.png` y `fuzzyarcloss_v2_classparams.png` | Nombres y valores inventados | Regeneradas con los valores del log (scripts `batch14.py` y `classparams.py` actualizados en `Thesis/figures/figure_scripts/`) |
| Cap. 6 KRAS TCGA-55-7815, balance SHAP (texto, pie de figura y tabla resumen) | 59 % / 41 % | 56 % / 44 % (log: Emb 55.8 % / Pat 44.2 %) |
| Cap. 6 TP53 AUPRC medio (B2) | ≈0.64, brecha ≈0.08 | ≈0.70, brecha ≈0.02 (`summary_table.csv`: 0.695) |
| Cap. 6 RBM10 AUPRC medio (FC-MIL), 5 menciones | ≈0.17, brecha ≈0.49 | ≈0.18, brecha ≈0.48 (0.180) |
| Cap. 6 delta RBM10 FC-MIL vs B2 | +0.026 | +0.019 (0.661 − 0.642) |
| Abstract, Kurzfassung, Cap. 7 | Regímenes (i)/(ii)/(iii) con orden distinto al de los capítulos | Regime A (saturación del encoder), B (señal fuera de la ontología), C (término cruzado en el espacio de etiquetas), igual que Cap. 3 y 6 |

Nota: el Apéndice C "additional results" contiene cifras por fold no respaldadas, pero no se compila en `main.tex` ni en el libro; se dejó sin tocar.

## 2. Marcas tipográficas de IA eliminadas (archivos compilados)

- Rayas largas `---`: 713 → 0 en los archivos que se compilan (reemplazadas por comas, paréntesis o dos puntos según el contexto; en títulos de párrafo por dos puntos).
- Flechas en prosa (`$\to$`, `$\rightarrow$`, `$\Rightarrow$`): 101 → 44; las 44 restantes son notación matemática legítima (dominio/codominio de funciones, `Linear(512 → 256)`).
- `\checkmark`: 19 → 0 (tablas: "Yes"/"Borderline"; criterios de éxito: "met").
- Ningún `---` ni `—` en el texto del PDF final (verificado con PyMuPDF).

## 3. Compilación

- Tesis `main.pdf`: 299 páginas, 0 errores, 0 referencias/citas sin resolver. Copia en el workspace: `SLIMA Thesis corrected ver 18 dec 2026.pdf`.
- Libro `BOOK_Springer/book.pdf` (svmono): 331 páginas, 0 errores. Los capítulos del libro se regeneraron desde la tesis corregida con `_tools/build_book_sources.py` y se fusionaron (merge a 3 vías) con las ediciones manuales previas del libro (colocación de figuras, anchos de tabla, bibliografía por capítulo, sección "Structure of the Book"). Prefacio, introducciones de capítulo y agradecimientos del libro también limpiados. Copia: `SLIMA Thesis Book Springer version ver 18 dec 2026.pdf`.

## 4. Cuestionario Springer

`2026-Springer_BookData Questionnaire_Lima_FILLED.docx` rellenado (título/subtítulo y alternativas, datos del autor, biografía de 50 palabras, monografía, disciplinas, nivel "Research", fechas de entrega 15 ene – 15 mar 2027, ~85–90 k palabras ≈ 190–200 páginas Springer, 49 tablas y 80 figuras en color, descripción de contraportada, 6 USP, material suplementario, literatura competidora, comentarios incl. interés en Open Access).

Pendiente de confirmar por el autor antes de enviarlo: **ORCID iD** (dejado como "[to be confirmed by the author]"), dirección institucional (puesta la del Departamento de Informática, Bd de Pérolles 90, 1700 Fribourg) y las fechas de entrega propuestas.
