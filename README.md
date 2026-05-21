# TP53 Bioinformatics Pipeline

A Python-based bioinformatics pipeline developed during the Bversity internship to analyze the TP53 tumor suppressor gene using sequence analysis, ORF detection, GC content analysis, and PubMed literature interpretation using BioPython.

---

# Objective

To build an end-to-end bioinformatics workflow that processes TP53 gene sequence data and extracts meaningful biological insights including:

- GC content analysis
- Sliding window GC profiling
- ORF (Open Reading Frame) detection
- Sequence annotation
- PubMed literature extraction
- Biological interpretation of TP53-related cancer studies

---

# Project Workflow

1. Download TP53 FASTA sequence from NCBI
2. Analyze overall GC content
3. Perform sliding window GC analysis
4. Detect Open Reading Frames (ORFs)
5. Visualize GC distribution using plots
6. Retrieve TP53-related PubMed abstracts
7. Interpret biological significance of findings

---

# Tools & Technologies Used

- Python 3.x
- BioPython
- Matplotlib
- NCBI Entrez API
- PubMed Database
- VS Code

---

# Repository Structure

```bash
TP53-Bioinformatics-Pipeline/
│
├── data/
│   └── tp53.fasta
│
├── scripts/
│   ├── gc_content_analysis.py
│   ├── gc_window_analysis.py
│   ├── orf_detection.py
│   └── pubmed_tp53_analysis.py
│
├── results/
│   ├── gc_plot.png
│   ├── orf_results.txt
│   ├── tp53_report.txt
│   └── pubmed_summary.txt
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

# Methods

## 1. TP53 Sequence Retrieval

The TP53 gene FASTA sequence was downloaded from the NCBI database using accession ID:

```text
NM_000546
```

The sequence was parsed using BioPython's SeqIO module.

---

## 2. GC Content Analysis

Overall GC content of the TP53 gene was calculated using BioPython sequence utilities.

A sliding window approach was also implemented to identify local GC-rich regions across the sequence.

---

## 3. ORF Detection

Open Reading Frames (ORFs) were identified by scanning the sequence for:

- Start codons (ATG)
- Stop codons (TAA, TAG, TGA)

The longest ORFs were extracted and analyzed for potential coding significance.

---

## 4. PubMed Literature Analysis

PubMed abstracts related to TP53 mutations and cancer studies were retrieved using the Entrez API.

The abstracts were summarized and interpreted to understand the biological relevance of TP53 mutations.

---

# How to Run

## Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/TP53-Bioinformatics-Pipeline.git
cd TP53-Bioinformatics-Pipeline
```

## Step 2: Install Dependencies

```bash
pip install biopython matplotlib pandas
```

## Step 3: Run GC Content Analysis

```bash
python scripts/gc_content_analysis.py
```

## Step 4: Run Sliding Window GC Analysis

```bash
python scripts/gc_window_analysis.py
```

## Step 5: Run ORF Detection

```bash
python scripts/orf_detection.py
```

## Step 6: Run PubMed Literature Analysis

```bash
python scripts/pubmed_tp53_analysis.py
```

---

# Results

## TP53 Sequence Statistics

- Total Sequence Length: 2512 bp
- Overall GC Content: 53.38%
- ORFs Identified: 19
- Longest ORF Length: 1179 bp

---

## Key Findings

- Multiple ORFs were detected within the TP53 sequence.
- High GC-content regions overlapped with major coding regions.
- The longest ORF likely corresponds to the primary protein-coding region.
- PubMed literature analysis linked TP53 mutations with cancer progression and lung adenocarcinoma.

---

# Biological Interpretation

The TP53 gene demonstrated relatively high GC content, suggesting genomic stability and strong coding potential. ORF analysis revealed several potential coding regions, with the largest ORF likely representing the biologically functional protein-coding segment.

Literature analysis from PubMed showed strong associations between TP53 mutations and multiple cancer types, especially lung adenocarcinoma. These findings support the critical role of TP53 as a tumor suppressor gene.

---

# Sample Output

```text
=== TP53 Region Annotation ===

Total Sequence Length: 2512 bp
Overall GC Content: 53.38%

ORFs Found: 19
ORF 1: Position 142 --> 1321 | Length: 1179 bp
```

---

# Future Improvements

- Add codon usage bias analysis
- Integrate mutation visualization
- Add protein structure prediction
- Expand pipeline for multiple genes
- Create automated report generation

---

# Internship Details

Developed as part of the Bioinformatics Internship at Bversity.

---

# Author

Deekshitha Pasham

---

# License

This project is intended for educational and research purposes.
