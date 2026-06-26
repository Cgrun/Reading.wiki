# Neuroimaging Analysis: Deep Learning Methods

Deep learning methods for neuroimaging analysis, including CNNs, U-Net variants, Transformers, self-supervised learning, generative models, and foundation-model-inspired approaches.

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
