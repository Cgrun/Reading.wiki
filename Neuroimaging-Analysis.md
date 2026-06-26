This page collects selected milestone papers, methods, software papers, and deep learning works in neuroimaging analysis. The focus is on MRI / fMRI analysis, brain atlas construction, registration, segmentation, diffusion MRI, functional connectivity, and learning-based neuroimage representation.

---

# Neuroimaging Overview

* **{Ogawa90}** Seiji Ogawa, Tso-Ming Lee, Arno R. Kay, David W. Tank. *Brain Magnetic Resonance Imaging with Contrast Dependent on Blood Oxygenation*. PNAS, 1990. `One of the foundational papers behind BOLD fMRI, connecting blood oxygenation contrast with brain activity measurement.`

* **{Kwong92}** Kenneth K. Kwong et al. *Dynamic Magnetic Resonance Imaging of Human Brain Activity During Primary Sensory Stimulation*. PNAS, 1992. `A landmark early fMRI paper showing that MRI can dynamically measure human brain activity during sensory stimulation.`

* **{Friston94}** Karl J. Friston et al. *Statistical Parametric Maps in Functional Imaging: A General Linear Approach*. Human Brain Mapping, 1994. `Introduced the statistical parametric mapping framework that became central to fMRI data analysis.`

* **{Cox96}** Robert W. Cox. *AFNI: Software for Analysis and Visualization of Functional Magnetic Resonance Neuroimages*. Computers and Biomedical Research, 1996. `Introduced AFNI, one of the major software platforms for fMRI analysis and visualization.`

* **{Smith04}** Stephen M. Smith et al. *Advances in Functional and Structural MR Image Analysis and Implementation as FSL*. NeuroImage, 2004. `Presented FSL as a widely used toolkit for structural and functional MRI analysis.`

* **{Esteban19}** Oscar Esteban et al. *fMRIPrep: A Robust Preprocessing Pipeline for Functional MRI*. Nature Methods, 2019. `Introduced a standardized and reproducible preprocessing pipeline for fMRI data.`

---

# Brain Atlases, Parcellation, and Anatomical Mapping

* **{Talairach88}** Jean Talairach and Pierre Tournoux. *Co-planar Stereotaxic Atlas of the Human Brain*. Thieme, 1988. `A classic stereotaxic atlas that strongly influenced coordinate-based neuroimaging analysis.`

* **{Collins94}** D. Louis Collins et al. *Automatic 3D Intersubject Registration of MR Volumetric Data in Standardized Talairach Space*. Journal of Computer Assisted Tomography, 1994. `Important early work on automatic 3D MRI registration into standardized brain space.`

* **{Mazziotta01}** John C. Mazziotta et al. *A Probabilistic Atlas and Reference System for the Human Brain: International Consortium for Brain Mapping*. Philosophical Transactions of the Royal Society B, 2001. `Introduced the ICBM probabilistic atlas framework for standardizing human brain mapping.`

* **{Tzourio-Mazoyer02}** Nathalie Tzourio-Mazoyer et al. *Automated Anatomical Labeling of Activations in SPM Using a Macroscopic Anatomical Parcellation of the MNI MRI Single-Subject Brain*. NeuroImage, 2002. `Introduced the AAL atlas, a widely used anatomical parcellation for neuroimaging studies.`

* **{Desikan06}** Rahul S. Desikan et al. *An Automated Labeling System for Subdividing the Human Cerebral Cortex on MRI Scans into Gyral Based Regions of Interest*. NeuroImage, 2006. `Introduced a widely used cortical parcellation system for MRI-based anatomical analysis.`

* **{Glasser16}** Matthew F. Glasser et al. *A Multi-modal Parcellation of Human Cerebral Cortex*. Nature, 2016. `Proposed a multimodal cortical parcellation using structural, functional, and connectivity information.`

---

# Structural MRI, Registration, and Morphometry

* **{Ashburner00}** John Ashburner and Karl J. Friston. *Voxel-Based Morphometry—The Methods*. NeuroImage, 2000. `A foundational methodological paper for voxel-wise analysis of structural brain differences.`

* **{Smith02}** Stephen M. Smith. *Fast Robust Automated Brain Extraction*. Human Brain Mapping, 2002. `Introduced BET, a widely used method for brain extraction from MRI images.`

* **{Jenkinson02}** Mark Jenkinson, Peter Bannister, Michael Brady, Stephen Smith. *Improved Optimization for the Robust and Accurate Linear Registration and Motion Correction of Brain Images*. NeuroImage, 2002. `Presented robust linear registration and motion correction methods used in FSL.`

* **{Ashburner05}** John Ashburner and Karl J. Friston. *Unified Segmentation*. NeuroImage, 2005. `Integrated tissue classification, bias correction, and spatial normalization into a unified MRI segmentation framework.`

* **{Ashburner07}** John Ashburner. *A Fast Diffeomorphic Image Registration Algorithm*. NeuroImage, 2007. `Introduced DARTEL, an influential diffeomorphic registration method for structural MRI analysis.`

* **{Avants08}** Brian B. Avants et al. *Symmetric Diffeomorphic Image Registration with Cross-Correlation: Evaluating Automated Labeling of Elderly and Neurodegenerative Brain*. Medical Image Analysis, 2008. `Introduced SyN-style diffeomorphic registration, influential in ANTs and deformable brain image registration.`

* **{Dale99}** Anders M. Dale, Bruce Fischl, Martin I. Sereno. *Cortical Surface-Based Analysis I: Segmentation and Surface Reconstruction*. NeuroImage, 1999. `A foundational paper for cortical surface reconstruction and surface-based neuroimaging analysis.`

* **{Fischl02}** Bruce Fischl et al. *Whole Brain Segmentation: Automated Labeling of Neuroanatomical Structures in the Human Brain*. Neuron, 2002. `Introduced automated neuroanatomical labeling methods that became central to FreeSurfer-style structural MRI analysis.`

---

# Functional Connectivity and Resting-State fMRI

* **{Biswal95}** Bharat Biswal et al. *Functional Connectivity in the Motor Cortex of Resting Human Brain Using Echo-Planar MRI*. Magnetic Resonance in Medicine, 1995. `A landmark resting-state fMRI paper showing spontaneous low-frequency correlations in motor cortex.`

* **{Greicius03}** Michael D. Greicius et al. *Functional Connectivity in the Resting Brain: A Network Analysis of the Default Mode Hypothesis*. PNAS, 2003. `Important early work linking resting-state fMRI connectivity to the default mode network.`

* **{Fox05}** Michael D. Fox et al. *The Human Brain Is Intrinsically Organized into Dynamic, Anticorrelated Functional Networks*. PNAS, 2005. `Showed large-scale anticorrelated functional networks in resting human brain activity.`

* **{Smith09}** Stephen M. Smith et al. *Correspondence of the Brain's Functional Architecture During Activation and Rest*. PNAS, 2009. `Showed strong correspondence between task-evoked networks and resting-state functional networks.`

* **{Power11}** Jonathan D. Power et al. *Functional Network Organization of the Human Brain*. Neuron, 2011. `Presented a large-scale network organization of the human brain based on functional connectivity.`

* **{VanEssen13}** David C. Van Essen et al. *The WU-Minn Human Connectome Project: An Overview*. NeuroImage, 2013. `Introduced the Human Connectome Project as a major resource for high-quality multimodal neuroimaging data.`

---

# Diffusion MRI and White Matter Connectivity

* **{Basser94}** Peter J. Basser, James Mattiello, Denis LeBihan. *MR Diffusion Tensor Spectroscopy and Imaging*. Biophysical Journal, 1994. `Introduced diffusion tensor imaging as a framework for measuring tissue diffusion directionality.`

* **{Mori99}** Susumu Mori et al. *Three-Dimensional Tracking of Axonal Projections in the Brain by Magnetic Resonance Imaging*. Annals of Neurology, 1999. `An early landmark paper on diffusion MRI tractography for mapping white matter pathways.`

* **{Behrens03}** Timothy E. J. Behrens et al. *Characterization and Propagation of Uncertainty in Diffusion-Weighted MR Imaging*. Magnetic Resonance in Medicine, 2003. `Important work on probabilistic tractography and uncertainty modelling in diffusion MRI.`

* **{Smith06}** Stephen M. Smith et al. *Tract-Based Spatial Statistics: Voxelwise Analysis of Multi-Subject Diffusion Data*. NeuroImage, 2006. `Introduced TBSS, a widely used method for group analysis of diffusion MRI data.`

* **{Tournier19}** J-Donald Tournier et al. *MRtrix3: A Fast, Flexible and Open Software Framework for Medical Image Processing and Visualisation*. NeuroImage, 2019. `Presented MRtrix3, a major software framework for diffusion MRI analysis and tractography.`

---

# Deep Learning for Neuroimaging Segmentation

* **{Ronneberger15}** Olaf Ronneberger, Philipp Fischer, Thomas Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI, 2015. `A foundational encoder-decoder architecture for biomedical image segmentation, strongly relevant to neuroimaging segmentation.`

* **{Milletari16}** Fausto Milletari, Nassir Navab, Seyed-Ahmad Ahmadi. *V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation*. 3DV, 2016. `Extended fully convolutional segmentation to volumetric medical images using a Dice-based objective.`

* **{Cicek16}** Özgün Çiçek et al. *3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation*. MICCAI, 2016. `Extended U-Net to 3D volumetric biomedical image segmentation with sparse annotation.`

* **{Pereira16}** Sérgio Pereira et al. *Brain Tumor Segmentation Using Convolutional Neural Networks in MRI Images*. IEEE Transactions on Medical Imaging, 2016. `An early influential CNN-based method for brain tumor segmentation in MRI.`

* **{Havaei17}** Mohammad Havaei et al. *Brain Tumor Segmentation with Deep Neural Networks*. Medical Image Analysis, 2017. `A major deep learning paper for MRI brain tumor segmentation using multi-pathway CNNs.`

* **{Kamnitsas17}** Konstantinos Kamnitsas et al. *Efficient Multi-Scale 3D CNN with Fully Connected CRF for Accurate Brain Lesion Segmentation*. Medical Image Analysis, 2017. `Introduced DeepMedic-style multi-scale 3D CNN segmentation for brain lesions.`

* **{Wachinger18}** Christian Wachinger et al. *DeepNAT: Deep Convolutional Neural Network for Segmenting Neuroanatomy*. NeuroImage, 2018. `Used deep CNNs for automated neuroanatomical segmentation.`

* **{Roy19}** Abhijit Guha Roy et al. *QuickNAT: A Fully Convolutional Network for Quick and Accurate Segmentation of Neuroanatomy*. NeuroImage, 2019. `Proposed a fast fully convolutional approach for neuroanatomical segmentation.`

* **{Isensee21}** Fabian Isensee et al. *nnU-Net: A Self-Configuring Method for Deep Learning-Based Biomedical Image Segmentation*. Nature Methods, 2021. `Showed that careful self-configuration of U-Net pipelines can achieve strong biomedical segmentation performance across many tasks.`

---

# Hippocampus and Neuroanatomical Segmentation

* **{VanLeemput09}** Koen Van Leemput et al. *Automated Segmentation of Hippocampal Subfields from Ultra-High Resolution In Vivo MRI*. Hippocampus, 2009. `Important work on automated hippocampal subfield segmentation from high-resolution MRI.`

* **{Iglesias15}** Juan Eugenio Iglesias et al. *A Computational Atlas of the Hippocampal Formation Using Ex Vivo, Ultra-High Resolution MRI: Application to Adaptive Segmentation of In Vivo MRI*. NeuroImage, 2015. `Introduced a detailed hippocampal formation atlas for adaptive segmentation of in vivo MRI.`

* **{Fischl02}** Bruce Fischl et al. *Whole Brain Segmentation: Automated Labeling of Neuroanatomical Structures in the Human Brain*. Neuron, 2002. `Relevant to automated segmentation of subcortical neuroanatomical structures, including hippocampal regions.`

* **{Ronneberger15}** Olaf Ronneberger, Philipp Fischer, Thomas Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI, 2015. `Provides the architectural foundation for many hippocampus and brain MRI segmentation pipelines.`

* **{Cicek16}** Özgün Çiçek et al. *3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation*. MICCAI, 2016. `Highly relevant to volumetric hippocampus MRI segmentation because hippocampal structures are naturally 3D anatomical targets.`

---

# Neuroimaging Decoding and Brain Representation

* **{Haxby01}** James V. Haxby et al. *Distributed and Overlapping Representations of Faces and Objects in Ventral Temporal Cortex*. Science, 2001. `A landmark paper showing distributed patterns of brain activity can represent visual categories.`

* **{Norman06}** Kenneth A. Norman et al. *Beyond Mind-Reading: Multi-Voxel Pattern Analysis of fMRI Data*. Trends in Cognitive Sciences, 2006. `Introduced and popularized MVPA as a framework for decoding information from distributed brain activity patterns.`

* **{Haynes06}** John-Dylan Haynes and Geraint Rees. *Decoding Mental States from Brain Activity in Humans*. Nature Reviews Neuroscience, 2006. `A major review on decoding mental states and cognitive representations from neuroimaging data.`

* **{Kay08}** Kendrick N. Kay et al. *Identifying Natural Images from Human Brain Activity*. Nature, 2008. `Demonstrated that visual stimuli can be identified from fMRI activity using encoding models.`

* **{Nishimoto11}** Shinji Nishimoto et al. *Reconstructing Visual Experiences from Brain Activity Evoked by Natural Movies*. Current Biology, 2011. `A milestone in reconstructing dynamic visual experience from brain activity.`

* **{Huth16}** Alexander G. Huth et al. *Natural Speech Reveals the Semantic Maps that Tile Human Cerebral Cortex*. Nature, 2016. `Mapped semantic representations across the cortex using natural language stimuli.`

* **{Takagi23}** Yu Takagi and Shinji Nishimoto. *High-Resolution Image Reconstruction with Latent Diffusion Models from Human Brain Activity*. CVPR, 2023. `Connected modern latent diffusion models with brain activity decoding for high-resolution image reconstruction.`

---

# Reviews and Surveys

* **{Litjens17}** Geert Litjens et al. *A Survey on Deep Learning in Medical Image Analysis*. Medical Image Analysis, 2017. `A broad survey of deep learning methods across medical image analysis tasks, including segmentation and classification.`

* **{Akkus17}** Zeynettin Akkus et al. *Deep Learning for Brain MRI Segmentation: State of the Art and Future Directions*. Journal of Digital Imaging, 2017. `A focused review of deep learning methods for brain MRI segmentation.`

* **{Vieira17}** Sandra Vieira, Walter H. L. Pinaya, Andrea Mechelli. *Using Deep Learning to Investigate the Neuroimaging Correlates of Psychiatric and Neurological Disorders*. Neuroscience & Biobehavioral Reviews, 2017. `Reviewed deep learning applications for studying psychiatric and neurological disorders from neuroimaging data.`

* **{Shen17}** Dinggang Shen, Guorong Wu, Heung-Il Suk. *Deep Learning in Medical Image Analysis*. Annual Review of Biomedical Engineering, 2017. `A major review summarizing deep learning methods in medical image analysis.`

* **{Lundervold19}** Alexander S. Lundervold and Arvid Lundervold. *An Overview of Deep Learning in Medical Imaging Focusing on MRI*. Zeitschrift für Medizinische Physik, 2019. `A useful overview of deep learning methods in MRI-focused medical imaging.`

---

# Personal Research Connection

* **{Ronneberger15}** U-Net and **{Cicek16}** 3D U-Net are directly connected to my hippocampus MRI segmentation background.
* **{He16}** ResNet from the AI Research page is important for robust visual representation learning.
* **{Isensee21}** nnU-Net is important for understanding strong modern biomedical segmentation pipelines.
* **{Iglesias15}** and **{VanLeemput09}** are especially relevant to hippocampal subfield segmentation and anatomical representation learning.
* **{Takagi23}** connects neuroimaging analysis with modern generative models and representation learning.
* **{Litjens17}**, **{Akkus17}**, and **{Shen17}** are useful survey papers for building a stronger overview of deep learning in medical and neuroimaging analysis.

My current priority is to understand how reliable visual representations, anatomical priors, and neural network architectures can improve medical image segmentation and neuroimaging analysis.
