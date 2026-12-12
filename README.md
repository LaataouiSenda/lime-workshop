<h1 align="center">Inside the Black Box: Can We Trust AI?</h1>

<p align="center">A hands-on introduction to explainable AI with <strong>LIME</strong>, from my workshop at IMSET Sousse (12 May 2026).</p>

<p align="center">
  <img src="lime-heatmap.jpg" alt="A cat photo predicted as Egyptian cat (98%) next to its LIME heatmap, with green regions on the ears, eyes and whiskers" width="720">
  <br>
  <em>What LIME produces: green regions support the prediction. Illustration from the workshop slides (labels in French).</em>
</p>

<p align="center">The notebook explains one prediction of a pre-trained <strong>ResNet50</strong> on one photo: it shows what the model predicts, then draws a heatmap of the image regions that pushed the prediction up (green) or down (red).</p>

<p align="center">
  <a href="https://colab.research.google.com/github/laataouisenda/lime-workshop/blob/main/LIME_workshop.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a>
</p>

## What's in this repo
<div align="center">
  
| File | Description |
|------|-------------|
| `LIME_workshop.ipynb` | The workshop notebook (comments and explanations in French) |
| `testing_LIME.jpeg` | The test photo used in the notebook |

</div>

## How to run it

1. Click the **Open in Colab** badge above.
2. Run all cells (Runtime > Run all). Nothing needs to be installed locally.
3. The notebook downloads the test photo from this repo by itself. To try your own image, upload it to Colab and change `IMG_PATH` in the image-loading cell.

Good to know:

- ResNet50 only knows its 1000 ImageNet classes. On an image outside those classes, a wrong prediction reflects the label set, not necessarily a bias in the model.
- LIME samples random perturbations, so the explanation can change between runs. The notebook fixes `random_seed=42` to make it reproducible.
- The explanation step runs 1000 perturbed images through the model, so it can take a moment on a CPU.

## Read more

The written version of the workshop, with figures, is on my site: [Inside the black box: a hands-on introduction to LIME](https://laataouisenda.github.io/notes/lime-workshop.html).

## Reference

M. T. Ribeiro, S. Singh, C. Guestrin. *"Why Should I Trust You?": Explaining the Predictions of Any Classifier.* KDD 2016.

## Author

Senda Laataoui, [website](https://laataouisenda.github.io) · [LinkedIn](https://www.linkedin.com/in/senda-laataoui)
