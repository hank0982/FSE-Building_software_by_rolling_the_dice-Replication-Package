# Building Software by Rolling the Dice: A Qualitative Study of Vibe Coding

This repository is the replication package for the paper *Building Software by Rolling the Dice: A Qualitative Study of Vibe Coding* by Yi-Hung Chou, Boyuan Jiang, Yi Wen Chen, Mingyue Weng, Victoria Jackson, Thomas Zimmermann, and James A. Jones.

The paper has been accepted to the FSE 2026 Research Papers track. The current public preprint describes a grounded-theory analysis of 20 videos: 7 live-streamed coding sessions spanning about 16 hours and 254 prompts, plus 13 opinion videos spanning about 5 hours. Across these materials, the study finds that vibe coding ranges from near-total delegation to AI to more inspection-heavy workflows, and that many participants experience debugging and refinement as a stochastic, trial-and-error process, hence "rolling the dice."

Paper link: <https://arxiv.org/abs/2512.22418>

Accepted venue: <https://conf.researchr.org/track/fse-2026/fse-2026-research-papers>

## What This Repository Contains

This package is primarily a data archive. It contains the materials used to support the grounded-theory analysis, video annotation, and the additional "rolling the dice" analysis discussed in the paper.

Main artifacts in [data](data/):

- `Codebook.xlsx`: grounded-theory codebook with sheets for vibe coder profiles, tools, models, artifacts, prompts, requirements/design, implementation/debugging, and evaluation.
- `2._Original_Tweets_and_Marked_Themes.pdf`: source tweets and marked themes used in the paper's framing of vibe coding.
- `4._Rolling-the-dice_analysis.xlsx`: per-video prompt analysis for seven live-stream sessions (`V1` to `V7`).
- `5._stats.xlsx`: summary statistics and supporting sheets for purposes, waiting time, durations, redundancy, and annotation views.
- `6._Activity_Codebook_with_Definitions_of_Start_and_End_Actions..pdf`: activity codebook used for session analysis.
- `7._Supplementary_Details_for_Rolling_the_Dice_Analysis.pdf`: procedural details for the rolling-the-dice analysis.
- `Research_Procedure_for_Additional_Analysis.pdf`: procedural details for the additional quantitative/annotation analysis.
- `V1 Annotation.pdf` to `V7 Annotation.pdf`: annotation artifacts for the seven live-streamed coding sessions.

## How To Use This Package

There is no runnable analysis pipeline in the current repository snapshot. The package is organized for inspection and reuse of the study materials rather than for executing scripts.

Suggested workflow:

1. Read the paper first to understand the constructs, research questions, and terminology.
2. Review [data/README.md](data/README.md) for the dataset-level description.
3. Open `Codebook.xlsx` to inspect the qualitative coding scheme.
4. Use `4._Rolling-the-dice_analysis.xlsx` and `5._stats.xlsx` to examine the additional analysis and summary statistics.
5. Consult the PDF files for annotation procedures, activity definitions, and supplementary methodological details.

Recommended software:

- Microsoft Excel, Google Sheets, LibreOffice Calc, or another spreadsheet viewer for `.xlsx` files
- A PDF viewer for the annotation and procedure documents

## Repository Structure

```text
FSE-Building_software_by_rolling_the_dice-Replication-Package/
├── README.md
├── LICENSE
├── data/
│   ├── README.md
│   ├── Codebook.xlsx
│   ├── 2._Original_Tweets_and_Marked_Themes.pdf
│   ├── 4._Rolling-the-dice_analysis.xlsx
│   ├── 5._stats.xlsx
│   ├── 6._Activity_Codebook_with_Definitions_of_Start_and_End_Actions..pdf
│   ├── 7._Supplementary_Details_for_Rolling_the_Dice_Analysis.pdf
│   ├── Research_Procedure_for_Additional_Analysis.pdf
│   └── V1 Annotation.pdf ... V7 Annotation.pdf
├── documentation/
│   └── .gitkeep
└── src/
    └── .gitkeep
```

`src/` and `documentation/` are currently placeholders; the substantive replication materials are in `data/`.

## Citation

If you use this repository, please cite the paper. Add the dataset citation once the updated DOI is available.

Paper:

```bibtex
@misc{chou2026rollingdice,
  title={Building Software by Rolling the Dice: A Qualitative Study of Vibe Coding},
  author={Chou, Yi-Hung and Jiang, Boyuan and Chen, Yi Wen and Weng, Mingyue and Jackson, Victoria and Zimmermann, Thomas and Jones, James A.},
  year={2026},
  note={Accepted to the ACM International Conference on the Foundations of Software Engineering (FSE 2026)},
  howpublished={arXiv:2512.22418}
}
```

## Ethics and Access Notes

The package appears to be designed around de-identified, derived research materials from publicly available online content. The dataset README states that links or traces that could identify the original YouTube videos or creators would be removed for ethical reasons. If you reuse these materials, preserve that constraint and avoid re-identification.

## License

This repository currently includes the [MIT License](LICENSE).
