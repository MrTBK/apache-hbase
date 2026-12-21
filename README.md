# Apache HBase academic research report (P19)

Academic research report in French on Apache HBase for the Big Data course (Licence 3 Business Intelligence, ESEN, Université de la Manouba, 2026-2027). The repository contains the modular LaTeX sources, 8 TikZ architecture and storage diagrams, 51 verified primary and peer-reviewed references, a source audit document, and the compiled PDF (`rapport_P19_HBase.pdf`).

## Repository layout

```text
.
├── main.tex                   # Master LaTeX document (XeLaTeX / Tectonic + BibLaTeX APA)
├── references.bib             # 51 primary and peer-reviewed references
├── rapport_P19_HBase.pdf      # Compiled 39-page report PDF
├── synthesis_audit.md         # Source verification and synthesis notes
├── chapters/                  # 16 chapters in French
│   ├── introduction.tex       # Ch. 1: Big Data fundamentals (5 Vs, CAP, PACELC)
│   ├── overview.tex           # Ch. 2: Apache HBase overview
│   ├── history.tex            # Ch. 3: History and evolution (2006-2026)
│   ├── architecture.tex       # Ch. 4: HMaster, RegionServers, ZooKeeper, HDFS
│   ├── data_model.tex         # Ch. 5: Sparse multidimensional sorted map
│   ├── storage.tex            # Ch. 6: WAL, MemStore, Accordion, HFile v2/v3, MOB
│   ├── installation.tex       # Ch. 7: Installation, OS prerequisites, sizing
│   ├── operations.tex         # Ch. 8: HBase Shell, CRUD, server filters
│   ├── ecosystem.tex          # Ch. 9: Phoenix, Hive, Spark, Kafka integration
│   ├── performance.tex        # Ch. 10: Caching, Bloom filters, region splits
│   ├── security.tex           # Ch. 11: Kerberos, ACLs, TLS, replication
│   ├── applications.tex       # Ch. 12: Production deployments
│   ├── comparison.tex         # Ch. 13: Cassandra, MongoDB, PostgreSQL, YCSB
│   ├── case_study.tex         # Ch. 14: Conceptual IoT time-series architecture
│   ├── analysis.tex           # Ch. 15: Strengths and limitations
│   └── conclusion.tex         # Ch. 16: Conclusion
├── appendices/
│   └── technical_appendices.tex  # XML config reference, Shell sheet, source matrix
├── figures/                   # 8 vector TikZ diagrams
│   ├── hbase_architecture.tex
│   ├── distributed_storage_example.tex
│   ├── hbase_data_model.tex
│   ├── relational_vs_hbase.tex
│   ├── write_path.tex
│   ├── read_path.tex
│   ├── hbase_ecosystem.tex
│   └── case_study_arch.tex
├── LICENSE
└── README.md
```

## Compilation

The document uses `fontspec`, `babel` (French), `tikz`, `listings`, and `biblatex` with APA style (`backend=biber`). It requires XeLaTeX or LuaLaTeX (or Tectonic 0.15.0+) and Biber.

### TeX Live (XeLaTeX + Biber)

```bash
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
mv main.pdf rapport_P19_HBase.pdf
```

### Tectonic

```bash
TEXMF="<path_to_texmf_with_biblatex_and_biblatex_apa>"
tectonic -Z search-path="$TEXMF/tex/latex/biblatex" \
         -Z search-path="$TEXMF/tex/latex/biblatex/bbx" \
         -Z search-path="$TEXMF/tex/latex/biblatex/cbx" \
         -Z search-path="$TEXMF/tex/latex/biblatex/lbx" \
         -Z search-path="$TEXMF/tex/latex/biblatex-apa" \
         main.tex
mv main.pdf rapport_P19_HBase.pdf
```

Tectonic 0.15.0 bundles `biblatex` 3.17 (BCF 3.8), while `biber` 2.24 expects `biblatex` 3.21+ (BCF 3.11). Passing a CTAN `biblatex` 3.23 and `biblatex-apa` 9.21 search path resolves the BCF mismatch; `main.tex` defines `\IfDocumentMetadataT` and `\IfDocumentMetadataF` fallbacks for Tectonic compatibility.

## Scope and limitations

All report prose, TikZ figures, and appendices are written in French. As documented in [synthesis_audit.md](synthesis_audit.md), the report synthesizes verified primary documentation and peer-reviewed literature and presents a conceptual IoT design in Chapter 14 without live HBase cluster benchmarks.

## License

This project is licensed under the [MIT License](LICENSE).
