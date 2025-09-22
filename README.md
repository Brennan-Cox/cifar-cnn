# CIFAR-10 CNN with PyTorch

A simple **Convolutional Neural Network (CNN)** for image classification on the **CIFAR-10 dataset**, built with **PyTorch**. This project demonstrates:

- CNN architecture for small image classification
- Training with **early stopping**
- <img width="846" height="468" alt="image" src="https://github.com/user-attachments/assets/231d26bd-bb48-44f2-b406-dfa9deb16757" />
- **Learning rate scheduler** (`ReduceLROnPlateau`)
- **Nested progress bars** with `tqdm` for epoch and batch tracking
- Dynamic visualization of **training and validation loss** using `matplotlib`
- Encapsulation in a **Python/conda environment** for easy project management\
- Configured to use local cuda driver if available for gpu acceleration

---

## Dataset

- **CIFAR-10**: 60,000 32x32 color images in 10 classes
  - Training set: 50,000 images
  - Test set: 10,000 images
- Downloaded automatically via `torchvision.datasets.CIFAR10`

---

## Requirements

Python >= 3.10, PyTorch, torchvision, tqdm, matplotlib

Create conda env
```bash
conda env create -f cifar10-cnn-env.yml
conda activate ml-gpu
```
## Results
Test Accuracy: 81.38%

### Images
<img width="371" height="194" alt="image" src="https://github.com/user-attachments/assets/19f0ba73-3863-46dc-9693-6d204e4b8138" />
<img width="371" height="194" alt="image" src="https://github.com/user-attachments/assets/d88c9356-16f3-4f18-bf95-00ae7f276b24" />
<img width="286" height="194" alt="image" src="https://github.com/user-attachments/assets/27349584-86b9-49f7-9bb3-74a30b656e8a" />
<img width="252" height="194" alt="image" src="https://github.com/user-attachments/assets/7b0c7436-3b4f-421a-a50f-a2bbadbedd96" />

### Convolutions
Some cool visualizations of internally trained convolutional kernals applied to sample images.
<img width="250" height="271" alt="image" src="https://github.com/user-attachments/assets/b9feecfd-4db3-409d-a3d1-1ba63d50fa2f" />
<img width="1182" height="191" alt="image" src="https://github.com/user-attachments/assets/982cbb49-6c6f-4735-ab82-aef35d965f7f" />
<img width="1182" height="191" alt="image" src="https://github.com/user-attachments/assets/f6418910-fd7b-4326-aab1-8eccdc75d602" />
<img width="1182" height="191" alt="image" src="https://github.com/user-attachments/assets/8c887478-19e7-4125-babe-2e66b091c584" />
