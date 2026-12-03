# genome_map

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24769503.svg)](https://doi.org/10.5281/zenodo.24769503)

Proksee/CGView-style circular genome maps from a Prokka or Bakta GenBank file, in one command.

```bash
genome_map sample.gbk -t "Strain X" -o sample_map.svg
```

Rings, from outside to inside:

| Ring | Content |
|---|---|
| 1 | Contigs (alternating grey blocks) |
| 2 | Forward-strand CDS, tRNA, tmRNA, rRNA |
| 3 | Reverse-strand CDS, tRNA, tmRNA, rRNA |
| 4 | GC skew, (G−C)/(G+C): green positive, purple negative |
| 5 | GC content, deviation from the genome average (black) |
| 6 | Scale (kbp / Mbp) |

A legend sits in the top-right corner and the title sits below the map.

## Installation

Requires Python ≥ 3.8 with Biopython, Matplotlib and NumPy.

```bash
git clone https://github.com/CTSINGH/genome_map.git
cd genome_map
pip install -r requirements.txt      # or: conda install -c conda-forge biopython matplotlib numpy
chmod +x genome_map
cp genome_map ~/bin/                 # or anywhere on your PATH
```

## Usage

```bash
genome_map sample.gbk                          # writes sample_map.png next to the input
genome_map sample.gbk -t "Strain X" -o map.svg # output format from extension: .png .svg .pdf
genome_map results/*/prokka/*.gbk              # one map per GenBank file
```

| Option | Default | Description |
|---|---|---|
| `-o, --out` | `<input>_map.png` | Output file (single input only) |
| `-t, --title` | input file name | Title shown under the map |
| `-w, --window` | genome length / 500 | GC content / skew window size (bp) |
| `-s, --step` | window / 5 | GC content / skew step size (bp) |
| `--dpi` | 300 | Resolution for raster output |

### Input

A GenBank file containing both features and sequence (`ORIGIN`), for example `prokka/<prefix>.gbk` or `bakta/<prefix>.gbff`. Multi-record files (draft assemblies) are concatenated in file order.

Prokka sometimes writes `LOCUS` lines where long SPAdes contig names run into the sequence length, which Biopython cannot parse. `genome_map` repairs these in memory; the input file is never modified.

## Notes for draft assemblies

Contigs are joined in the order and orientation they appear in the GenBank file. For draft genomes this order is arbitrary, so:

- the scale shows coordinates along the concatenated contigs, not true chromosomal positions;
- the GC skew pattern should **not** be used to infer the replication origin or terminus.

Ordering contigs against a closed reference first (for example with [RagTag](https://github.com/malonge/RagTag)) gives a more meaningful skew profile.

## Citation

If you use `genome_map` in a publication, please cite:

> Chingtham TS, Khan MR (2026). *genome_map: Proksee/CGView-style circular genome maps from GenBank files* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24769504

The DOI above refers to v1.0.0. To refer to the latest version, use https://doi.org/10.5281/zenodo.24769503. GitHub's **"Cite this repository"** button (from [CITATION.cff](CITATION.cff)) gives the same citation in APA and BibTeX.

Please also cite the underlying tools:

- Cock PJA *et al.* (2009) Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics* 25(11):1422–1423.
- Hunter JD (2007) Matplotlib: a 2D graphics environment. *Computing in Science & Engineering* 9(3):90–95.
- Your annotation tool, e.g. Seemann T (2014) Prokka: rapid prokaryotic genome annotation. *Bioinformatics* 30(14):2068–2069.

The map layout follows CGView/Proksee (Grant JR *et al.* (2023) *Nucleic Acids Res* 51(W1):W484–W492); `genome_map` is an independent reimplementation and does not use CGView code.

## License

MIT, see [LICENSE](LICENSE).
