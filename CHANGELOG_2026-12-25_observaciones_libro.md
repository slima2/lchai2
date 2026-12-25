# CHANGELOG 2026-12-25 — Observaciones al Springer Thesis Book (solo `rev_11 copy/BOOK_Springer`)

Alcance: únicamente los `.tex` de `SLIMA_Thesis_Research_ver_2026_rev_11 copy/BOOK_Springer/`
(copiados desde `rev_11/BOOK_Springer` el 2026-12-25 antes de editar). No se tocó ningún otro
LaTeX (ni `rev_11/`, ni `chapters/` de la tesis, ni `LCHAI v2/thesis_edits`). Ningún número de
resultado cambió. Publicado en el repositorio nuevo `slima2/lchai2`.

## 1. Fórmula de FuzzyArcLoss V1 con τ (ch03, §3.3.2)
- Antes: `μ^V1 = |cos θ|` y prosa "cuando cos θ ≈ 0 el margen desaparece" (incorrecto, era la lógica
  de V2 invertida).
- Ahora, como en el artículo publicado (Lima et al., ESWA 2025, eq. de membresía) y en el código
  `FuzzyArcMarginProductV1`: `μ^V1 = |cos θ| si |cos θ| ≥ τ; 1 en otro caso`, con
  `L = −log e^{s cos(θ_y + m·μ)} / (e^{s cos(θ_y + m·μ)} + Σ e^{s cos θ_k})`.
  Prosa reescrita (muestras confiables → margen relajado; inciertas → margen completo), coherente
  con el párrafo "Inversion relative to FuzzyArcLoss V1" de §3.4.3. Título de la subsección:
  "Thresholded Linear Membership". Entradas de tabla (#9) ahora dicen "linear μ above τ (Eq. 3.9)".

## 2. Marcas tipográficas de IA
- Verificado: en los `.tex` compilados no quedan rayas `---`, `—`, flechas `→/⇒`, `✓/✗` ni `•` en
  prosa; sólo aparecen en comentarios `%` y en `_removed_from_thesis/` (no compilado). Las flechas
  `\to` restantes son notación matemática (dominios de funciones y dimensiones de capas). Sin cambios.

## 3. Logo de Springer en la portada
- `svmono.cls` imprime la palabra "Springer"; `preamble_book.tex` ahora parchea `\@maketitle`
  (etoolbox) para insertar `frontmatter/springer_logo.pdf` (logo clásico con el caballo, 38 mm),
  con fallback al texto si el archivo no existe. Logo descargado de worldvectorlogo.com y
  convertido SVG→PDF (svglib) y recortado (PyMuPDF). Producción de Springer sustituirá la portada.

## 4, 7, 8. Nota al pie 1 del cap. 1 y relación 687 / 668 / 505
- La nota decía que el benchmark usa "los 505 pacientes con exactamente una lámina diagnóstica y
  registro de secuenciación" y que "~557 es el conteo del artículo original de TCGA"; ambas cosas
  eran imprecisas. Verificado contra `Thesis/data/cohort/labels.csv` y `luad_slide_ids_available.txt`:
  - Inventario: 687 láminas / 668 pacientes (19 con más de una lámina); 52 casos LUAD del GDC sin
    lámina descargable. El artículo original (Nature 2014) perfiló 230 tumores; el proyecto en el
    GDC ha crecido desde entonces (respuesta a "has it expanded?": sí).
  - Benchmark: 505 láminas = 505 pacientes. Los 182 excluidos = 168 láminas de 163 pacientes ausentes
    del MAF del GDC (no secuenciados; vector de etiquetas todo-cero ≠ wild-type) + 14 láminas
    adicionales de pacientes ya representados (una lámina por paciente).
  - Nota: `provenance/README.md` decía 170 + 12; el recuento directo sobre los archivos da 168 + 14.
- Cambios: nota al pie 1 (ch01) reescrita; ch02 §2.5.1 párrafo de derivación del cohorte reescrito
  con los dos filtros; ch02 "Missing MAF entries" corregido (antes decía que se excluyeron las
  láminas sin MAF y que las 687 tenían etiqueta válida, contradicción); frase añadida tras la
  matriz 687×6 indicando que la sub-matriz 505×6 es la de los modelos.

## 5. LUAD-only y AUROC (ch02, §"The LUAD-Only Decision")
- Párrafo nuevo "What the restriction does, and does not, do to AUROC": AUROC = P[s(x+) > s(x−)],
  invariante a la prevalencia pero sensible a la composición de los negativos; con una fracción w
  de negativos LUSC, AUROC_pooled = (1−w)·AUROC_within-LUAD + w·AUROC_LUAD-mut vs LUSC, y el
  segundo término ≈ 1 para EGFR/KRAS/STK11/RBM10 (morfología escamosa vs glandular). Un diseño
  mixto habría inflado el AUROC mecánicamente sin ganar discriminación intra-LUAD; no es ilegítimo
  (responde otra pregunta, triaje NSCLC) pero no es comparable con Coudray/Tomita. Los valores
  LUAD-only son una cota inferior conservadora; las comparaciones entre condiciones (RQ2/RQ3) no se
  ven afectadas. Sin cambios numéricos.

## 6. Regímenes A/B/C consistentes
- Verificado en todo el libro: A = encoder saturation (TP53, EGFR); B = out-of-ontology con tres
  sub-mecanismos label-space mismatch (STK11), no morphological projection (KEAP1), collapse-to-prior
  (RBM10); C = cross-term in label space (KRAS). Mismo mapeo en ch01, ch02, ch04, ch05, ch07, ch08,
  intros y prefacio.
- Para que "regime" quede reservado a esa taxonomía:
  - ch03: los "high-/low-confidence membership regimes" de FuzzyArcLoss pasan a "membership bands"
    (27 ocurrencias); "training/histopathology regime" → "setting". Glosario igual.
  - ch07: "collapse-to-prior null regime" → "collapse-to-prior sub-mechanism of Regime B";
    "Outside that regime ... (TP53, EGFR) ... (STK11, KEAP1, RBM10)" ahora nombra Regime C/A/B;
    "three data regimes"/"public-data regime" → "data-scale bands"/"public-data band";
    "labelling/calibration regime" → "protocol"; "low-prevalence/rare-positive regime" → "setting".
  - ch08: "'cross-term in label space' regime" → "Regime C (...)"; "'no morphological projection'
    regime" → "sub-mechanism of Regime B"; "low-prevalence regime" → "setting".
  - ch01 (contribución v): los tres modos de fallo se identifican explícitamente como
    sub-mecanismos de Regime B, con TP53/EGFR en A y KRAS en C.

## Compilación
- `book.pdf`: 339 páginas (337 antes; +2 por la nota al pie y el párrafo AUROC), 0 referencias o
  citas indefinidas, 0 etiquetas duplicadas. Portada con logo verificada visualmente.
