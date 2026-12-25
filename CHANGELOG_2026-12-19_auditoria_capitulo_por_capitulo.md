# Auditoría capítulo por capítulo del libro Springer y propagación a la tesis (19 dic 2026)

Fuente autoritativa: `D:\Dropbox\PHD\THESIS\SLIMA_Thesis_Research_ver_2026_rev_11` (tesis, `main.pdf`, 302 pp.) y `BOOK_Springer` (libro, `book.pdf`, 335 pp.).
Entregables actualizados en esta carpeta: `SLIMA Thesis corrected ver 19 dec 2026.pdf` y `SLIMA Thesis Book Springer version ver 19 dec 2026.pdf`.
Ambos compilan sin referencias indefinidas ni etiquetas duplicadas.

Hechos canónicos (de `provenance/README.md`, `logs/`, `summary_table.csv`, `output_kfold_statistical_validation.txt`, `check_fuzzy_measure.py`):

| Hecho | Valor ejecutado | Lo que decía el texto |
|---|---|---|
| Matriz de confusión ANORAK (D1) | 128 tiles (20 % de 637, seed 42), macro-F1 88.63 %; acinar 36/36, lepídico 17/17, sólido 22/22, cribriforme 8/14, micropapilar 10/14, papilar 23/25 | 138 tiles, 89.2 %, 21/21, 16/16, 12/19, 10/13 |
| Cohorte del benchmark de mutaciones (D2) | 505 slides / 505 pacientes, 404 train / 101 test por fold | 687 slides / 668 pacientes, 549 / 138 |
| Prevalencias (D2) | TP53 50.3 % (254), KRAS 27.3 % (138), KEAP1 18.2 % (92), EGFR 14.7 % (74), STK11 13.3 % (67), RBM10 6.9 % (35) | 38.0 / 20.4 / 14.3 / 11.4 / 9.9 / 5.4 % (261/140/98/78/68/37) |
| Selección de modelo (D3) | AUROC en el fold de test tras cada epoch, mejor epoch, patience 15; sin split interno; sesgo +0.02 a +0.11 AUROC | "subset de validación 10 % del fold de entrenamiento" |
| K-fold del clasificador (D6) | V2 92.31 ± 2.05, primero de los 5 en K-fold (empate estadístico con ArcFace y Softmax; p = 0.0011 vs SphereFace); segundo de 18 en single-run | "primero entre 18 pérdidas, p = 0.001 vs la mejor baseline" |
| Embeddings (D8) | float32, 38.6 GB | float16, ~20 GB |
| Medida difusa FC-MIL (D10) | masas de Möbius 2-aditivas (σ), Choquet sobre tiles (512 por paso); BCE sola, sin L1 ni penalización de monotonía (verificadas a posteriori) | "6 Shapley + 15 índices, L1 λ=0.01, penalización λ_M=0.1" |
| Encoder ABMIL (D11) | una capa Linear(d,256)+LayerNorm+ReLU+Dropout (131 840 parámetros) | "red feedforward de dos capas" |
| Entrenamiento (D12) | AdamW 1e-4, wd 1e-5, CosineAnnealingLR (T_max 50, η_min 1e-6), batch 1, clip 5.0, sin acumulación, BCE ponderada | Adam 2e-4, warm restarts T0=10, acumulación de 4 |

## Libro Springer: cambios por capítulo (de atrás hacia delante)

- **Cap. 8 (Conclusiones):** V2 "primero de 18, p = 0.001 vs la baseline más fuerte" → primero de los 5 del K-fold (empate con ArcFace/Softmax), segundo de 18 en single-run; FC-MIL "único ganador" en KRAS/RBM10 → ganador nominal, márgenes no significativos (+0.002, p = 0.92; +0.019, p = 0.106); "beats a strong encoder" → "nominally exceeds (not statistically significant)"; "five-mechanism taxonomy" → tres mecanismos; 687 → 505; RBM10 5.4 %/EGFR 11.4 % → 6.9 / 13.3 / 14.7 %; Shapley+interacciones → masas de Möbius; referencias `ch:evaluation`/`ch:implementation` reasignadas (el Apéndice A contiene `sec:impl:repro:limitations`, Cap. 7 contiene `sec:eval:limitations`); "post-thesis" eliminado.
- **Cap. 7 (Regímenes):** referencias DSR → Cap. 1 §`sec:bg:dsr`; estudios de caso → Cap. 5; "Chapter ch:usecase" → Cap. 2; nombres de regímenes alineados.
- **Cap. 6 (LCHAI):** expansión única "Lung Cancer Histologic Analysis with AI" (también en Cap. 1 y glosario); nota explícita de que las capturas de pantalla documentan la interfaz y muestran los valores del checkpoint cargado en esa sesión (TP53 93.2 %, KRAS 3.3 %), distintos de los valores canónicos del Cap. 5 (0.951 / 0.965); 687 → 505 en el panel Admin y en la tabla de aristas; leyenda del grafo (aristas discontinuas = inferidas + DeepSearch).
- **Cap. 5 (Interpretabilidad):** EGFR 78/687 → 74/505 (n = 431/74); KEAP1 14.3 % → 18.2 % (×3); RBM10 5.4 %/37 → 6.9 %/35; el salto Δpat = +7.6 pp del caso KRAS se atribuye al modelo de concatenación PI-ABMIL (sin rama Choquet), no al término lepídico×sólido de FC-MIL (×4 pasajes); escala de I = +0.032 explicada por las masas ejecutadas (|m_jk| ≤ 0.040) y no por un regularizador L1 que no estaba activo; "LCHAI reviewed in Chapter ch:methodology" → Cap. 6; 8 referencias de capítulo reasignadas.
- **Cap. 4 (MIL):** ya corregido en la sesión anterior; además: TP53 38.0 % → 50.3 %, nota sobre Coudray KEAP1 (0.675 supera las tres condiciones), "thesis" residuales, referencias internas (`sec:meth:choquet_mil`, `sec:impl:choquet`, `sec:eval:mutation`).
- **Cap. 3 (FuzzyArcLoss):** "V2 92.31 vs V1 90.47" (V1 no se corrió en K-fold) → single-run V2 93.95 vs V1 92.41 (CE) / 91.98 (LS+Focal); celdas `&:` de la tabla de márgenes → `--`; 13 referencias `Chapter ch:evaluation/implementation/methodology` → secciones del propio capítulo; abstract del capítulo.
- **Cap. 2 (LUAD y datos):** tabla `tab:mutation_prevalence` y tabla unificada por gen pasadas a la cohorte de benchmark de 505 (con los recuentos del inventario de 687 como nota); STK11 deja de ser "Borderline" (13.3 %); 137 → 101 slides por fold; CV descrita como una slide por paciente; selección de modelo en el split de test señalada; 12 referencias de capítulo reasignadas (regímenes → Cap. 7, resultados → Cap. 4, futuro → Cap. 8).
- **Cap. 1 (Introducción):** taxonomía corregida (label-space mismatch = STK11; no morphological projection = KEAP1; collapse-to-prior = RBM10; TP53/EGFR régimen A; KRAS régimen C; antes asignaba KRAS a "no projection" y STK11/KEAP1/RBM10 a "mismatch"); "combined margins" (nunca ejecutados) eliminado; "18 losses (15 runs each)" → 18 en single-run + 5 × 15; ~20 GB → 38.6 GB float32; 687 → 505 en RQ5; mapa DSR → capítulos reescrito para la estructura del libro (8 capítulos, no 7 de la tesis); 20 referencias `ch:*` → `book:*`.
- **Apéndice A:** protocolo de checkpoints corregido (sin subset de validación, mejor epoch en el fold de test, sesgo cuantificado); 18×15 → 18 single-run + 5×15; lr 2e-4 → AdamW 1e-4 + coseno + BCE ponderada + clip; parámetros Choquet = masas de Möbius, regularizadores no activos; 687 → 505 donde se refiere al benchmark.
- **Glosario:** referencia LCHAI → Cap. 6.

## Tesis: cambios propagados

- 84 ediciones factuales idénticas (texto compartido) aplicadas con `propagate_thesis.py` (cap. 1–7, Apéndices B y C), más ediciones manuales:
  - Cap. 6: matriz de confusión N = 128 (texto, pie y tres observaciones); 687 → 505 en cabecera de resultados, pie de `fig:auroc_by_gene` y limitaciones; prevalencias residuales (5.4/11.4/14.3/38.0 → 6.9/14.7/18.2/50.3); nueva subsección "Control: the slide-level Choquet integral" (experimento de control del 9 oct 2026) insertada antes de §6.3.
  - Cap. 5: bloque "Training Configuration" + tabla `tab:hyper_abmil2` sustituidos por la versión ejecutada; sección `sec:impl:choquet` completa (módulo, medida, monotonía, tabla `tab:hyper_choquet2`) sustituida por la versión ejecutada del libro; bucle del benchmark con cohorte 505 (404/101); float16/20 GB → float32/38.6 GB; "TCGA-LUAD-687 cohort used for inference" → 505.
  - Cap. 4: encoder de dos capas → una capa + LayerNorm (ecuación `eq:tile_transform`, pie de figura, ruta de embeddings de FC-MIL); bloque de diseño de la medida difusa (desde `eq:interaction_reg` hasta "Interpretability by construction") sustituido por la versión que distingue especificación y ejecución; recuento 6 Shapley + 15 → masas de Möbius.
  - Cap. 2: taxonomía de mecanismos corregida; "combined margins" eliminado; rango de prevalencias 6.9–50.3 %.
  - Cap. 3: tablas de prevalencia (505) y por gen; LCHAI expandido de forma única.
  - Abstract (EN/FR/DE): "primero entre 18" → mejor macro-F1 media de los 5 del K-fold (segundo de 18 en single-run); 687/668 → 505 slides, una por paciente.
  - `references.bib`: añadido `ba2016layernorm`.

## Segunda pasada (19 dic 2026, tarde): refuerzo KRAS y re-auditoría capítulo por capítulo

Entregables recompilados: `SLIMA Thesis corrected ver 19 dec 2026.pdf` (304 pp.) y `SLIMA Thesis Book Springer version ver 19 dec 2026.pdf` (337 pp.); sin referencias indefinidas ni etiquetas duplicadas.

**Refuerzo pedido (evidencias independientes y convergentes para KRAS):**
- Libro cap. 7 (RQ3) y tesis cap. 6 (RQ3): párrafo nuevo que explica que (i) el índice de interacción `I_lep,sol = +0.032` es un parámetro de la medida difusa de FC-MIL (con el control slide-level como contraste: capacidades aditivas, `|I_jk| ≤ 0.010`, AUROC híbrido 0.576 vs 0.609) y (ii) la ablación por canal en TCGA-55-7815 (`Δpat = +7.6 pp`) procede de PI-ABMIL (concatenación, sin rama Choquet), por lo que ambas medidas se corroboran sin derivarse una de la otra.
- Libro cap. 8 y tesis cap. 7 (contribuciones): frase equivalente ("two independent and convergent measurements").
- Abstract EN/DE/FR: Régimen C reformulado sin la exclusividad "sólo un agregador Choquet lo recupera"; ahora cita la interacción aprendida por FC-MIL corroborada por la ablación de PI-ABMIL; "genuine inter-pattern predictive gain" → "señal inter-patrón aprendida, apoyada por dos medidas independientes". Resumen FR: regímenes renombrados y reordenados a A/B/C como en EN/DE (antes (i)/(ii)/(iii) con orden distinto). Abstract del cap. 7 del libro, misma corrección.

**Incongruencias encontradas y corregidas en la re-auditoría (ambos documentos salvo indicación):**
- Coste computacional del benchmark: "15–16 h en 6 GPUs" / "dominado por RBM10 (37 positivos, 5.4 %), 50 epochs completos" / "FC-MIL entrena en ~3 min vs ~8 min" (tesis cap. 5 y Apéndices B/C; Apéndice A del libro) → 18.5 h en 5 GPUs (TP53 y RBM10 compartieron GPU 0; log del orquestador 20:06→14:37), 137/150 corridas con parada temprana (las 25 de RBM10 incluidas), sin tiempos por condición.
- Parámetros de la medida difusa: todas las formulaciones "6 valores de Shapley + 15 índices de interacción" (abstracts EN/DE/FR, pies de figura de FC-MIL, cap. 4/5 libro, cap. 4/6 tesis, apéndices de hiperparámetros "42-parameter fuzzy measure") → 6 masas singleton + 15 masas por pares (Möbius), de las que se derivan Shapley e índices; el tensor 6×6 se describe como almacenamiento (21 parámetros efectivos).
- "+3.2 pp magnitude" aplicado a `I = +0.032` (libro cap. 4, tesis cap. 6) → se aclara que es una masa de la medida, no puntos porcentuales (coherente con el cap. 7).
- KRAS "SHAP 41 % pattern" (libro cap. 5, tesis cap. 4) → 44 % (56/44, como en el resto).
- RBM10 "n = 37 mutated slides" (7 pasajes) → n = 35; STK11 "9.9 %, 68 slides" (libro cap. 5, tesis cap. 6 ×2) → 13.3 %, 67.
- PI-ABMIL TP53 "0.717" (tabla de literatura de la tesis; "0.717–0.718" en cap. 6 tesis / cap. 7 libro) → 0.716 (0.716471 en `summary_table.csv`).
- Tabla K-fold de la tesis: desviaciones y CI igualados al log (2.05 [91.2, 93.4]; ArcFace 2.16 [91.0, 93.4]; V3 2.11 [90.6, 93.0]; Softmax 91.54 1.86 [90.5, 92.6]; SphereFace [88.6, 91.4]).
- Tesis cap. 6: matriz de confusión en la sección de limitaciones aún decía 21/21, 16/16, 12/19, 10/13 → 22/22, 17/17, 8/14 (0.57), 10/14 (0.71), 128 tiles.
- Tesis cap. 7: frase "interaction indices operate under L1 regularisation (λ_I = 0.01)" → versión ejecutada (sin regularizador; escala de las masas); "sample size N = 687" → N = 505 con selección de epoch en el fold de test.
- Tesis cap. 5 (resumen): "softmax-parameterised Shapley values, L1, soft monotonicity penalty" → módulo ejecutado (forma de Möbius, Choquet sobre tiles, regularizadores no activos, monotonía verificada a posteriori).
- Cohorte residual 687/668 donde se refería al benchmark: tabla de definición de tareas (|S| = 505 WSIs / 505 pacientes), tabla de escala de datos ("505 (668 in inventory)"), tabla de literatura de la tesis (687 → 505), pie de `tab:mutation_luad` de la tesis, "5-fold CV on 687 TCGA slides" (comparación con Saldanha), "p_g = n_+/N in the 687-slide cohort", nota al pie del cap. 1 (inventario vs benchmark), "229 patients to the 668 used" (ahora inventario, 505 en benchmark).
- Libro: 10 referencias de capítulo que apuntaban a alias de la estructura de la tesis (`ch:evaluation`, `ch:methodology`, `ch:discussion`, `ch:implementation`) pero cuya sección vive en otro capítulo del libro, redirigidas (`book:mil`, `book:interpretability`, `book:conclusions`, `book:fuzzyarcloss`); "this dissertation" → "this book".
- Abstract del cap. 3 del libro: "against the four strongest" → cuatro representantes de las familias de pérdida (ArcFace, SphereFace, Softmax, V3 SubCenters), que es el criterio de selección real.

**Comprobaciones automáticas sin hallazgos:** AUROC/AUPRC por gen y condición en texto vs `summary_table.csv`; valores `Δpat`; `P(mut)` de los casos; porcentajes SHAP; spreads 0.0057/0.0007; asignación gen→régimen (A: TP53/EGFR; B: STK11/KEAP1/RBM10; C: KRAS); siete RQ; 128/637 tiles; 38.6 GB; AdamW 1e-4; patience 15.

## Pendiente / notas

- Durante esta sesión el disco C: quedó sin espacio (0 MB libres; D: ~0.7 GB). Para poder seguir ejecutando se borraron cinco trazas temporales del cliente de Escritorio Remoto (`%TEMP%\DiagOutputDir\RdClientAutoTrace\*.etl`, 7 MB cada una, del 18 dic) y la carpeta de scripts temporales `%TEMP%\thesis_audit`; los scripts auxiliares están ahora en `D:\tmp_thesis_audit\` (fuera del repositorio). El espacio liberado se consumió de inmediato: un disco virtual WSL (`%LOCALAPPDATA%\wsl\{22e69d0f-...}\ext4.vhdx`, 5.8 GB, escrito a las 14:15) sigue creciendo y `%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx` ocupa 263 GB (sin escrituras desde junio). Conviene compactar o purgar Docker/WSL antes de la próxima compilación.

- Las capturas de pantalla del Cap. 6 (libro) y Cap. 5 (tesis) muestran valores de una sesión anterior de LCHAI v2.0 (TP53 93.2 %, KRAS 3.3 %); se documenta explícitamente en el texto en lugar de regenerarlas. Si se desea coherencia visual total hay que volver a capturar el Analysis tab con el checkpoint actual.
- Los scripts auxiliares de esta auditoría están en `%TEMP%\thesis_audit\` (fuera del repositorio).
