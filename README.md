# Computer Vision - Assignment 3

Introduction to Computer Vision (83551), Bar-Ilan University.

## Contents
| Question | Notebook | Code |
|---|---|---|
| 3. Denoising diffusion probabilistic models | `DDPM.ipynb` | `icv83551/gaussian_diffusion.py`, `icv83551/unet.py` |
| 4. CLIP and DINO | `CLIP_DINO.ipynb` | `icv83551/clip_dino.py` |

Questions 1 and 2 will be added next.

## Results
- Q4, segmentation of a DAVIS video with DINO features, trained on one frame: mean IoU of 0.460 on the first
  frame, 0.554 on the last frame and 0.668 over all the frames.

## How to run
The notebooks were run on Google Colab with a T4 GPU.
1. Upload this folder to Google Drive and set `FOLDERNAME` in the first cell of each notebook.
2. `DDPM.ipynb` was run with PyTorch 2.6.0. The install command is in the note inside the notebook.
3. `CLIP_DINO.ipynb` needs the COCO captioning data: run `icv83551/datasets/get_coco_dataset.sh` once.
4. Run the cells in order.
