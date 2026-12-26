# Computer Vision - Assignment 3

Introduction to Computer Vision (83551), Bar-Ilan University.

## Contents
| Question | Notebook | Code |
|---|---|---|
| 1. Image captioning with Transformers, and ViT | `Transformer_Captioning.ipynb` | `icv83551/transformer_layers.py`, `icv83551/classifiers/transformer.py` |
| 3. Denoising diffusion probabilistic models | `DDPM.ipynb` | `icv83551/gaussian_diffusion.py`, `icv83551/unet.py` |
| 4. CLIP and DINO | `CLIP_DINO.ipynb` | `icv83551/clip_dino.py` |

Question 2 will be added next.

## Results
- Q1, captioning model overfitted on 50 captions: final loss of 0.021. Vision Transformer trained on CIFAR-10 for 2 epochs:
  0.498 test accuracy.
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
