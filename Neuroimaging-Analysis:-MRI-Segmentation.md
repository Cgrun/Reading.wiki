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

---

# Personal Research Connection

* **{Ronneberger15}** U-Net and **{Cicek16}** 3D U-Net are directly connected to my hippocampus MRI segmentation background.
* **{VanLeemput09}** and **{Iglesias15}** are important for understanding hippocampal subfield segmentation and anatomical priors.
* **{Isensee21}** nnU-Net is useful for understanding why strong biomedical segmentation systems depend on robust pipelines, not only novel architectures.
* **{Hatamizadeh22}** UNETR and **{Tang22}** Swin-based pretraining connect segmentation with representation learning.
* **{Kirillov23}** and **{Ma24}** are useful for tracking the foundation model direction in segmentation.

My current priority is to understand how reliable anatomical representations, segmentation architectures, and self-supervised pretraining can improve brain MRI segmentation.

---

# Neuroimaging Analysis: Brain Decoding and Representation

This page collects selected papers on brain decoding, neural representation analysis, visual reconstruction, semantic mapping, and the connection between neuroimaging signals and machine learning representations.

---

# Multi-Voxel Pattern Analysis and Brain Representation

* **{Haxby01}** James V. Haxby et al. *Distributed and Overlapping Representations of Faces and Objects in Ventral Temporal Cortex*. Science, 2001. `A landmark paper showing that distributed patterns of brain activity can represent visual object categories.`

* **{Norman06}** Kenneth A. Norman et al. *Beyond Mind-Reading: Multi-Voxel Pattern Analysis of fMRI Data*. Trends in Cognitive Sciences, 2006. `Popularized MVPA as a framework for decoding information from distributed brain activity patterns.`

* **{Haynes06}** John-Dylan Haynes and Geraint Rees. *Decoding Mental States from Brain Activity in Humans*. Nature Reviews Neuroscience, 2006. `A major review on decoding mental states and cognitive representations from human brain activity.`

---

# Visual Encoding and Decoding

* **{Kay08}** Kendrick N. Kay et al. *Identifying Natural Images from Human Brain Activity*. Nature, 2008. `Demonstrated that natural images can be identified from human brain activity using encoding models.`

* **{Naselaris09}** Thomas Naselaris et al. *Bayesian Reconstruction of Natural Images from Human Brain Activity*. Neuron, 2009. `Used Bayesian reconstruction to infer visual images from measured brain activity.`

* **{Nishimoto11}** Shinji Nishimoto et al. *Reconstructing Visual Experiences from Brain Activity Evoked by Natural Movies*. Current Biology, 2011. `A milestone paper in reconstructing dynamic visual experiences from brain activity evoked by natural movies.`

* **{Horikawa17}** Tomoyasu Horikawa and Yukiyasu Kamitani. *Generic Decoding of Seen and Imagined Objects Using Hierarchical Visual Features*. Nature Communications, 2017. `Connected hierarchical visual features from deep networks with decoding seen and imagined objects from brain activity.`

---

# Semantic Representation and Naturalistic Stimuli

* **{Huth16}** Alexander G. Huth et al. *Natural Speech Reveals the Semantic Maps that Tile Human Cerebral Cortex*. Nature, 2016. `Mapped semantic representations across the cortex using natural speech stimuli.`

* **{Nastase20}** Samuel A. Nastase et al. *Narratives: fMRI Data for Evaluating Models of Naturalistic Language Comprehension*. Scientific Data, 2020. `Provided a useful dataset for studying brain responses to naturalistic language and narrative stimuli.`

* **{Schrimpf21}** Martin Schrimpf et al. *The Neural Architecture of Language: Integrative Modeling Converges on Predictive Processing*. PNAS, 2021. `Compared language models with brain responses and connected computational language representations with neural data.`

---

# Deep Learning and Brain Reconstruction

* **{Güçlü15}** Umut Güçlü and Marcel A. J. van Gerven. *Deep Neural Networks Reveal a Gradient in the Complexity of Neural Representations across the Ventral Stream*. Journal of Neuroscience, 2015. `Showed that layers of deep neural networks align with representational complexity across the visual cortical hierarchy.`

* **{Yamins14}** Daniel L. K. Yamins et al. *Performance-Optimized Hierarchical Models Predict Neural Responses in Higher Visual Cortex*. PNAS, 2014. `Connected high-performing hierarchical visual models with neural responses in visual cortex.`

* **{Wen18}** Haiguang Wen et al. *Neural Encoding and Decoding with Deep Learning for Dynamic Natural Vision*. Cerebral Cortex, 2018. `Used deep learning models for encoding and decoding brain responses to dynamic natural visual stimuli.`

* **{Takagi23}** Yu Takagi and Shinji Nishimoto. *High-Resolution Image Reconstruction with Latent Diffusion Models from Human Brain Activity*. CVPR, 2023. `Connected modern latent diffusion models with fMRI-based high-resolution image reconstruction.`

* **{Ozcelik23}** Furkan Ozcelik and Rufin VanRullen. *Natural Scene Reconstruction from fMRI Signals Using Generative Latent Diffusion*. Scientific Reports, 2023. `Used latent diffusion-based generative modelling for reconstructing natural scenes from fMRI signals.`

---

# Personal Research Connection

* **{Nishimoto11}** is closely related to natural movie reconstruction from brain activity.
* **{Kay08}** and **{Naselaris09}** are useful for understanding classical visual encoding and image reconstruction.
* **{Güçlü15}** and **{Yamins14}** connect deep visual representations with neural representations.
* **{Takagi23}** and **{Ozcelik23}** connect modern generative models with brain decoding and reconstruction.
* This page is relevant to representation learning for neural and biomedical data, especially when connecting visual models with brain activity.

My current priority is to understand how learned visual representations, generative models, and neural decoding methods can be connected in a reliable and interpretable way.

---

# Neuroimaging Analysis: Atlases, Registration, and Morphometry

This page collects selected papers on brain atlases, anatomical parcellation, image registration, spatial normalization, cortical surface analysis, and morphometric analysis.

---

# Brain Atlases and Standard Spaces

* **{Talairach88}** Jean Talairach and Pierre Tournoux. *Co-planar Stereotaxic Atlas of the Human Brain*. Thieme, 1988. `A classic stereotaxic atlas that strongly influenced coordinate-based neuroimaging analysis.`

* **{Collins94}** D. Louis Collins et al. *Automatic 3D Intersubject Registration of MR Volumetric Data in Standardized Talairach Space*. Journal of Computer Assisted Tomography, 1994. `An important early work on automatic 3D intersubject registration into standardized brain space.`

* **{Mazziotta01}** John C. Mazziotta et al. *A Probabilistic Atlas and Reference System for the Human Brain: International Consortium for Brain Mapping*. Philosophical Transactions of the Royal Society B, 2001. `Introduced the ICBM probabilistic atlas framework for standardized human brain mapping.`

* **{Fonov11}** Vladimir Fonov et al. *Unbiased Average Age-Appropriate Atlases for Pediatric Studies*. NeuroImage, 2011. `Provided age-appropriate brain atlas resources, important for developmental neuroimaging studies.`

---

# Anatomical Parcellation

* **{Tzourio-Mazoyer02}** Nathalie Tzourio-Mazoyer et al. *Automated Anatomical Labeling of Activations in SPM Using a Macroscopic Anatomical Parcellation of the MNI MRI Single-Subject Brain*. NeuroImage, 2002. `Introduced the AAL atlas, a widely used anatomical parcellation for neuroimaging studies.`

* **{Desikan06}** Rahul S. Desikan et al. *An Automated Labeling System for Subdividing the Human Cerebral Cortex on MRI Scans into Gyral Based Regions of Interest*. NeuroImage, 2006. `Introduced a widely used gyral-based cortical parcellation system for MRI analysis.`

* **{Destrieux10}** Christophe Destrieux et al. *Automatic Parcellation of Human Cortical Gyri and Sulci Using Standard Anatomical Nomenclature*. NeuroImage, 2010. `Provided a detailed cortical parcellation based on sulcal and gyral anatomy.`

* **{Glasser16}** Matthew F. Glasser et al. *A Multi-modal Parcellation of Human Cerebral Cortex*. Nature, 2016. `Proposed a multimodal cortical parcellation using structural, functional, and connectivity information.`

---

# Registration and Spatial Normalization

* **{Jenkinson02}** Mark Jenkinson, Peter Bannister, Michael Brady, Stephen Smith. *Improved Optimization for the Robust and Accurate Linear Registration and Motion Correction of Brain Images*. NeuroImage, 2002. `Presented robust linear registration and motion correction methods used in FSL.`

* **{Ashburner07}** John Ashburner. *A Fast Diffeomorphic Image Registration Algorithm*. NeuroImage, 2007. `Introduced DARTEL, an influential diffeomorphic registration method for structural MRI analysis.`

* **{Avants08}** Brian B. Avants et al. *Symmetric Diffeomorphic Image Registration with Cross-Correlation: Evaluating Automated Labeling of Elderly and Neurodegenerative Brain*. Medical Image Analysis, 2008. `Introduced SyN-style symmetric diffeomorphic registration, influential in ANTs and deformable brain image registration.`

* **{Klein09}** Arno Klein et al. *Evaluation of 14 Nonlinear Deformation Algorithms Applied to Human Brain MRI Registration*. NeuroImage, 2009. `Compared major nonlinear registration algorithms and provided an important benchmark for brain MRI registration.`

---

# Morphometry and Structural Analysis

* **{Ashburner00}** John Ashburner and Karl J. Friston. *Voxel-Based Morphometry—The Methods*. NeuroImage, 2000. `A foundational methodological paper for voxel-wise analysis of structural brain differences.`

* **{Good01}** Catriona D. Good et al. *A Voxel-Based Morphometric Study of Ageing in 465 Normal Adult Human Brains*. NeuroImage, 2001. `An influential application of voxel-based morphometry to brain ageing.`

* **{Dale99}** Anders M. Dale, Bruce Fischl, Martin I. Sereno. *Cortical Surface-Based Analysis I: Segmentation and Surface Reconstruction*. NeuroImage, 1999. `A foundational paper for cortical surface reconstruction and surface-based neuroimaging analysis.`

* **{Fischl99}** Bruce Fischl, Martin I. Sereno, Anders M. Dale. *Cortical Surface-Based Analysis II: Inflation, Flattening, and a Surface-Based Coordinate System*. NeuroImage, 1999. `Introduced surface-based coordinate systems and visualization methods for cortical analysis.`

* **{Fischl04}** Bruce Fischl. *Automatically Parcellating the Human Cerebral Cortex*. Cerebral Cortex, 2004. `Important work for automated cortical parcellation and FreeSurfer-style anatomical analysis.`

---

# Personal Research Connection

* Brain MRI segmentation depends heavily on atlas construction, registration, anatomical labeling, and morphometric analysis.
* **{Fischl02}**, **{Dale99}**, and **{Fischl04}** help explain how anatomical structures are represented and labeled in structural MRI.
* **{Ashburner05}**, **{Ashburner07}**, and **{Avants08}** are important for understanding normalization and deformable registration.
* **{Iglesias15}** from the MRI segmentation page is closely connected to atlas-based hippocampal segmentation.

My current priority is to understand how anatomical priors, atlas-based methods, and registration pipelines can support reliable representation learning for neuroimaging segmentation.

---

# Neuroimaging Analysis: Deep Learning Methods

This page collects selected deep learning methods for neuroimaging analysis, including CNNs, U-Net variants, Transformers, self-supervised learning, generative models, and foundation-model-inspired approaches.

---

# CNNs and U-Net-Based Methods

* **{Ronneberger15}** Olaf Ronneberger, Philipp Fischer, Thomas Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI, 2015. `A foundational architecture for biomedical image segmentation and many later neuroimaging segmentation pipelines.`

* **{Cicek16}** Özgün Çiçek et al. *3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation*. MICCAI, 2016. `Extended U-Net to 3D volumetric segmentation, directly relevant to MRI analysis.`

* **{Milletari16}** Fausto Milletari, Nassir Navab, Seyed-Ahmad Ahmadi. *V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation*. 3DV, 2016. `Introduced a volumetric segmentation network with a Dice-based objective.`

* **{Kamnitsas17}** Konstantinos Kamnitsas et al. *Efficient Multi-Scale 3D CNN with Fully Connected CRF for Accurate Brain Lesion Segmentation*. Medical Image Analysis, 2017. `Used multi-scale 3D CNNs for accurate brain lesion segmentation.`

* **{Isensee21}** Fabian Isensee et al. *nnU-Net: A Self-Configuring Method for Deep Learning-Based Biomedical Image Segmentation*. Nature Methods, 2021. `Showed the strength of robust, self-configuring U-Net pipelines across biomedical segmentation tasks.`

---

# Transformers for Medical and Neuroimaging Analysis

* **{Chen21}** Jieneng Chen et al. *TransUNet: Transformers Make Strong Encoders for Medical Image Segmentation*. arXiv, 2021. `Combined CNN-style decoding with Transformer-based encoding for medical image segmentation.`

* **{Hatamizadeh22}** Ali Hatamizadeh et al. *UNETR: Transformers for 3D Medical Image Segmentation*. WACV, 2022. `Introduced a Transformer encoder for 3D medical image segmentation with a U-Net-like decoding path.`

* **{Cao21}** Hu Cao et al. *Swin-Unet: Unet-like Pure Transformer for Medical Image Segmentation*. arXiv, 2021. `Adapted Swin Transformer ideas into a U-Net-like architecture for medical image segmentation.`

* **{Tang22}** Yucheng Tang et al. *Self-Supervised Pre-Training of Swin Transformers for 3D Medical Image Analysis*. CVPR, 2022. `Connected self-supervised pretraining and Swin Transformers for 3D medical image representation learning.`

---

# Self-Supervised and Contrastive Learning

* **{Taleb20}** Aiham Taleb et al. *3D Self-Supervised Methods for Medical Imaging*. NeurIPS, 2020. `Explored self-supervised learning tasks for 3D medical imaging representations.`

* **{Zhou21}** Zongwei Zhou et al. *Models Genesis: Generic Autodidactic Models for 3D Medical Image Analysis*. Medical Image Analysis, 2021. `Proposed self-supervised pretraining for 3D medical image analysis across tasks.`

* **{Chen20}** Ting Chen et al. *A Simple Framework for Contrastive Learning of Visual Representations*. ICML, 2020. `SimCLR is not neuroimaging-specific, but it is foundational for contrastive visual representation learning.`

* **{He20}** Kaiming He et al. *Momentum Contrast for Unsupervised Visual Representation Learning*. CVPR, 2020. `MoCo introduced momentum contrast for unsupervised visual representation learning.`

* **{Azizi21}** Shekoofeh Azizi et al. *Big Self-Supervised Models Advance Medical Image Classification*. ICCV, 2021. `Showed that large-scale self-supervised learning can improve medical image classification performance.`

---

# Generative Models and Brain Reconstruction

* **{Kingma13}** Diederik P. Kingma and Max Welling. *Auto-Encoding Variational Bayes*. ICLR, 2014. `A foundational probabilistic latent representation learning framework.`

* **{Goodfellow14}** Ian Goodfellow et al. *Generative Adversarial Nets*. NeurIPS, 2014. `Introduced adversarial learning for generative modelling.`

* **{Rombach22}** Robin Rombach et al. *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR, 2022. `Latent diffusion is important for modern high-resolution image generation and brain reconstruction work.`

* **{Takagi23}** Yu Takagi and Shinji Nishimoto. *High-Resolution Image Reconstruction with Latent Diffusion Models from Human Brain Activity*. CVPR, 2023. `Applied latent diffusion models to reconstruct images from human brain activity.`

---

# Foundation Models for Segmentation

* **{Kirillov23}** Alexander Kirillov et al. *Segment Anything*. ICCV, 2023. `Introduced a promptable foundation model for general image segmentation.`

* **{Ma24}** Jun Ma et al. *Segment Anything in Medical Images*. Nature Communications, 2024. `Adapted the Segment Anything direction toward medical image segmentation.`

* **{Moor23}** Michael Moor et al. *Foundation Models for Generalist Medical Artificial Intelligence*. Nature, 2023. `Discussed the movement toward generalist medical AI systems and foundation models.`

---

# Reviews and Surveys

* **{Litjens17}** Geert Litjens et al. *A Survey on Deep Learning in Medical Image Analysis*. Medical Image Analysis, 2017. `A broad survey of deep learning methods across medical image analysis tasks.`

* **{Shen17}** Dinggang Shen, Guorong Wu, Heung-Il Suk. *Deep Learning in Medical Image Analysis*. Annual Review of Biomedical Engineering, 2017. `A major review summarizing deep learning methods in medical image analysis.`

* **{Akkus17}** Zeynettin Akkus et al. *Deep Learning for Brain MRI Segmentation: State of the Art and Future Directions*. Journal of Digital Imaging, 2017. `A focused review on deep learning for brain MRI segmentation.`

* **{Lundervold19}** Alexander S. Lundervold and Arvid Lundervold. *An Overview of Deep Learning in Medical Imaging Focusing on MRI*. Zeitschrift für Medizinische Physik, 2019. `A useful MRI-focused review of deep learning methods in medical imaging.`
