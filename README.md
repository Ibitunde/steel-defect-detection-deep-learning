# Steel Surface Defect Detection: How Well Do Models Transfer Between Mills?

Six ImageNet-pretrained CNNs and vision transformers classify defects in the NEU steel dataset at 98–100% test accuracy. That benchmark is close to saturated, so this project asks a harder question: how well do features learned on one mill's images carry over to another mill's defects (GC10-DET)?

**Main finding:** within-dataset accuracy does not predict transfer. Swin Transformer scores highest on NEU (100%), but ViT-Base/16 transfers best to GC10-DET with a frozen backbone (85.96% vs 83.37% for Swin and 80.99% for VGG16).

> **Note on the GC10-DET numbers.** The original GC10-DET run selected the best epoch, and stepped the learning-rate scheduler, on the test set. Those numbers are therefore optimistic. The notebook is being corrected to use a separate validation split, and the GC10-DET table will be updated after the re-run.

MSc Data Science final project, University of Hertfordshire, March 2026. Supervisor: Vito Graffagnino.

---

## Results

### NEU Surface Defect Database (6 classes, 360 test images)

| Model | Test accuracy | Parameters |
|-------|---------------|------------|
| Swin Transformer (Tiny) | 100.00% | 28M |
| ViT-Base/16 | 99.72% | 86M |
| VGG16 | 99.44% | 138M |
| MobileNetV3-Large | 99.44% | 4.2M |
| EfficientNetB0 | 99.17% | 5.3M |
| ResNet50 | 98.06% | 25M |

All models were trained once with seed 42. With 360 test images, one misclassified image moves accuracy by about 0.28 points, so the differences between the top five models are within one or two images.

MobileNetV3 matches VGG16's accuracy with 97% fewer parameters, which makes it the natural candidate for on-site, CPU-only inspection.

### Transfer to GC10-DET (10 classes, 463 test images)

Each model's NEU-trained backbone was frozen and a new classification head was trained on GC10-DET (a linear probe for Swin and ViT; a new MLP classifier for VGG16).

| Model | NEU accuracy | GC10-DET accuracy* |
|-------|--------------|--------------------|
| ViT-Base/16 | 99.72% | 85.96% |
| Swin Transformer | 100.00% | 83.37% |
| VGG16 | 99.44% | 80.99% |

\*Selected on the test set; see the note above. Corrected numbers to follow.

---

## Limitations

- **Single seed.** Each result comes from one training run. Differences of under one point should not be read as real.
- **Saturated benchmark.** NEU is small (1,800 images) and most modern models score above 98% on it, so it separates models poorly.
- **Transfer setting.** GC10-DET results use a trained head on frozen features, not zero-shot transfer. The two datasets have different class sets.
- **No deployment yet.** Models are evaluated offline in notebooks; latency and robustness on real production imagery have not been measured.

## Next steps

- Re-run GC10-DET with a validation split, over three seeds, and report mean ± standard deviation.
- Add zero-shot evaluation on the defect classes the two datasets share.
- Add Grad-CAM visualisations of correct and incorrect predictions.
- Export MobileNetV3 to ONNX, benchmark CPU latency, and serve it behind a small web demo.

---

## Method

| Setting | Value |
|---------|-------|
| Pretraining | ImageNet weights (torchvision) |
| Optimiser | Adam, learning rate 0.001 |
| Scheduler | ReduceLROnPlateau (patience 3, factor 0.5) |
| Batch size | 32 |
| Epochs | 25 (NEU), 20 (GC10-DET) |
| Augmentation | Random flips, rotation (±10°), ColorJitter |
| Image size | 224 × 224 |
| Seed | 42 |

**Data splits.** NEU: 70% train (1,260), 10% validation (180), 20% test (360). GC10-DET: 80% train (1,852), 20% test (463), stratified by class.

### Datasets

- **NEU Surface Defect Database.** 1,800 hot-rolled steel images, 6 classes: crazing, inclusion, patches, pitted surface, rolled-in scale, scratches. Song & Yan (2013), *Applied Surface Science*, 285, 858–864.
- **GC10-DET.** 2,315 images from steel production lines, 10 classes. Lv et al. (2020), *Sensors*, 20(6), 1562.

The datasets are not included in this repository. Download them from their original sources.

---

## Repository structure

```
steel-defect-detection-deep-learning/
├── notebooks/
│   ├── 01_Dataset_Organization.ipynb
│   ├── 02_VGG16_Training.ipynb
│   ├── 03_ResNet50_Training.ipynb
│   ├── 04_EfficientNetB0_Training.ipynb
│   ├── 05_MobileNetV3_Training.ipynb
│   ├── 06_ViT_Base16_Training.ipynb
│   ├── 07_Swin_Transformer_Training.ipynb
│   ├── 08_Comprehensive_Evaluation.ipynb
│   ├── 09_GC10_CrossDataset_Validation.ipynb
│   └── 10_Publication_Quality_Figures.ipynb
├── results/
│   └── figures/
├── requirements.txt
├── LICENSE
└── README.md
```

Notebook 08 writes `model_comparison.csv` and notebook 09 writes `gc10_crossdataset_comparison.csv` to the results folder on Google Drive. They are not committed here.

## How to run

The notebooks were written for Google Colab (NVIDIA T4 GPU) with data stored on Google Drive.

1. Download NEU and GC10-DET and upload them to Google Drive.
2. Update the path constants at the top of each notebook to match your Drive folders.
3. Run notebook 01 to organise the data, then notebooks 02–07 to train each model, 08 to evaluate, and 09 for the GC10-DET transfer experiment.

```bash
pip install -r requirements.txt
```

## Tech stack

PyTorch 2.x, torchvision, scikit-learn, pandas, NumPy, Matplotlib, seaborn, Google Colab.

## References

1. Song, K. & Yan, Y. (2013). A noise robust method based on completed local binary patterns for hot-rolled steel strip surface defects. *Applied Surface Science*, 285, 858–864. https://doi.org/10.1016/j.apsusc.2013.09.002
2. Lv, X., Duan, F., Jiang, J. J., Fu, X., & Gan, L. (2020). Deep metallic surface defect detection: The new benchmark and detection network. *Sensors*, 20(6), 1562. https://doi.org/10.3390/s20061562
3. Dosovitskiy, A., et al. (2021). An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. *ICLR 2021*.
4. Liu, Z., et al. (2021). Swin Transformer: Hierarchical Vision Transformer using Shifted Windows. *ICCV 2021*.
5. He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep Residual Learning for Image Recognition. *CVPR 2016*.
6. Tan, M. & Le, Q. (2019). EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks. *ICML 2019*.

## Licence

MIT. See [LICENSE](LICENSE).

## Author

Mayowa Ibitunde · [GitHub](https://github.com/Ibitunde)
