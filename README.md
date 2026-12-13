# Alternative RNA Splicing Across Pathologic Stages in Breast Cancer: A TCGA-BRCA Computational Analysis

## 1. Project Overview

Alternative RNA splicing is an important post-transcriptional regulatory mechanism that enables a single gene to produce multiple transcript isoforms. Changes in splicing patterns can influence transcript structure, protein diversity and cellular processes, and have been increasingly investigated in cancer biology.

This project presents a computational investigation of alternative RNA-splicing patterns across pathologic tumour stages I–IV in breast invasive carcinoma using The Cancer Genome Atlas Breast Invasive Carcinoma (TCGA-BRCA) dataset.

The analysis focuses on Percent Spliced In (PSI), an event-level measurement used to quantify the relative inclusion of individual alternative-splicing events. Rather than examining total gene-expression abundance, this study investigates whether the distribution of individual splicing-event PSI values differs across breast cancer stage groups.

The computational workflow includes dataset validation, PSI quality control, missing-value assessment, alternative-splicing event classification, inter-sample variability analysis, stage-wise statistical comparisons, multiple-testing correction, exploratory pairwise analysis and sensitivity assessment.

The primary objective is to identify candidate alternative-splicing events exhibiting statistically significant distributional differences across pathologic tumour stages while maintaining explicit sample-size requirements and controlling the false discovery rate.

**Research Area:** Computational Biology | Cancer Genomics | Bioinformatics | Transcriptomics | Alternative RNA Splicing

**Disease Focus:** Breast Invasive Carcinoma

**Dataset:** TCGA-BRCA Alternative Splicing PSI Dataset

**Data Source:** TCGASpliceSeq

**Primary Analytical Measure:** Percent Spliced In (PSI)

**Statistical Methods:** Kruskal–Wallis H Test, Benjamini–Hochberg Correction and Exploratory Dunn Pairwise Comparisons

**Programming Environment:** Python, Google Colab and Jupyter Notebook

**Research Scope:** Computational analysis of alternative-splicing event distributions across pathologic tumour stages.

---

## 2. Biological Background

### 2.1 Alternative RNA Splicing

In eukaryotic cells, protein-coding genes are initially transcribed into precursor messenger RNA (pre-mRNA), which undergoes RNA processing before becoming mature messenger RNA.

One of the important steps in this process is RNA splicing, during which introns are removed and exons are joined to form mature transcripts.

Alternative splicing allows different combinations of exons and transcript regions to be incorporated into mature RNA molecules. Consequently, a single gene can generate multiple transcript isoforms.

These isoforms may differ in their coding regions, untranslated regions, regulatory sequences and potential protein products.

Alternative splicing contributes to normal biological processes, including cellular differentiation, development and tissue-specific gene regulation.

### 2.2 Alternative Splicing in Cancer

Alterations in RNA-splicing regulation have been investigated across several cancer types, including breast cancer.

Changes in splicing patterns may arise from alterations in spliceosome-associated proteins, regulatory factors, transcriptional processes and other molecular mechanisms.

Such changes can influence transcript diversity and may affect pathways associated with cell proliferation, cellular signalling, apoptosis and tumour-associated biological processes.

However, detecting a statistical difference in PSI does not automatically establish a functional consequence. Event-level splicing associations require further transcript-level, molecular and experimental investigation before biological mechanisms can be assigned.

### 2.3 Percent Spliced In (PSI)

Percent Spliced In (PSI) is a quantitative measurement describing the relative inclusion of a particular alternative-splicing event.

PSI values are generally represented on a scale from 0 to 1:

- PSI near 0 indicates relatively low inclusion of the event.
- PSI near 1 indicates relatively high inclusion of the event.
- Intermediate PSI values indicate partial inclusion across the measured transcript population.

PSI is distinct from gene-expression measurements.

Gene expression quantifies transcript abundance, whereas PSI describes the relative inclusion of a particular splicing event. Therefore, differences in PSI should not be interpreted as equivalent to differences in total gene expression.

This distinction is central to the analytical design of the present study.

---

## 3. Research Objective

The primary objective is to investigate alternative RNA-splicing patterns across pathologic tumour stages in TCGA-BRCA samples.

The study aims to:

1. Characterise the distribution of alternative-splicing events across seven event categories.
2. Assess PSI data completeness, missingness and measurement quality.
3. Examine inter-sample variability in alternative-splicing event inclusion.
4. Compare PSI distributions across Stage I, Stage II, Stage III and Stage IV breast cancer samples.
5. Identify events exhibiting statistically significant stage-associated distributional differences.
6. Apply multiple-testing correction to reduce false-positive findings.
7. Perform exploratory pairwise comparisons to investigate stage-group differences among primary significant events.
8. Conduct a PSI boundary-exclusion sensitivity analysis to assess whether selected findings remain detectable after excluding exact PSI boundary values.

### 3.1 Primary Research Question

**Which alternative RNA-splicing events exhibit statistically significant differences in PSI distributions across pathologic tumour stages I–IV in TCGA-BRCA, after applying minimum stage-specific sample requirements and controlling the false discovery rate?**

### 3.2 Secondary Research Questions

- How are alternative-splicing events distributed across the seven event categories?
- What proportion of PSI measurements are missing?
- How variable are individual splicing-event PSI values across samples?
- Which events show the strongest statistical associations with tumour-stage groups?
- Do selected primary findings remain significant in an exploratory analysis excluding PSI values exactly equal to 0 or 1?

---

## 4. Dataset Description and Source

The analysis uses the TCGA-BRCA alternative-splicing Percent Spliced In dataset obtained through the TCGASpliceSeq resource.

The Cancer Genome Atlas (TCGA) is a large-scale cancer genomics programme that provides molecular and clinical data across multiple cancer types.

TCGASpliceSeq provides alternative RNA-splicing information derived from cancer transcriptomic datasets, enabling the investigation of splicing events across individual samples.

### 4.1 Dataset Characteristics

The downloaded dataset contained:

| Dataset characteristic | Observed value |
|---|---:|
| Alternative-splicing event records | 28,744 |
| Sample columns | 1,207 |
| Embedded annotation rows | 13 |
| Valid PSI measurements | 33,440,685 |
| Missing PSI measurements | 1,253,323 |
| Overall PSI missingness | Approximately 3.61% |

The dataset includes event-level PSI measurements and sample-associated annotation information.

The 13 embedded annotation rows were examined separately from the numerical PSI measurements to avoid treating annotation information as biological measurement data.

### 4.2 Alternative-Splicing Event Categories

Seven alternative-splicing event categories were investigated.

| Abbreviation | Event category | Description |
|---|---|---|
| AA | Alternate Acceptor | Alternative 3′ splice acceptor-site usage |
| AD | Alternate Donor | Alternative 5′ splice donor-site usage |
| AP | Alternate Promoter | Alternative promoter-associated transcript usage |
| AT | Alternate Terminator | Alternative transcription termination-associated usage |
| ES | Exon Skipping | Inclusion or exclusion of an exon |
| ME | Mutually Exclusive Exons | Alternative usage of mutually exclusive exons |
| RI | Retained Intron | Retention of an intronic region in the transcript |

These event categories provide different representations of alternative transcript processing.

### 4.3 Data Access

The dataset was obtained from the following resource:

**TCGASpliceSeq**

https://bioinformatics.mdanderson.org/TCGASpliceSeq/

**PSI Download Portal**

https://bioinformatics.mdanderson.org/TCGASpliceSeq/PSIdownload.jsp

The original source dataset is not redistributed in this repository. Users should obtain the appropriate data directly from the source and follow its applicable access and data-use conditions.

---

## 5. Data Processing and Quality Control

A structured data-processing workflow was implemented before statistical analysis.

The purpose of quality control was to ensure that numerical PSI measurements, sample annotations and splicing-event identifiers were handled consistently.

### 5.1 Dataset Import and Validation

The downloaded dataset was imported and examined to determine its dimensions, structure and embedded annotation format.

The analysis verified:

- Number of event records.
- Number of sample columns.
- Presence of annotation rows.
- Availability of PSI measurements.
- Event-category information.
- Sample-associated pathologic-stage information.

The annotation rows were separated from the event-level measurement matrix before downstream analysis.

### 5.2 PSI Data Cleaning

PSI measurements were converted into numerical values.

Missing and non-numeric observations were identified, and values outside the expected PSI range were treated as invalid.

No missing PSI measurements were artificially imputed.

This approach preserves the distinction between observed measurements and unavailable values.

### 5.3 Missing-Value Analysis

Missingness was quantified across the dataset and examined as part of the overall quality-control workflow.

The dataset contained approximately 3.61% missing PSI measurements.

Missingness was considered during event eligibility assessment and subsequent statistical comparisons.

### 5.4 Sample Annotation and Stage Classification

Available sample-associated annotations were examined to identify pathologic tumour-stage groups.

Samples were classified into:

- Stage I
- Stage II
- Stage III
- Stage IV

Samples without an adequately classified pathologic stage were not included in the four-stage primary comparison.

The stage-group sample distribution was:

| Pathologic stage | Sample columns |
|---|---:|
| Stage I | 182 |
| Stage II | 619 |
| Stage III | 248 |
| Stage IV | 20 |

The available data also contained unclassified and missing-stage samples.

**Important cohort distinction:** These values represent sample columns, not necessarily unique biological participants. A sample-identity audit identified 1,094 parsed TCGA participant identifiers across the 1,207 sample columns.

Stage IV was the smallest group, with only 20 sample columns. This imbalance is important when interpreting statistical power and the precision of stage-associated comparisons.

---

## 6. Analytical Methodology

The project follows a sequential computational workflow designed to examine alternative-splicing distributions and their association with pathologic tumour stages.

### 6.1 Event-Category Characterisation

The seven alternative-splicing event categories were examined to understand the composition of the dataset.

The analysis assessed the distribution of event records across AA, AD, AP, AT, ES, ME and RI.

This provided an overview of the different forms of transcript-processing events represented in the dataset.

### 6.2 Inter-Sample PSI Variability

PSI variability was examined to identify events with differences in inclusion measurements across the available samples.

This component was primarily descriptive.

Variability analysis was kept separate from the primary stage-association analysis because an event exhibiting high inter-sample variability does not necessarily exhibit a statistically significant difference between tumour-stage groups.

### 6.3 Minimum Observation Requirement

A strict minimum observation requirement was applied before performing the primary stage-wise statistical comparison.

An event was eligible only if it contained at least:

**10 valid PSI observations in each of the four stage groups.**

This requirement was maintained for Stage I, Stage II, Stage III and Stage IV.

The minimum was not relaxed to increase the number of tested events.

Events failing this requirement were excluded from the primary statistical comparison.

### 6.4 Kruskal–Wallis H Test

The Kruskal–Wallis H test was used to compare PSI distributions across the four independent pathologic stage groups.

This non-parametric test was selected because it does not require the assumption of normally distributed observations in the same way as a conventional one-way ANOVA.

For each eligible alternative-splicing event, the test evaluated whether the observed PSI distributions differed across Stage I, II, III and IV.

The null hypothesis was that the stage groups were drawn from the same underlying distribution.

A statistically significant result suggests that at least one group distribution differs.

However, the omnibus Kruskal–Wallis test does not identify which specific stage pairs differ and does not establish a monotonic relationship between PSI and tumour stage.

### 6.5 Multiple-Testing Correction

Because thousands of alternative-splicing events were tested, multiple-hypothesis testing was an important consideration.

The Benjamini–Hochberg procedure was applied to the primary statistical results to control the false discovery rate.

The significance criterion was:

**BH-adjusted FDR < 0.05**

This approach reduces the expected proportion of false discoveries among the results identified as statistically significant.

### 6.6 Stage-Specific Descriptive Statistics

For significant events, stage-specific PSI summaries were examined using:

- Median PSI.
- Interquartile range (IQR).
- Number of valid observations.
- Statistical significance.
- Adjusted FDR.

The median and IQR provide information about the central tendency and spread of PSI measurements within each stage group.

Importantly, two groups can have identical medians while exhibiting differences in their overall distributions.

Therefore, the interpretation of significant results was not based on median values alone.

### 6.7 Exploratory Effect-Size Estimation

An exploratory epsilon-squared effect-size estimate was calculated alongside the primary statistical analysis.

Effect sizes provide additional context regarding the magnitude of observed group differences.

This is important because statistical significance alone does not establish biological importance.

The observed associations were interpreted with consideration of both adjusted statistical significance and effect-size estimates.

---

## 7. Exploratory Pairwise Dunn Analysis

Following the primary omnibus analysis, an exploratory Dunn pairwise comparison was performed for selected primary significant events.

The objective was to investigate which individual stage pairs contributed to the observed distributional differences.

The six possible pairwise comparisons were:

1. Stage I versus Stage II
2. Stage I versus Stage III
3. Stage I versus Stage IV
4. Stage II versus Stage III
5. Stage II versus Stage IV
6. Stage III versus Stage IV

Pairwise comparisons were followed by Benjamini–Hochberg correction across the retained comparisons.

### 7.1 Handling Severe PSI Ties

PSI datasets can contain substantial numbers of tied observations, including repeated values at the boundaries of the PSI scale.

Severe ties can make asymptotic pairwise inference unreliable.

To reduce the risk of reporting misleading pairwise results, a computational safeguard was implemented.

Events with a pooled tie-correction factor below the analysis threshold of 0.05 were withheld from Dunn pairwise inference.

This safeguard was used as a conservative computational rule within this analysis. It should not be interpreted as a universally validated threshold for all PSI datasets.

The exclusion of an event from Dunn analysis did not remove it from the primary Kruskal–Wallis results.

### 7.2 Interpretation of Pairwise Findings

Dunn analysis is a follow-up to the primary significant-event screen.

It is therefore exploratory and conditional on the primary analysis.

The pairwise findings should not be interpreted as an independent replication or validation of the omnibus results.

---

## 8. PSI Boundary-Exclusion Sensitivity Analysis

A separate sensitivity analysis was performed to examine selected primary findings after excluding PSI observations exactly equal to 0 or 1.

The objective was to investigate whether the observed stage-associated differences remained detectable when exact boundary observations were removed.

The minimum requirement of 10 valid observations per stage was maintained.

The analysis therefore used a separate eligibility assessment and a separate multiple-testing correction.

This sensitivity analysis does not replace the primary analysis.

It also changes the population of observations being analysed and may introduce selection effects. Consequently, the findings are interpreted as exploratory evidence of sensitivity to PSI boundary values rather than definitive proof of robustness.

---

## 9. Results and Principal Findings

### 9.1 Primary Stage-Association Analysis

A total of **28,734 alternative-splicing events** met the minimum observation requirement and were included in the primary four-stage statistical analysis.

Following Kruskal–Wallis testing and Benjamini–Hochberg correction:

- **73 alternative-splicing events** had adjusted FDR below 0.05.
- These events represented **71 genes**.

These findings indicate that a subset of alternative-splicing events exhibited statistically significant differences in PSI distributions across the available pathologic stage groups.

The results represent statistical associations within the analysed TCGA-BRCA dataset.

They do not demonstrate that the identified events cause tumour progression or that their PSI values follow a consistent increasing or decreasing trend across stages.

### 9.2 Exploratory Pairwise Results

The Dunn post-hoc analysis produced:

| Pairwise analysis measure | Result |
|---|---:|
| Events retained for pairwise testing | 64 |
| Pairwise comparisons retained | 384 |
| Pairwise comparisons with BH FDR < 0.05 | 189 |
| Events withheld because of severe ties | 9 |

The 189 significant results represent individual stage-pair comparisons, not 189 distinct genes or events.

Nine events were withheld from pairwise inference because of the severe-tie safeguard.

The primary Kruskal–Wallis results for those events remain part of the primary analysis.

### 9.3 Boundary-Exclusion Sensitivity Results

Among the 73 primary significant events:

- 60 events met the minimum observation requirement after excluding PSI values exactly equal to 0 or 1.
- 58 of those 60 events remained significant after the separate Benjamini–Hochberg correction.

The remaining 13 primary significant events did not meet the minimum stage-specific observation requirement for this sensitivity analysis.

These results indicate that many eligible primary associations remained statistically detectable under this alternative observation filter.

However, the sensitivity analysis changes the analysed data and should not be treated as independent validation.

### 9.4 Interpretation of the Overall Findings

The primary results identify candidate stage-associated alternative-splicing events in TCGA-BRCA.

The results also demonstrate why multiple levels of analysis are necessary when investigating high-dimensional transcriptomic data.

Primary omnibus testing identifies distributional associations, pairwise comparisons provide exploratory stage-pair information, and sensitivity analysis examines the influence of selected measurement characteristics.

Nevertheless, statistical significance does not establish the functional importance of an event.

Further investigation is required to determine whether individual events have meaningful transcript-level or biological consequences.

---

## 10. Scientific Limitations

Several limitations should be considered when interpreting the findings.

### 10.1 Unequal Stage-Group Sizes

The four pathologic stage groups were not equally represented.

Stage IV contained only 20 sample columns, compared with 619 in Stage II.

This imbalance may limit the statistical power and precision of comparisons involving Stage IV.

### 10.2 Observational and Cross-Sectional Design

The analysis uses existing TCGA data and compares samples grouped by their recorded pathologic stage.

It does not follow individual patients longitudinally.

Consequently, the observed associations cannot establish temporal changes, causal relationships or tumour progression.

### 10.3 Potential Confounding Factors

The primary analysis did not incorporate potential confounding variables such as:

- Molecular breast cancer subtype.
- Patient age.
- Tumour purity.
- Treatment history.
- Technical sequencing batch.
- Other clinical and molecular characteristics.

These variables may influence transcriptomic measurements and should be considered in future adjusted analyses.

### 10.4 PSI Measurement Characteristics

PSI values can exhibit missingness, repeated measurements and exact boundary values.

These characteristics can affect statistical inference, especially when comparing distributions across groups with unequal sample sizes.

The implemented quality-control and sensitivity procedures address selected aspects of these issues but do not eliminate every potential source of bias.

### 10.5 Sample Identity and Independence

The dataset contained 1,207 sample columns and 1,094 parsed participant identifiers.

Therefore, the number of sample columns should not be automatically interpreted as the number of unique participants.

The present analysis uses the available sample-column structure. Future work should explicitly account for repeated samples or participant-level dependence where applicable.

### 10.6 Lack of Independent Validation

The identified significant events were not independently validated using a separate breast cancer cohort.

No experimental validation, such as RT-PCR, RNA sequencing confirmation or functional assays, was performed.

### 10.7 Functional Interpretation

PSI differences alone cannot establish the exact functional consequences of alternative-splicing events.

Additional transcript-level annotation, isoform analysis, protein-domain investigation and experimental studies would be required to support mechanistic conclusions.

### 10.8 Tissue-Type Classification

A tumour-versus-normal comparison was not performed because the available export did not provide sufficiently unambiguous tissue-type classification for the intended comparison.

The analysis therefore remained focused on pathologic-stage-associated PSI distributions.

---

## 11. Conclusion

This project presents a computational investigation of alternative RNA-splicing patterns across pathologic tumour stages in TCGA breast invasive carcinoma.

Using event-level PSI measurements, quality-control procedures, minimum stage-specific observation requirements, non-parametric statistical testing and false-discovery-rate correction, the analysis identified **73 alternative-splicing events across 71 genes** with statistically significant PSI distribution differences across Stage I–IV groups.

Exploratory pairwise analysis identified 189 significant retained stage-pair comparisons, while the boundary-exclusion sensitivity analysis found that 58 of 60 eligible primary significant events remained significant under the alternative filtering procedure.

Together, these findings provide a set of candidate stage-associated alternative-splicing events for further investigation.

The results should be interpreted as computational statistical associations rather than established molecular mechanisms, clinical biomarkers or predictors of disease progression.

Future work should prioritise independent cohort replication, transcript-level characterisation, adjustment for relevant clinical and molecular covariates, and experimental validation of selected candidate events.

---

## 12. Computational Tools and Technologies

The analysis was conducted using Python-based scientific computing tools.

| Tool / Library | Application |
|---|---|
| Python | Main programming language |
| Google Colab | Cloud-based computational environment |
| Jupyter Notebook | Reproducible analysis workflow |
| pandas | Dataset manipulation and tabular analysis |
| NumPy | Numerical operations |
| SciPy | Non-parametric statistical testing |
| statsmodels | Multiple-testing correction and statistical procedures |
| Matplotlib | Scientific visualisation |
| Seaborn | Statistical plotting |

---

## 13. Repository Structure

The repository is organised to provide access to the analysis notebook, research documentation and generated results.

```text
TCGA-BRCA-Alternative-RNA-Splicing-Analysis/
│
├── README.md
│
├── research_summary.md
│
├── references.md
│
├── Breast_Cancer_Alternative_RNA_Splicing_Analysis_Revised.ipynb
│
└── BRCA_Alternative_Splicing_Analysis_Results.zip
```

The results archive contains the exported statistical tables, quality-control summaries, annotation outputs and generated figures.

The notebook contains the computational workflow used to process the dataset and perform the analysis.

---

## 14. Reproducibility and Execution

The analysis notebook is designed to be executed in Google Colab or a compatible Jupyter environment.

### Reproduction workflow

1. Download the appropriate TCGA-BRCA PSI dataset from the TCGASpliceSeq resource.
2. Open the revised notebook in Google Colab.
3. Upload or provide the input dataset in the location expected by the notebook.
4. Execute the notebook cells in sequential order.
5. Review the dataset validation and quality-control outputs.
6. Examine the stage-wise statistical results and exploratory analyses.
7. Generate the figures, result tables and analysis summaries.

The notebook includes the data-processing and analysis steps necessary to reproduce the computational workflow, subject to availability of the corresponding source dataset.

### Important Reproducibility Note

The repository contains the analysis notebook and exported results, but not the original raw PSI dataset.

Users must obtain the source data independently and comply with the applicable source-data conditions.

---

## 15. References and Further Reading

### Dataset and Cancer Genomics Resources

1. Ryan MC, Cleland J, Kim R, Wong WC and Weinstein JN. (2016). TCGASpliceSeq: A compendium of alternative mRNA splicing in cancer. *Nucleic Acids Research*, 44(D1), D1018–D1022.  
   https://doi.org/10.1093/nar/gkv1288

2. National Cancer Institute. The Cancer Genome Atlas (TCGA).  
   https://www.cancer.gov/ccg/research/genome-sequencing/tcga

3. TCGASpliceSeq. Alternative splicing data resource.  
   https://bioinformatics.mdanderson.org/TCGASpliceSeq/

4. TCGASpliceSeq PSI Download Portal.  
   https://bioinformatics.mdanderson.org/TCGASpliceSeq/PSIdownload.jsp

### Breast Cancer Alternative Splicing Research

5. Zhao et al. (2016). Identification of mRNA isoform switching in breast cancer. *BMC Genomics*, 17, 181.  
   https://doi.org/10.1186/s12864-016-2521-9

6. Breast carcinoma alternative-splicing research (2019).  
   https://pmc.ncbi.nlm.nih.gov/articles/PMC6448481/

7. Alternative splicing in triple-negative breast cancer (2020).  
   https://pmc.ncbi.nlm.nih.gov/articles/PMC7302061/

8. Alternative splicing research (2021). *Frontiers in Genetics*.  
   https://doi.org/10.3389/fgene.2021.686298

---

## 16. Research Status and Future Directions

**Current status:** Computational analysis completed.

The project establishes an event-level statistical analysis of alternative RNA-splicing distributions across pathologic stages in TCGA-BRCA.

The findings provide candidate events for additional investigation, but biological interpretation and independent validation remain necessary.

Potential future directions include:

- Independent validation using another breast cancer transcriptomic cohort.
- Detailed transcript and isoform-level characterisation of selected significant events.
- Investigation of the molecular functions of candidate genes and splice events.
- Analysis of associations with molecular breast cancer subtypes.
- Multivariable statistical modelling incorporating clinical and molecular covariates.
- Experimental validation of selected splicing events.

**Scientific interpretation:** The identified events represent candidate stage-associated splicing signals within the analysed dataset. They are not yet established as causal drivers, validated biomarkers or clinical predictors.

---

*This repository documents a computational research investigation using publicly accessible cancer transcriptomic resources. All findings are reported with their analytical scope and limitations, and no experimental or clinical validation is claimed.*
