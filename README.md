# ml-anki
Anki flashcard deck for all things machine learning.

## Computer Vision Deck:
## Topics covered

- **CNN fundamentals**: convolutions, kernels vs filters, stride, padding, the output size formula, channels, feature maps, receptive fields, pooling, global average pooling, 1×1 convolutions, backbones and heads
- **Normalisation and regularisation**: batch and layer normalisation, residual connections, overfitting and underfitting, dropout, weight decay, data augmentation, transfer learning
- **Training and optimisation**: derivatives, gradients, the chain rule, backpropagation, gradient descent, learning rates and schedulers, warmup, SGD, momentum, Adam, AdamW, RMSprop, vanishing and exploding gradients, gradient clipping, early stopping
- **Activation functions**: ReLU, Leaky ReLU, sigmoid, softmax, tanh, GELU, SiLU, and what each is for and when to use it
- **Loss functions**: cross-entropy, BCE / BCEWithLogitsLoss, MSE, L1 / Smooth L1, focal loss, Dice loss, IoU-based box losses
- **Task types**: classification, multi-label classification, object detection, and semantic, instance and panoptic segmentation, plus anchors, NMS, one- vs two-stage detectors, U-Net and FPN
- **Model outputs**: logits, argmax, decision thresholds, confidence, calibration, class imbalance
- **Evaluation metrics**: accuracy, precision, recall, F1, TPR/FPR, PR and ROC curves, AUROC, AP, mAP, IoU, mIoU, Dice, macro vs micro averaging, with separate definition and formula cards
- **Image preprocessing**: the gotchas only, such as BGR ordering, tensor layout, normalisation, train/serve skew, label-aware augmentation, mask interpolation and letterboxing
- **GANs and synthetic data** (entry level): generators and discriminators, mode collapse, conditional GANs, CycleGAN, the domain gap, shortcut learning, diffusion models
- **PyTorch essentials**: the training-step calls, train vs eval mode, `no_grad`, devices and MPS, Dataset and DataLoader, autograd, `state_dict`, safetensors
