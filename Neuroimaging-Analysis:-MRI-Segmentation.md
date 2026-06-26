focus on brain structures, lesions, tumors, hippocampus-related anatomy, and deep learning-based volumetric segmentation.

---

# Classical and Atlas-Based MRI Segmentation

* **{Fischl02}** Bruce Fischl et al. *Whole Brain Segmentation: Automated Labeling of Neuroanatomical Structures in the Human Brain*. Neuron, 2002. `A foundational work for automated neuroanatomical labeling and whole-brain structural segmentation.`

* **{Ashburner05}** John Ashburner and Karl J. Friston. *Unified Segmentation*. NeuroImage, 2005. `Integrated tissue classification, bias correction, and spatial normalization into a unified MRI segmentation framework.`

* **{VanLeemput09}** Koen Van Leemput et al. *Automated Segmentation of Hippocampal Subfields from Ultra-High Resolution In Vivo MRI*. Hippocampus, 2009. `Important early work on automated hippocampal subfield segmentation from high-resolution MRI.`

* **{Iglesias15}** Juan Eugenio Iglesias et al. *A Computational Atlas of the Hippocampal Formation Using Ex Vivo, Ultra-High Resolution MRI: Application to Adaptive Segmentation of In Vivo MRI*. NeuroImage, 2015. `Introduced a detailed hippocampal formation atlas for adaptive segmentation of in vivo MRI.`

---

# Deep Learning-Based Biomedical Segmentation

* **{Ronneberger15}** Olaf Ronneberger, Philipp Fischer, Thomas Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI, 2015. `A foundational encoder-decoder architecture for biomedical image segmentation, especially influential for limited-data medical imaging tasks.`

* **{Milletari16}** Fausto Milletari, Nassir Navab, Seyed-Ahmad Ahmadi. *V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation*. 3DV, 2016. `Extended fully convolutional segmentation to volumetric medical images and introduced a Dice-based objective.`

* **{Cicek16}** Özgün Çiçek et al. *3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation*. MICCAI, 2016. `Extended U-Net to 3D volumetric biomedical image segmentation, highly relevant to brain MRI analysis.`

* **{Isensee21}** Fabian Isensee et al. *nnU-Net: A Self-Configuring Method for Deep Learning-Based Biomedical Image Segmentation*. Nature Methods, 2021. `Showed that carefully self-configured U-Net pipelines can achieve strong segmentation performance across diverse biomedical tasks.`

---

# Brain Tumor and Lesion Segmentation

* **{Pereira16}** Sérgio Pereira et al. *Brain Tumor Segmentation Using Convolutional Neural Networks in MRI Images*. IEEE Transactions on Medical Imaging, 2016. `An influential early CNN-based approach for brain tumor segmentation in MRI.`

* **{Havaei17}** Mohammad Havaei et al. *Brain Tumor Segmentation with Deep Neural Networks*. Medical Image Analysis, 2017. `Used deep neural networks for brain tumor segmentation and helped establish CNN-based MRI segmentation pipelines.`

* **{Kamnitsas17}** Konstantinos Kamnitsas et al. *Efficient Multi-Scale 3D CNN with Fully Connected CRF for Accurate Brain Lesion Segmentation*. Medical Image Analysis, 2017. `Introduced a multi-scale 3D CNN framework for brain lesion segmentation, often associated with DeepMedic-style methods.`

---

# Neuroanatomical Segmentation

* **{Wachinger18}** Christian Wachinger et al. *DeepNAT: Deep Convolutional Neural Network for Segmenting Neuroanatomy*. NeuroImage, 2018. `Applied deep CNNs to automated neuroanatomical segmentation.`

* **{Roy19}** Abhijit Guha Roy et al. *QuickNAT: A Fully Convolutional Network for Quick and Accurate Segmentation of Neuroanatomy*. NeuroImage, 2019. `Proposed a fast fully convolutional method for neuroanatomical segmentation.`

* **{Fischl02}** Bruce Fischl et al. *Whole Brain Segmentation: Automated Labeling of Neuroanatomical Structures in the Human Brain*. Neuron, 2002. `Remains important for understanding automated labeling of subcortical and cortical neuroanatomical structures.`

---

# Transformer and Foundation Model Directions

* **{Hatamizadeh22}** Ali Hatamizadeh et al. *UNETR: Transformers for 3D Medical Image Segmentation*. WACV, 2022. `Introduced a Transformer-based encoder with a U-Net-like decoder for 3D medical image segmentation.`

* **{Tang22}** Yucheng Tang et al. *Self-Supervised Pre-Training of Swin Transformers for 3D Medical Image Analysis*. CVPR, 2022. `Connected self-supervised learning, Swin Transformers, and 3D medical image representation learning.`

* **{Kirillov23}** Alexander Kirillov et al. *Segment Anything*. ICCV, 2023. `Introduced a promptable segmentation foundation model, relevant for thinking about general-purpose segmentation in medical imaging.`

* **{Ma24}** Jun Ma et al. *Segment Anything in Medical Images*. Nature Communications, 2024. `Adapted the Segment Anything framework toward medical image segmentation scenarios.`
