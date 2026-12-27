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
