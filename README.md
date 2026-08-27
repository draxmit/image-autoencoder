# Image Reconstruction with a Convolutional Autoencoder

An image-reconstruction project that learns compact latent representations of grayscale aerial images and reconstructs them with convolutional encoder-decoder architectures.

## What it covers

- Image loading, grayscale conversion, resizing, normalization, and stratified splits
- A compact baseline autoencoder and a deeper convolutional autoencoder
- Latent-space representation learning
- Reconstruction-quality comparison using MSE and SSIM
- Visual inspection of original and reconstructed images

## Repository layout

```text
data/
  images/
    train/<class>/*.jpg
    test/<class>/*.jpg
notebooks/
  image_autoencoder.ipynb
```

The image dataset is intentionally not bundled in this repository. Place a compatible dataset under `data/images/` using the layout above, then run the notebook.

## Run locally

```bash
python -m venv .venv
.venv\Scripts\activate
pip install tensorflow pandas numpy matplotlib scikit-learn Pillow keras-tuner scikit-image
jupyter notebook notebooks/image_autoencoder.ipynb
```

The notebook compares reconstruction behavior rather than image classification accuracy. The class labels are used for stratified sampling and visualization only.
