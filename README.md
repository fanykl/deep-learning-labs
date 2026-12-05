# Deep Learning Labs

Assignments from the Neural Networks and Deep Learning and the Image and Video Analysis courses (NTUA ECE), as Jupyter notebooks.

## neural-networks
- `assignment1.ipynb`: Wide ResNet image classification on CIFAR (PyTorch). Compares depth, width and dropout, then evaluates MixUp augmentation on the corrupted CIFAR-C set. Note: it relies on a course-provided `wideresnet` module and Google Drive paths, so it will not run as is.

## image-video-analysis
- `assignment1.ipynb`: Laplacian Pyramid image coding (Burt & Adelson), implemented with NumPy and OpenCV. Experiments on the kernel parameter, pyramid depth, entropy and quantization.
- `assignment2_cnn.ipynb`: LeNet, AlexNet and VGG compared with F1-score on a CIFAR-100 subset (TensorFlow), plus a custom CNN, overfitting experiments and transfer learning.