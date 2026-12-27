# Computer Vision - Assignment 3

Introduction to Computer Vision (83551), Bar-Ilan University.

## Contents
| Question | Notebook | Code |
|---|---|---|
| 1. Image captioning with Transformers, and ViT | `Transformer_Captioning.ipynb` | `icv83551/transformer_layers.py`, `icv83551/classifiers/transformer.py` |
| 2. Self-supervised learning with SimCLR | `Self_Supervised_Learning.ipynb` | `icv83551/simclr/data_utils.py`, `icv83551/simclr/contrastive_loss.py`, `icv83551/simclr/utils.py` |
| 3. Denoising diffusion probabilistic models | `DDPM.ipynb` | `icv83551/gaussian_diffusion.py`, `icv83551/unet.py` |
| 4. CLIP and DINO | `CLIP_DINO.ipynb` | `icv83551/clip_dino.py` |

## Results
- Q1, captioning model overfitted on 50 captions: final loss of 0.021. Vision Transformer trained on CIFAR-10 for 2 epochs:
  0.498 test accuracy.
- Q2, linear classifier on the frozen SimCLR encoder, trained on 10% of the CIFAR-10 labels: 84.88% test accuracy, compared
  to 20.98% without pretraining. In the `Classifier` class, the features are standardized (batch norm without learnable
  parameters) before the linear layer. With the original linear layer alone the accuracy was 82.36%.
- Q4, segmentation of a DAVIS video with DINO features, trained on one frame: mean IoU of 0.460 on the first
  frame, 0.554 on the last frame and 0.668 over all the frames.

## How to run
The notebooks were run on Google Colab with a T4 GPU, except for `Transformer_Captioning.ipynb`, which was run
locally on a CPU.
1. Upload this folder to Google Drive and set `FOLDERNAME` in the first cell of each notebook.
2. `Transformer_Captioning.ipynb` and `DDPM.ipynb` were run with PyTorch 2.6.0. The install command is in the note
   inside each notebook.
3. `Transformer_Captioning.ipynb` and `CLIP_DINO.ipynb` need the COCO captioning data: run `icv83551/datasets/get_coco_dataset.sh` once.
4. Run the cells in order.
