<!--
By Efrain Zarazua-Arvizu
-->

<h1 align="center">Hi, I'm Efrain Zarazua-Arvizu, PhD 👋</h1>

<p align="center">
  <strong>PhD cell and molecular biologist · Bioprocess and Bio-AI</strong><br>
  10+ years of biotech R&amp;D, now combining wet-lab expertise with Python and PyTorch modelling
</p>

<p align="center">
  <a href="https://github.com/Efrazar">
    <img src="https://img.shields.io/badge/GitHub-Efrazar-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
  <a href="https://www.linkedin.com/in/efrain-zarazua-arvizu/">
    <img src="https://img.shields.io/badge/LinkedIn-Efrain%20Zarazua--Arvizu-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://orcid.org/0000-0001-6247-6117">
    <img src="https://img.shields.io/badge/ORCID-0000--0001--6247--6117-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID">
  </a>
  <a href="mailto:ezarazuaarvizu@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

## About Me

I am an R&D scientist with a PhD in Cell and Molecular Biology from the University of Edinburgh and more than ten years of experience in genetic engineering, synthetic biology and bioprocess development. In the lab I engineer mammalian (HEK293, CHO) and bacterial expression systems and use Design of Experiments to optimize them.

On GitHub I build the computational side: experimental design, mechanistic and machine learning models of bioprocesses, sequencing workflows, and deep learning in PyTorch. I am looking for roles where molecular biology and AI/ML work together to speed up biotech R&D.

---

## Featured Projects

| Project | What it does | Highlights | Tech |
|---|---|---|---|
| [In Silico Bioprocess Optimization](https://github.com/Efrazar/in-silico-bioprocess-optimization) | Compares DoE, mechanistic ODE models and machine learning for optimizing a simulated mAb cell-culture process | A 15-run Box-Behnken design reaches 99.8% of the achievable titer. A physics-informed neural network recovers kinetic rates within 5%. A hybrid grey-box model with Bayesian optimization reaches 97.5% of the true maximum. | Python, statsmodels, SciPy, scikit-optimize, PyTorch |
| [Find the Right Patients (Hackathon)](https://github.com/Efrazar/Hackathon_Events/tree/main/2026-11_DNA-Forge-AIxBio-Hackathon/find-the-right-patients) | DNA Forge AI x Bio Hackathon, Biobase challenge: finds trial-eligible patients in pathology reports and matches tissue slides using image embeddings | Official scores: patient search F1 1.000 over 30 criteria, organ identification 89.6%, similar-slide precision at 10 of 0.887. Explainable filters that handle negation, units and staging, plus a fix for lab-style bias. | Python, scikit-learn, Streamlit, pathology foundation-model embeddings |
| [Pathology Report and Slide Search](https://github.com/Efrazar/Pathology-report-slide-search-tool) · [**Live demo**](https://efrazar-pathology-classifier.streamlit.app) | My hackathon module rebuilt on public data only: a criteria engine for 2,408 real, OCR'd TCGA pathology reports, and tile search with an open pathology foundation model | Precision of 94–97% against curated NCI GDC labels on 5 trial criteria (the original parser found fields in only 2% of real reports). Frozen H-optimus-0 reaches 97.6% organ accuracy on PanNuke. A hospital-bias study shows the model recognises which hospital a slide came from (89% of patients, chance 17%), even on a single scanner and after stain normalisation. | Python, regex, scikit-learn, PyTorch, timm, OpenSlide, Streamlit, Docker |
| [Metagenomic Analysis: Hunting MicroMonsters](https://github.com/Efrazar/Metagenomic-Analysis-of-HuntingMicromonsters) | Oxford Nanopore shotgun metagenomics workflow for eDNA from Scottish lochs, collected on the [*Hunting MicroMonsters*](https://hmicromonsters.wordpress.com/) expedition | Basecalling, read QC, filtering and Kraken2 classification with reusable batch scripts. Taxonomic results in progress. | Bash, Guppy, NanoPlot, Filtlong, Kraken2, Bracken |
| [Bio-AI Foundations](https://github.com/Efrazar/Bio-AI-foundations) | Deep learning implemented from scratch while working through *Inside Deep Learning* | Fully connected networks, CNNs, RNNs, autoencoders, GANs, attention and sequence-to-sequence models, trained on a local eGPU setup | PyTorch, Python |
| [COSTAR Prompting Helper](https://github.com/Efrazar/Prompting_helper_COSTAR) | Desktop app for writing structured AI prompts with the COSTAR framework and keeping a searchable prompt library | Packaged for Windows, macOS and Linux, with unit tests | Python, PySide6, SQLAlchemy, SQLite, pytest |

---

## Technical Toolkit

**Biology and biotechnology:** mammalian cell line engineering (HEK293, CHO), bacterial strain engineering, plasmid design, bioprocess development, ddPCR assay development, flow cytometry, protein analytics (CE-SDS, HPLC)

**Experimental design and statistics:** Design of Experiments (Box-Behnken, factorial, central composite), response surface methodology, constrained optimization

**Sequencing and bioinformatics:** Oxford Nanopore workflows, read QC and filtering, amplicon analysis (minimap2, CRISPResso2), metagenomic classification (Kraken2, Bracken)

**Machine learning and computing:** Python, NumPy, pandas, SciPy, scikit-learn, PyTorch, Bayesian optimization, physics-informed neural networks, Jupyter, Bash, Git, Linux

---

## Currently

- Finishing the taxonomic results for the Hunting MicroMonsters metagenomics project
- Sharing my hackathon follow-up: [Pathology Report and Slide Search](https://github.com/Efrazar/Pathology-report-slide-search-tool), now live as a [public demo](https://efrazar-pathology-classifier.streamlit.app)
- Learning more about protein language models and fine-tuning small language models for biology

---

## Connect With Me

- LinkedIn: [efrain-zarazua-arvizu](https://www.linkedin.com/in/efrain-zarazua-arvizu/)
- ORCID: [0000-0001-6247-6117](https://orcid.org/0000-0001-6247-6117)
- Email: [ezarazuaarvizu@gmail.com](mailto:ezarazuaarvizu@gmail.com)
