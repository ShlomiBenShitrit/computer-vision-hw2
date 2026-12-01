# Computer Vision - Assignment 2

Introduction to Computer Vision (83551), Bar-Ilan University.

## Contents
| Question | Notebook | Code |
|---|---|---|
| 1. Batch normalization | `BatchNormalization.ipynb` | `icv83551/layers.py`, `icv83551/classifiers/fc_net.py` |
| 2. Dropout | `Dropout.ipynb` | `icv83551/layers.py`, `icv83551/classifiers/fc_net.py` |
| 3. Convolutional networks | `ConvolutionalNetworks.ipynb` | `icv83551/layers.py`, `icv83551/classifiers/cnn.py` |
| 4. PyTorch on CIFAR-10 | `PyTorch.ipynb` | (in the notebook) |
| 5. Image captioning with a vanilla RNN | `RNN_Captioning_pytorch.ipynb` | `icv83551/rnn_layers_pytorch.py`, `icv83551/classifiers/rnn_pytorch.py` |

## Results
- Q4, PyTorch challenge: a ResNet-9 style network trained for 10 epochs reaches 91.7% validation
  accuracy and 91.41% test accuracy on CIFAR-10.
- Q3, three-layer ConvNet trained for one epoch: 48.5% validation accuracy.

## How to run
The notebooks were run on Google Colab (`PyTorch.ipynb` on a GPU).
1. Upload this folder to Google Drive and set `FOLDERNAME` in the first cell of each notebook.
2. The first cell downloads the dataset (CIFAR-10, or COCO for the RNN notebook).
3. In `ConvolutionalNetworks.ipynb`, the cell that runs `python setup.py build_ext --inplace` builds
   the Cython extension; restart the runtime after it.
4. Run the cells in order.
