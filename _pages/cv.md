---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Research profile
======
I am a computational biologist with 10 years of experience at leading academic and industry research labs, studying how proteins function, interact and evolve at the molecular level. My work combines machine learning, protein structure prediction and evolutionary analysis with large-scale proteomics data, with a particular focus on post-translational modifications.

Professional appointments
======
* **Visiting researcher**, May 2026–present
  * Laboratory of Biomolecular Modeling, EPFL, Lausanne, Switzerland
  * Development and benchmarking of novel biomolecular complex prediction deep learning methods, in collaboration with the lab's spin-off ([Lemna](https://www.lemna.bio/))
  * Development of a novel algorithm for fast and accurate biomolecular interface comparison

* **Computational biologist**, September 2025–June 2026
  * Roche Pharma Research and Early Development, Basel, Switzerland
  * Development and evaluation of machine learning models, including structure-based approaches to off-target binding prediction, to support early drug discovery and safety assessment
  * Led efforts to develop an *in silico* model to predict small molecule bone marrow toxicity, including fine-tuning of pre-trained molecular transformers, in collaboration with clinical safety experts and assay developers
  * Curation and harmonization of preclinical *in vivo* data for machine learning applications
  * Application of LLMs and natural language processing to mine regulatory documents and study reports for extraction of structured drug safety insights from heterogeneous documentation

* **Postdoctoral researcher**, 2022–2025
  * Beltrao Group, ETH Zürich, Switzerland
  * Independently led a large-scale study on the structural, dynamic and allosteric impact of protein phosphorylation, yielding general principles of the mechanisms of action of post-translational regulation, in collaboration with computational biophysicists
  * Analyzed proteome-wide data on protein phosphorylation lifetimes in living cells obtained through a novel mass spectrometry-based method, enabling unprecedented insights into the temporal regulation of protein phosphorylation
  * Supervised student computational structural biology research projects (e.g. AlphaFold-based characterization of the human pocketome); co-developed an undergraduate-level deep learning course
  * Member of the Swiss Institute of Bioinformatics

* **Postdoctoral researcher**, 2020–2021
  * Beltrao Group, European Bioinformatics Institute (EMBL-EBI), UK
  * Contributed to two SARS-CoV-2 studies (*Cell* 2020, co-first author; *Science* 2020) aimed at identifying host drug targets to inhibit viral replication as part of a large international, interdisciplinary collaboration
  * Mapped and analyzed phosphorylation sites within SARS-CoV-2 proteins in their 3D structures, providing insights into viral regulatory mechanisms

Education
======
* **PhD in Bioinformatics**, Wageningen University & Research, The Netherlands, 2021
  * Thesis: *In silico* protein science: from sequence to network
  * Focus: Algorithm development, machine learning and data analysis applied to different areas of protein bioinformatics (e.g. protein-protein interaction networks)
  * Advisors: Prof. Dr. Dick de Ridder, Prof. Dr. Richard G.H. Immink, Prof. Dr. Aalt-Jan van Dijk

* **MSc in Bioinformatics**, Wageningen University & Research, The Netherlands, 2015
  * Thesis: Machine learning-based prediction and determinants of protein degradation
  * Focus: Algorithms, biological data analysis, machine learning, modeling

* **BSc in Biochemistry**, Autonomous University of Barcelona, Spain, 2013
  * Thesis: *In silico* design of new proteins (with honors)

Publications
======
\* equal contribution; &dagger; corresponding author

Peer-reviewed articles
------
  <ul>{% for post in site.publications reversed %}{% if post.category == 'manuscripts' %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>

Preprints
------
  <ul>{% for post in site.publications reversed %}{% if post.category == 'preprints' %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>

Oral presentations
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Student supervision
------
* 2026: Intern supervisor, Roche pRED. Max Tost: *Harmonization and normalization of internal preclinical database for machine learning applications*
* 2024: BSc semester project supervisor, ETH Zürich. Luc Lafrenaye: *Benchmarking AlphaFold Multimer and AlphaFold 3 for structure prediction of complexes*
* 2022: MSc semester project supervisor, ETH Zürich. Aaron Fehr: *Comparison of ligand binding pockets across the protein universe*
* 2022: BSc semester project supervisor, ETH Zürich. Lena Niepelt: *Tracing the evolution of protein kinases using AlphaFold models*
* 2019: MSc thesis supervisor, Wageningen University & Research. Yan Wang: *Prediction of protein-protein interactions in polyketide assembly lines*
* 2018: MSc thesis supervisor, Wageningen University & Research. Yin-Chen Hsieh: *Prediction of homodimeric contacts by coevolutionary analysis*

Other professional experience
======
* **Intern**, Department of Bioinformatics, Maastricht University, The Netherlands, 2015
  * Developed cheminformatics-driven QSAR models to study the biological behavior of coated nanoparticles, in order to support safe and effective nanomedicine applications

* **iGEM team member**, Wageningen University & Research, The Netherlands, 2014
  * Contributed to an award-winning effort to engineer a synthetic biocontrol agent targeting a major agricultural pathogen in iGEM, the worldwide synthetic biology competition, focusing on diminishing the risk of horizontal gene transfer to ensure biosafety

Awards and scholarships
======
* **2026: PrecisionFDA Predictive Modeling of Hepatotoxicity in Animals App-a-thon.** Top Performer, Interpretability category in a machine learning competition organized by the US Food and Drug Administration (FDA)
* **2025: The Plant Journal.** My work on the protein-protein interaction network between phytoplasma effectors and host proteins was recognized as a Top Viewed Article in *The Plant Journal*
* **2017: FarmHackNL.** Award in a competitive machine learning hackathon using data provided by agrotech companies. Leeuwarden, The Netherlands
* **2014: iGEM competition.** Our team obtained the awards for Best Poster, Best Food & Nutrition project and became the 1st runner-up in the overgraduate category. Boston, USA
* **2009–2013: MUFACE scholarship.** The scholarship covered tuition fees and living expenses during all of my BSc in Biochemistry

Skills
======
* **ML & AI:** Deep learning and classical machine learning (PyTorch, scikit-learn); fine-tuning of pre-trained transformer models; natural language processing, LLMs and text embeddings for document mining and data harmonization (vLLM)
* **Structure:** Protein structure and complex prediction (AlphaFold 2/3, AlphaFold-Multimer); large-scale structural comparison; protein stability prediction (FoldX); molecular docking (HADDOCK); protein dynamics through normal mode and elastic network analysis; some experience with molecular dynamics (GROMACS)
* **Sequence:** Homology search and multiple sequence alignment (MMseqs2, HMMER, Clustal); coevolution analysis
* **Chemistry:** Cheminformatics and QSAR modeling (RDKit, TMAP); protein/small molecule docking (GOLD)
* **Data analysis:** Analysis of (phospho)proteomics data and protein-protein interaction networks; curation and visualization of large, heterogeneous datasets; solid grounding in statistical methodology and modeling (R)
* **Programming:** Python (NumPy, Pandas, Biopython), R, bash, LaTeX
* **Engineering:** Workflow development (Snakemake), version control (git), unit testing (pytest) and continuous integration, environment management (conda, uv), containers (Docker), Jupyter
* **Platforms:** Linux, HPC and GPU clusters (Slurm, LSF), cloud computing (Scaleway)

Advanced courses
======
* 2021: AlgoSB2021: Machine Learning Methods to Analyze and Predict Protein Structure, Dynamics and Function. Centre International de Rencontres Mathématiques (CIRM), Marseille-Luminy, France
* 2021: Grant Writing. European Molecular Biology Laboratory (EMBL); online course
* 2018: Optimisation techniques in Bioinformatics and Systems Biology. Wageningen, The Netherlands
* 2018: High Performance Computing. Wageningen, The Netherlands
* 2016: Project and time management. Wageningen, The Netherlands
* 2015: Protein structures: production, prowess, power, promises and problems. Nijmegen, The Netherlands

Languages
======
* **English:** Full professional proficiency
* **Spanish:** Native
* **French:** Intermediate proficiency
* **Italian:** Basic proficiency
