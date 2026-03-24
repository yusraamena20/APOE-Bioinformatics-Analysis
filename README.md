# APOE Bioinformatics Analysis

A multi-tool genomic analysis of the **APOE (Apolipoprotein E) gene**, one of the most clinically significant genes in human disease, particularly its role in Alzheimer's disease risk and lipid metabolism. This project integrates sequence analysis, variant databases, and protein interaction networks to build a comprehensive picture of APOE biology.

## 🧬 Background

The APOE gene encodes apolipoprotein E, a protein central to lipid transport and clearance in the brain and bloodstream. Three major isoforms exist — **ε2, ε3, and ε4** — with APOE ε4 being the strongest known genetic risk factor for late-onset Alzheimer's disease. Understanding the gene's sequence, known variants, and protein interaction network has direct relevance to neurodegeneration research and precision medicine.

## 🔧 Tools & Methods

| Tool | Purpose |
|---|---|
| NCBI / FASTA | Retrieved the canonical APOE coding sequence |
| NCBI BLAST | Identified sequence homologs across species; assessed evolutionary conservation |
| ClinVar | Catalogued clinically significant variants (pathogenic, VUS, benign) |
| Cytoscape | Built and visualized the APOE protein-protein interaction network |
| HTML / Twine | Created an interactive genomic analysis walkthrough |

## 📊 Key Findings

- **Sequence conservation:** BLAST analysis revealed high conservation of APOE across mammalian species, particularly in the receptor-binding and lipid-binding domains, underscoring the gene's essential function
- **Clinically significant variants:** ClinVar analysis identified variants associated with altered Alzheimer's risk, hyperlipoproteinemia, and cardiovascular disease — with the rs429358 and rs7412 SNPs defining the ε2/ε3/ε4 isoforms
- **Protein interaction network:** Cytoscape network analysis revealed APOE's extensive interactions with lipid receptors (LDLR, LRP1), apolipoproteins (APOC1, APOC2), and Alzheimer's-associated proteins (APP, PSEN1), highlighting its central hub role in lipid metabolism and neurological pathways

## 🌐 Interactive Analysis

This project includes an interactive HTML walkthrough (built with Twine) that guides users through the bioinformatics workflow step by step — from sequence retrieval to network interpretation.

👉 [View the interactive analysis](https://yusraamena20.github.io/APOE-Bioinformatics-Analysis/)

## 📁 Repository Structure

```
APOE-Bioinformatics-Analysis/
├── index.html          # Interactive Twine-based analysis walkthrough
├── images/             # Screenshots of BLAST results, ClinVar variants, Cytoscape network
└── README.md
```

## 🔗 Data Sources

- [NCBI Gene: APOE](https://www.ncbi.nlm.nih.gov/gene/348)
- [ClinVar: APOE variants](https://www.ncbi.nlm.nih.gov/clinvar/?term=APOE)
- [STRING: APOE interaction network](https://string-db.org/)

## 👩‍🔬 Author

**Yusra Amena** — Biological Sciences (Genetics & Cell Biology), SIUE  
[LinkedIn](https://www.linkedin.com/in/yusra-amena-a6a991248/) · [GitHub](https://github.com/yusraamena20)
