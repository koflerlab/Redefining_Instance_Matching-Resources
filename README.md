## Interactive playground to explore PQ across different thresholds and matching strategies
[koflerlab.github.io/Interactive-Panoptic-Quality](https://koflerlab.github.io/Interactive-Panoptic-Quality/?refs=0.25%2C0.389%2C0.092%3B0.533%2C0.583%2C0.117%3B0.783%2C0.361%2C0.075&preds=0.242%2C0.417%2C0.092%3B0.5%2C0.583%2C0.108%3B0.808%2C0.403%2C0.083&matcher=greedy&mode=scene&sap=0&autc=1&asq=0&arq=0)
![interactive playground](AUTC.png)

## Notebook demonstrating vertebral segmentation 
[Notebook vertebral](./example_vertebral.ipynb)
![vertebral segmentation demonstration](./verteb_data/vertebral_example.png)

## Notebook demonstrating part aware liver segmentation 
[Notebook part aware liver](./example_liver.ipynb)
![part aware liver segmentation demonstration](./liver_data/liver_example.png)

## Notebook demonstrating BraTS metastasis segmentation
[Notebook metastasis](./example_brats_mets.ipynb)

## Implementation
One-to-One, Many-to-One, Vornoi-Region-Wise and AUTC are implemented in the latest release of [Panoptica](https://github.com/BrainLesion/panoptica), experimental One-to-Many can be found on this [fork](https://github.com/ErikGro/panoptica/tree/One-to-Many).

## Citation
Erik Großkopf*, Soumya Snigdha Kundu*, Hendrik Möller, Nicolas Münster, Mehdi Astaraki, Paula Tamara Buzduga, Kerstin Ritter, Benedikt Wiestler, Jan Kirschke, Jonathan Shapey, Tom Vercauteren and Florian Kofler (2026). *Redefining Instance Matching: A Unified Framework for Part-Aware Matching in Panoptic Segmentation Evaluation* [arXiv preprint arXiv:2605.31094](https://arxiv.org/abs/2605.31094). (* Equal contribution)

```
@misc{großkopf2026redefininginstancematchingunified,
      title={Redefining Instance Matching: A Unified Framework for Part-Aware Matching in Panoptic Segmentation Evaluation}, 
      author={Erik Großkopf and Soumya Snigdha Kundu and Hendrik Möller and Nicolas Münster and Mehdi Astaraki and Paula Tamara Buzduga and Kerstin Ritter and Benedikt Wiestler and Jan Kirschke and Jonathan Shapey and Tom Vercauteren and Florian Kofler},
      year={2026},
      eprint={2605.31094},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2605.31094}, 
}
```
