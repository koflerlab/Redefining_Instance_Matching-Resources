# Redefining Instance Matching: resources

Resources for the paper "Redefining Instance Matching: A Unified Framework for Part-Aware Matching in Panoptic Segmentation Evaluation" (Großkopf et al. 2026, arXiv:2605.31094, see the citation in `README.md`). The repository holds three example notebooks and their data. It has no package, no tests and no build.

## Layout
- `example_vertebral.ipynb` with `verteb_data/`, `example_liver.ipynb` with `liver_data/`, `example_brats_mets.ipynb` with `brats_mets_data/`: notebooks that demonstrate the matching strategies with panoptica.
- `README.md`: links to the notebooks, the interactive playground (koflerlab/Interactive-Panoptic-Quality) and the citation. The matching strategies One-to-One, Many-to-One, Voronoi-region-wise and AUTC are in the latest release of [panoptica](https://github.com/BrainLesion/panoptica), the experimental One-to-Many is on a fork that the README links.

## What to check in a review
- The notebooks must run top to bottom against the panoptica release that the README names. Check that every import, function name and argument exists in that release.
- Check the description of each matching strategy against the paper and the panoptica documentation, and that the numbers in text cells match the outputs of the code cells.
- Notebook outputs must not contain absolute paths of a person's computer or large embedded images.
- Data in the `*_data/` folders must be public example data. Never add data of real patients, and never add scans that are not public.
- Do not comment on formatting of notebook JSON.

## Rules for reviews and answers
- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to `main` and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Never write a slash command (a word that starts with `/`) in a comment.
