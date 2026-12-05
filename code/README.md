# Code

## Code index

- [201811] [Classical image segmentation](./segmentation-mip/) — Thresholding, active contours, and graph-based methods.
- [201904] [Deep learning segmentation](./segmentation-dl/) — U-Net, DenseNet-FCN, and V-Net implementations.
- [202004] [Cardiac image preprocessing](./cardiac-dataset-preprocess/) — Crop, select, and augment cardiac image slices.
- [202104] [Python utilities](./utils/) — File I/O, image processing, metrics, and plotting.
- [202408] [MNIST loader](./utils/dataset_minist.py) — Download and prepare MNIST data.
- [202409] [C/C++ examples](./c%2B%2B/) — Basic C helpers and a Makefile.


## File tree

```text
code/
├── c++/
│   ├── libhelper.c
│   ├── libhelper.h
│   └── Makefile
├── cardiac-dataset-preprocess/
│   ├── BoundingBox.py
│   ├── Champ_train.txt
│   ├── Cropping.py
│   ├── cropping_target.py
│   ├── data_augmentation.py
│   ├── FindBoundingbox.py
│   ├── grid search.py
│   ├── metrics_acdc.py
│   ├── reading_slicese.py
│   ├── ReadMe.md
│   ├── slice_selection.py
│   └── UnifyingSlices.py
├── segmentation-dl/
│   ├── densenetfcn/
│   │   ├── data.py
│   │   ├── densenet_fc.py
│   │   ├── readme.md
│   │   └── utils.py
│   ├── u-net/
│   │   ├── binary.py
│   │   ├── data.py
│   │   ├── image preprocess.py
│   │   ├── loss.py
│   │   ├── main.py
│   │   ├── metrics.py
│   │   ├── model1.py
│   │   ├── model2.py
│   │   ├── ModelPara_load.py
│   │   ├── predict.py
│   │   ├── weighted_binary_crossentropy.py
│   │   └── Weighted_hausdorff_distance.py
│   └── vnet.py
├── segmentation-mip/
│   ├── data/
│   │   ├── Andbru.nii.gz
│   │   ├── CONTOUR.nii.gz
│   │   ├── contour_axial.png
│   │   ├── contour_coronal.png
│   │   ├── contour_sagittal.png
│   │   ├── gourd.bmp
│   │   ├── GT.nii.gz
│   │   ├── GT_axial.png
│   │   ├── GT_coronal.png
│   │   ├── GT_sagittal.png
│   │   ├── gt1.png
│   │   ├── gt2.png
│   │   ├── gt3.png
│   │   ├── marked2_v2.jpg
│   │   ├── original2_v1.jpg
│   │   ├── skin1.jpg
│   │   ├── skin2.jpg
│   │   ├── skin3.jpg
│   │   ├── verbe_axial.png
│   │   ├── verbe_coronal.png
│   │   └── verbe_sagittal.png
│   ├── Active Contour Model.py
│   ├── Active Contour.py
│   ├── chan-vese model.py
│   ├── chanvese.py
│   ├── Chan-Vese.py
│   ├── Clustering_K-Means.py
│   ├── Code_Eval.ipynb
│   ├── Dice.py
│   ├── drlse_algo.py
│   ├── Edge_Canny_operator.py
│   ├── Edge_Laplacian-gauss_operator.py
│   ├── Energy_ActiveContour_FastMarching.py
│   ├── Energy_ActiveContour_Levelset.py
│   ├── Energy_ActiveContour_SNAKE.py
│   ├── evaluation method.py
│   ├── Grab Cut.py
│   ├── GrabCut.cpp
│   ├── Graph Cuts.py
│   ├── Graph_GrabCut.py
│   ├── Graph_GraphCut.py
│   ├── Graph_MarkovRandomFields.py
│   ├── Graph_Random walk.py
│   ├── level set cv.py
│   ├── morphologysnake.py
│   ├── ReadMe.md
│   ├── Region_SeededRegionGrowing.py
│   ├── Region_Watershed.py
│   ├── SeededRegionGrowing.py
│   ├── SegmentationEvaluation.py
│   ├── snake.py
│   └── Threshold_Otsu.py
├── utils/
│   ├── dataset_minist.py
│   ├── file_csv.py
│   ├── file_h5.py
│   ├── file_mat.py
│   ├── file_npy.py
│   ├── file_tiff.py
│   ├── image_enhence.py
│   ├── image_HC_para.py
│   ├── image_NIQE.py
│   ├── image_process.py
│   ├── image_reading.py
│   ├── image_seg_evaluation.py
│   ├── lib_binary.py
│   ├── lib_timm_model_names.ipynb
│   ├── plots_analysis.py
│   ├── plots_curvefromcsv.py
│   ├── plots_curvefromjson.py
│   ├── plots_errorbar.py
│   ├── plots_myplots.ipynb
│   ├── plots_softmax_sigmoid.py
│   ├── stats_memory_usage.py
│   ├── stats_pvalue.py
│   └── stats_tsne_cardiac.py
└── README.md
```
