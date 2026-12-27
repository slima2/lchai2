# Auditoría integral del libro (26–27 dic 2026)

Revisión completa del libro Springer (`BOOK_Springer`) por inconsistencias, incompletitudes, incoherencias y duplicidades, verificada contra los registros reales de entrenamiento de la DGX (`oncology-xai/Thesis/logs`) y, para la descripción del sistema, contra el código de LCHAI (`oncology-xai/apps`).

## Sin cambio de conclusiones
Veredictos de RQ1–RQ7 idénticos a la tesis (RQ2(i) parcialmente cumplida; el resto cumplidas). Hipótesis central: parcialmente apoyada (condicional por gen y por agregador). Mismos rankings, AUROC y regímenes A/B/C.

## Correcciones según los registros de la DGX
- Clasificador de patrones: lote 8 por GPU (6×H100, DataParallel), LR backbone 8,43e-5, cabeza ×7,02, warmup 6, dos etapas congeladas; espacio Optuna s∈[15,55], m∈[0.1,0.8], τ∈[0.15,0.85] + hiperparámetros de entrenamiento.
- Recuentos de entrenamiento ejecutados (split 80/20, 509/128): micropapilar 46, cribiforme 38, papilar 100, lepídico 70, sólido 89, acinar 166.
- Suavizado de etiquetas: 1−ε / ε/(K−1).
- PI-ABMIL 0,657 frente a B2 0,658 (estadísticamente indistinguibles).
- Operador de FC-MIL descrito como de tipo Choquet.
- Semillas 42, 123, 2026 (K-fold); 42 (benchmark de mutaciones, 5 folds 404/101 sobre 505 láminas, una GPU por gen).

## Atribución corregida
Los Δpat por lámina (+7,6 pp KRAS, −44,7 pp KEAP1, −5,5 pp STK11) son ablaciones de PI-ABMIL (Combined frente a B2), no de la rama Choquet de FC-MIL. La interacción lepídico×sólido de FC-MIL es evidencia independiente y convergente.

## Sistema LCHAI (según código)
EGFR [NEG] en la captura del grafo; 36 aristas curadas en seis tipos de relación; capa 2 y reglas de DeepSearch reescritas; umbrales de etiquetas difusas verificados.

## Figuras regeneradas
Cap. 1 (resumen visual, pipeline, salidas LCHAI), cap. 3 (pérdida combinada, frontera frente a tamaño, F1 por clase), cap. 5 (siete figuras), cap. 6 (arquitectura del grafo, flujo de consulta, entrenamiento delta), cap. 8 (mapa contribución–evidencia).

## Duplicidades
Deduplicación moderada en todos los capítulos (ecuaciones, auditoría del pipeline, descripciones de cohorte, bloques de limitaciones, figuras repetidas), sustituidas por referencias cruzadas. Glosario reordenado y completado.

Compilación: 330 páginas, 0 errores, 0 referencias indefinidas, 0 cajas sobrellenas.

## Verificación AUPRC contra la DGX (summary_table.csv / fold_statistics_auprc)

- Figuras auprc_by_gene.png y auroc_auprc_prevalence.png: los valores estaban fijados a mano en los scripts y no coincidían con la DGX (p. ej. TP53-B2 0,64 frente a 0,695). Regeneradas leyendo summary_table.csv (script _tools/fig_fix/fig_auprc_from_logs.py). Libro y tesis.
- Cap. 4 (tesis cap. 6) y cap. 7: la frase "el ranking se preserva bajo AUPRC" se precisó. El líder por AUPRC cambia en TP53, STK11 y RBM10, pero ninguna diferencia entre condiciones profundas es significativa (p < 0,05). Las conclusiones no cambian.
- Cifras del texto (TP53 ≈0,70; RBM10 ≈0,18; EGFR ≈0,36; STK11 ≈0,31) verificadas: correctas.
- Revisión de coherencia posterior: "cuatro condiciones profundas" se reemplazó por "cuatro condiciones basadas en embeddings (B2, PI-ABMIL, A y FC-MIL)", porque el libro define cinco condiciones profundas (incluye B3) y la prueba de la DGX (fold_statistics.py) compara solo esas cuatro. Cap. 7 §RQ5: "unaffected" pasó a "not contradicted by AUPRC". Resto de menciones de AUPRC (caps. 1, 2, 5, 6, 8, apéndices A y B, figuras del cap. 5) verificadas sin cambios.

## Libro frente al paper enviado a Scientific Reports (paper1-medical)

- Causa principal de la diferencia de AUROC: el libro elige la mejor época sobre el fold de prueba (registros de la DGX: val=101 = fold de prueba, "Best AUROC"), con una semilla y media por fold. El paper usa una partición interna para early stopping, cinco semillas, AUROC agrupado out-of-fold y 444 pacientes tumorales.
- Decisión del autor: mantener números y conclusiones del libro y declarar que son cotas superiores, remitiendo al estudio complementario (nueva entrada bib limareina2026translatability).
- Editados: cap. 4 (introducción de resultados y comparación con la literatura), cap. 7 (resumen de RQ5, limitaciones del diseño de evaluación y veredicto de RQ5), cap. 8 (síntesis, prioridades y trabajo futuro "Inner-validation model selection"). No se mencionan las secciones de tejido normal. Libro: 332 páginas.
- Corrección posterior (decisión del autor): el paper está en revisión doble ciega y puede cambiar, así que NO se cita ni se usan sus cifras. Eliminada la entrada bib. Se conserva solo la advertencia de cota superior basada en el sesgo medido por el propio libro (+0.02 a +0.11): caps. 4, 7 (RQ5: un sesgo de +0.11 dejaría TP53 y EGFR bajo ambos estudios de referencia; los veredictos Conclusive superan 0.70 por como mucho 0.018) y 8. Trabajo futuro de "inner-validation re-run" vuelve a figurar como planificado. Libro: 328 páginas.
- Revisión de coherencia de la advertencia de cota superior: matiz 'upper-bound comparison' añadido en la nota de la tabla de literatura y en el cierre de la comparación con Saldanha (cap. 4), en la leyenda de la figura interpretabilidad frente a escala de datos y en la hipótesis central, parte (a) (cap. 7), y en la tabla de veredictos RQ5 y el veredicto de la hipótesis (cap. 8).
