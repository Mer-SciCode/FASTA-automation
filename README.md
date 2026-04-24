# FASTA-automation
Python pipeline to retrieve promoter sequences from Ensembl REST API and perform motif discovery using MEME Suite.

#  Promoter Extraction & Motif Discovery Pipeline

This project is a Python-based bioinformatics pipeline developed as part of the **EGCompBio Bioinformatics Diploma**. It automates the retrieval of promoter sequences for a list of human genes and performs motif discovery using MEME Suite.

The pipeline utilizes the Ensembl REST API to obtain gene coordinates and extract upstream regulatory regions from the GRCh38 human genome assembly.


##  Project Context

* Developed during: **EGCompBio Bioinformatics Diploma**
* Purpose: Apply computational biology concepts to real-world genomic data analysis
* Focus: Sequence retrieval, promoter analysis, and motif discovery


##  Features

* Retrieve gene information using Ensembl REST API
* Extract 1000 bp upstream promoter regions
* Automatically handle strand orientation
* Generate a combined FASTA file for multiple genes
* Perform motif discovery using MEME Suite


## Technologies Used

* Python
* Biopython
* Requests
* Ensembl REST API
* MEME Suite


##  Workflow

1. Input a list of gene symbols
2. Fetch gene coordinates from Ensembl
3. Define promoter regions (1000 bp upstream)
4. Adjust sequences based on strand direction
5. Retrieve DNA sequences
6. Save all sequences into a single FASTA file
7. Run MEME to identify conserved motifs


##  How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash
pip install biopython requests
```

### 3. Run the script

```bash
python fasta_to_meme.py
```

---

##  Running MEME

After generating the FASTA file, run:

```bash
meme all_promoters_1000bp.fasta \
-dna -oc output \
-mod zoops -nmotifs 3 \
-minw 6 -maxw 50 \
-revcomp
```


##  Output

* `all_promoters_1000bp.fasta` → Combined promoter sequences
* `output/` → MEME results (motifs, sequence logos, statistics)


##  Notes

* Requires internet connection (Ensembl API access)
* Gene symbols must be valid in Ensembl database
* Uses human genome assembly (GRCh38)
* MEME Suite must be installed separately


##  Future Improvements

* Add motif visualization and reporting
* Extend support for multiple species
* Integrate downstream functional enrichment analysis
* Incorporate machine learning for motif classification


##  Author

Merna Amr
Biotechnology Graduate | Bioinformatics & Data Science Enthusiast
