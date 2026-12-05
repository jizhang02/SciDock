# Courses

## Schools

- [201904] [INSA Lyon Spring School 2019](./Spring-School_Lyon_2019/) — Medical ultrasound exercises, dataset exploration, and segmentation notebooks.
- [202507] [RISE MICCAI Summer School 2025](./Summer-School_RISE_MICCAI_2025/) — Hands-on materials on diffusion models, graph neural networks, and uncertainty.

## Tutorial notebooks

- [202408] [Think Python](./tutorials/think_python.ipynb) — Python programming fundamentals and examples.
- [202408] [Deep Learning from Scratch](./tutorials/deep_learning_from_scratch.ipynb) — Builds neural network components in NumPy and uses them on MNIST.
- [202409] [Deep Neural Networks Marathon](./tutorials/dnn_marathon.ipynb) — Reviews major classification and segmentation architectures.
- [202409] [Classification and segmentation model libraries](./tutorials/models_cls_seg.ipynb) — Examples using timm and MONAI.
- [202409] [Parallel computing with PyTorch](./tutorials/parallel_computing.ipynb) — Notes on multi-GPU and distributed training.
- [202410] [Self-supervised learning](./tutorials/self_supervised_learning.ipynb) — A SimCLR example using Lightly.
- [202412] [Diffusion models](./tutorials/diffusion_model.ipynb) — Notes and code on denoising diffusion.
- [202608] [3D medical image preprocessing](./tutorials/med_image_process.ipynb) — Preprocessing examples for CT volumes in NIfTI format.

## File tree

```text
courses/
├── Spring-School_Lyon_2019/
│   ├── dlss_tp2/
│   │   ├── notebook_illustrations/
│   │   │   ├── convolution_layer.png
│   │   │   ├── inc_size.png
│   │   │   ├── u-net-architecture.png
│   │   │   └── us_seg_illustration.png
│   │   ├── sources/
│   │   │   ├── dataset.py
│   │   │   ├── evaluation.py
│   │   │   ├── metrics_and_losses.py
│   │   │   ├── model.py
│   │   │   └── utils.py
│   │   ├── notebook_floydhub.ipynb
│   │   └── presentation_CAMUS_dpss_2019.pdf
│   ├── TP3_modified/
│   │   ├── dlssus_additional_trainings.ipynb
│   │   ├── dlssus_conclusion.ipynb
│   │   ├── dlssus_data_exploration.ipynb
│   │   ├── dlssus_first_training.ipynb
│   │   ├── dlssus_floyd_setup.ipynb
│   │   ├── dlssus_intro.ipynb
│   │   ├── dlssus_main.ipynb
│   │   └── TP3.zip
│   ├── TP4/
│   │   ├── images_TP4/
│   │   │   ├── Figure1_SagittalAxialCoronal_small.png
│   │   │   └── TensorBoard.png
│   │   ├── tf_logs/
│   │   │   └── events.out.tfevents.1555685917.floydhub
│   │   ├── checkpoint
│   │   ├── dlss_tp4_pytorch.ipynb
│   │   ├── dlss_tp4_tensorflow(1).ipynb
│   │   ├── dlss_tp4_tensorflow.ipynb
│   │   ├── dlssus_additional_trainings.ipynb
│   │   ├── my_cnn_model.data-00000-of-00001
│   │   ├── my_cnn_model.index
│   │   ├── my_cnn_model.meta
│   │   ├── my_simple_Keras_model.h5
│   │   └── my_simple_Keras_weights.h5
│   ├── datasets.png
│   ├── ge-insa-lyon-datasets-camus-dataset-2.tar
│   ├── notebook_floydhub.ipynb
│   ├── notebook1_floydhub.ipynb
│   ├── README.md
│   └── TP1.zip
├── Summer-School_RISE_MICCAI_2025/
│   ├── 2d_ddpm_compare_schedulers.ipynb
│   ├── 2d_ddpm_tutorial.ipynb
│   ├── 2d_ldm_tutorial.ipynb
│   ├── Diffusion Models HandsOn.pdf
│   ├── GNN_Hands_on_MICCAI_RISE.ipynb
│   ├── good_practices_in_AI_notes.pdf
│   ├── README.md
│   └── UNCERTAINTY_RISE.ipynb
├── tutorials/
│   ├── figures/
│   │   ├── DDP.png
│   │   ├── dlscratch_affine.png
│   │   ├── dlscratch_andgate.png
│   │   ├── dlscratch_batchnorm.png
│   │   ├── dlscratch_cnn.png
│   │   ├── dlscratch_cnnlayer.png
│   │   ├── dlscratch_computegraph.png
│   │   ├── dlscratch_computegraphaffine.png
│   │   ├── dlscratch_computegraphaffinebatch.png
│   │   ├── dlscratch_computegraphapple.png
│   │   ├── dlscratch_computegraphchainrule.png
│   │   ├── dlscratch_computegraphchainrule1.png
│   │   ├── dlscratch_computegraphchainruleadd.png
│   │   ├── dlscratch_computegraphchainruleproduct.png
│   │   ├── dlscratch_computegraphcrossentropy.png
│   │   ├── dlscratch_computegraphrelu.png
│   │   ├── dlscratch_computegraphsigmoid.png
│   │   ├── dlscratch_computegraphsigmoidback.png
│   │   ├── dlscratch_computegraphsigmoidbacksimple.png
│   │   ├── dlscratch_computegraphsigmoidbacksimple1.png
│   │   ├── dlscratch_convolution.png
│   │   ├── dlscratch_convolution1featuremap.png
│   │   ├── dlscratch_convolution3channel.png
│   │   ├── dlscratch_convolutionbias.png
│   │   ├── dlscratch_convolutionfeaturemaps.png
│   │   ├── dlscratch_convolutionfeaturemapsbias.png
│   │   ├── dlscratch_convolutionfeaturemapsbiasbatch.png
│   │   ├── dlscratch_convolutionprocess.png
│   │   ├── dlscratch_convolutionprocess3channel.png
│   │   ├── dlscratch_dropout.png
│   │   ├── dlscratch_humanmldl.png
│   │   ├── dlscratch_img2col.png
│   │   ├── dlscratch_nn.png
│   │   ├── dlscratch_nn3layer.png
│   │   ├── dlscratch_nn3layer1.png
│   │   ├── dlscratch_nn3layer2.png
│   │   ├── dlscratch_nn3layer3.png
│   │   ├── dlscratch_nndot.png
│   │   ├── dlscratch_notandgate.png
│   │   ├── dlscratch_orgate.png
│   │   ├── dlscratch_orgatecor.png
│   │   ├── dlscratch_padding.png
│   │   ├── dlscratch_perceptron.png
│   │   ├── dlscratch_perceptronbias.png
│   │   ├── dlscratch_perceptronbiasact.png
│   │   ├── dlscratch_perceptronmulti.png
│   │   ├── dlscratch_pool.png
│   │   ├── dlscratch_poolflatten.png
│   │   ├── dlscratch_poolmax.png
│   │   ├── dlscratch_poolposition.png
│   │   ├── dlscratch_softmaxlayer.png
│   │   ├── dlscratch_stride.png
│   │   ├── dlscratch_tangent.png
│   │   ├── dlscratch_xorgate.png
│   │   ├── dlscratch_xorgateco.png
│   │   ├── dlscratch_xorgatecor.png
│   │   ├── dream_codeworld.jpg
│   │   ├── lena_gray.png
│   │   ├── lightly_overview.LICENSE
│   │   ├── lightly_overview.png
│   │   ├── resnet50.png
│   │   ├── transunet.png
│   │   ├── VGG16_networks.png
│   │   ├── vgg16model.png
│   │   ├── vit.png
│   │   └── vnet.png
│   ├── deep_learning_from_scratch.ipynb
│   ├── diffusion_model.ipynb
│   ├── dnn_marathon.ipynb
│   ├── med_image_process.ipynb
│   ├── models_cls_seg.ipynb
│   ├── parallel_computing.ipynb
│   ├── self_supervised_learning.ipynb
│   └── think_python.ipynb
└── README.md
```
