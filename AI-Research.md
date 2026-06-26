# AI Research

This page collects selected papers, reports, and model releases that shaped modern artificial intelligence, including deep learning, representation learning, generative models, Transformers, large language models, vision-language learning, and efficient neural architectures.

---

# Deep Learning Overview

* **{Krizhevsky12}** Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton. *ImageNet Classification with Deep Convolutional Neural Networks*. NeurIPS, 2012. `A landmark CNN paper that demonstrated the power of deep learning for large-scale visual recognition on ImageNet.`

* **{Sutskever14}** Ilya Sutskever, Oriol Vinyals, Quoc V. Le. *Sequence to Sequence Learning with Neural Networks*. NeurIPS, 2014. `Introduced an encoder-decoder sequence learning framework that became foundational for neural machine translation and later sequence modelling.`

* **{He16}** Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun. *Deep Residual Learning for Image Recognition*. CVPR, 2016. `Residual connections made very deep CNNs easier to optimize and became a core design principle in modern neural networks.`

* **{Tan19}** Mingxing Tan and Quoc V. Le. *EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks*. ICML, 2019. `Proposed compound scaling of network depth, width, and resolution for efficient CNN model design.`

* **{Tan21}** Mingxing Tan and Quoc V. Le. *EfficientNetV2: Smaller Models and Faster Training*. ICML, 2021. `Improved EfficientNet with faster training and better efficiency, showing the importance of practical model scaling.`

---

# Medical Image Segmentation

* **{Ronneberger15}** Olaf Ronneberger, Philipp Fischer, Thomas Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI, 2015. `A foundational encoder-decoder architecture for biomedical image segmentation, especially important for limited-data medical imaging tasks.`

---

# Generative Models Overview

* **{Kingma13}** Diederik P. Kingma and Max Welling. *Auto-Encoding Variational Bayes*. ICLR, 2014. `Introduced the variational autoencoder framework for learning probabilistic latent representations.`

* **{Goodfellow14}** Ian Goodfellow et al. *Generative Adversarial Nets*. NeurIPS, 2014. `Introduced adversarial learning, where a generator and discriminator compete to learn data distributions.`

* **{Radford15}** Alec Radford, Luke Metz, Soumith Chintala. *Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks*. ICLR, 2016. `Showed that convolutional GANs can learn useful visual representations in an unsupervised setting.`

* **{Oord16a}** Aaron van den Oord, Nal Kalchbrenner, Koray Kavukcuoglu. *Pixel Recurrent Neural Networks*. ICML, 2016. `Modelled images autoregressively at the pixel level, showing a powerful likelihood-based image generation approach.`

* **{Oord16b}** Aaron van den Oord et al. *WaveNet: A Generative Model for Raw Audio*. arXiv, 2016. `Used dilated causal convolutions for high-quality raw audio generation.`

* **{Isola17}** Phillip Isola, Jun-Yan Zhu, Tinghui Zhou, Alexei A. Efros. *Image-to-Image Translation with Conditional Adversarial Networks*. CVPR, 2017. `Introduced pix2pix, a conditional GAN framework for paired image-to-image translation.`

* **{Brock18}** Andrew Brock, Jeff Donahue, Karen Simonyan. *Large Scale GAN Training for High Fidelity Natural Image Synthesis*. ICLR, 2019. `BigGAN showed that scaling GANs with stronger architectures and training techniques can greatly improve image synthesis quality.`

* **{Song20}** Yang Song and Stefano Ermon. *Improved Techniques for Training Score-Based Generative Models*. NeurIPS, 2020. `Important work connecting score matching, noise perturbation, and modern diffusion-style generative modelling.`

* **{Rombach22}** Robin Rombach et al. *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR, 2022. `Latent diffusion made high-resolution diffusion generation much more computationally practical.`

* **{Saharia22}** Chitwan Saharia et al. *Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding*. NeurIPS, 2022. `Imagen demonstrated strong text-to-image generation by combining large language representations with diffusion models.`

* **{Yu22}** Jiahui Yu et al. *Parti: Pathways Autoregressive Text-to-Image Model*. arXiv, 2022. `Explored autoregressive text-to-image generation at scale.`

* **{Villegas22}** Ruben Villegas et al. *Phenaki: Variable Length Video Generation from Open Domain Textual Descriptions*. arXiv, 2022. `Extended text-conditioned generation from images to variable-length videos.`

---

# Transformer and Language Model Overview

* **{Vaswani17}** Ashish Vaswani et al. *Attention Is All You Need*. NeurIPS, 2017. `Introduced the Transformer architecture based entirely on self-attention, reshaping NLP, vision, and multimodal AI.`

* **{Radford18}** Alec Radford et al. *Improving Language Understanding by Generative Pre-Training*. OpenAI, 2018. `Early GPT work showing that generative pretraining can transfer to downstream language understanding tasks.`

* **{Devlin18}** Jacob Devlin et al. *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL, 2019. `BERT introduced masked language modelling and bidirectional Transformer pretraining for language understanding.`

* **{Dai19}** Zihang Dai et al. *Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context*. ACL, 2019. `Extended Transformers with recurrence to model longer contexts beyond fixed-length segments.`

* **{Yang19}** Zhilin Yang et al. *XLNet: Generalized Autoregressive Pretraining for Language Understanding*. NeurIPS, 2019. `Combined autoregressive pretraining with permutation-based objectives to capture bidirectional context.`

* **{Liu19}** Yinhan Liu et al. *RoBERTa: A Robustly Optimized BERT Pretraining Approach*. arXiv, 2019. `Showed that BERT-style models can be significantly improved through stronger pretraining recipes.`

* **{Lan19}** Zhenzhong Lan et al. *ALBERT: A Lite BERT for Self-supervised Learning of Language Representations*. ICLR, 2020. `Reduced BERT parameters through sharing and factorization while maintaining strong performance.`

* **{Sanh19}** Victor Sanh et al. *DistilBERT, a Distilled Version of BERT*. NeurIPS Workshop, 2019. `Compressed BERT into a smaller and faster model using knowledge distillation.`

* **{Raffel20}** Colin Raffel et al. *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer*. JMLR, 2020. `T5 unified many NLP tasks into a text-to-text framework.`

* **{Clark20}** Kevin Clark et al. *ELECTRA: Pre-training Text Encoders as Discriminators Rather Than Generators*. ICLR, 2020. `Used replaced token detection as a more sample-efficient pretraining objective.`

* **{Kitaev20}** Nikita Kitaev, Łukasz Kaiser, Anselm Levskaya. *Reformer: The Efficient Transformer*. ICLR, 2020. `Explored memory-efficient attention mechanisms for long sequence modelling.`

* **{Brown20}** Tom B. Brown et al. *Language Models are Few-Shot Learners*. NeurIPS, 2020. `GPT-3 demonstrated the emergence of few-shot and in-context learning at large scale.`

* **{Xue22}** Linting Xue et al. *ByT5: Towards a Token-Free Future with Pre-trained Byte-to-Byte Models*. TACL, 2022. `Explored byte-level language modelling without conventional subword tokenization.`

---

# Vision Transformer and Visual Foundation Models

* **{Dosovitskiy20}** Alexey Dosovitskiy et al. *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*. ICLR, 2021. `Vision Transformer showed that image patches can be treated as tokens and processed by Transformer architectures.`

* **{Carion20}** Nicolas Carion et al. *End-to-End Object Detection with Transformers*. ECCV, 2020. `DETR reformulated object detection as a direct set prediction problem with Transformers.`

* **{Bao21}** Hangbo Bao, Li Dong, Furu Wei. *BEiT: BERT Pre-Training of Image Transformers*. ICLR, 2022. `Applied BERT-style masked pretraining ideas to image Transformers.`

* **{Liu21}** Ze Liu et al. *Swin Transformer: Hierarchical Vision Transformer using Shifted Windows*. ICCV, 2021. `Swin Transformer introduced hierarchical shifted-window attention, making Transformers more practical for dense vision tasks.`

* **{Kirillov23}** Alexander Kirillov et al. *Segment Anything*. ICCV, 2023. `Segment Anything introduced a promptable segmentation foundation model trained on large-scale segmentation data.`

---

# Vision-Language and Multimodal Learning

* **{Radford21}** Alec Radford et al. *Learning Transferable Visual Models From Natural Language Supervision*. ICML, 2021. `CLIP used contrastive language-image pretraining to learn transferable visual representations from natural language supervision.`

* **{Ramesh21}** Aditya Ramesh et al. *Zero-Shot Text-to-Image Generation*. ICML, 2021. `DALL-E showed that large-scale generative models can synthesize images from text prompts.`

* **{Li22}** Junnan Li et al. *BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation*. ICML, 2022. `BLIP combined image-text understanding and generation in a unified vision-language pretraining framework.`

* **{Alayrac22}** Jean-Baptiste Alayrac et al. *Flamingo: A Visual Language Model for Few-Shot Learning*. NeurIPS, 2022. `Flamingo connected visual inputs with large language models for few-shot multimodal reasoning.`

* **{Zhu23}** Deyao Zhu et al. *MiniGPT-4: Enhancing Vision-Language Understanding with Advanced Large Language Models*. arXiv, 2023. `MiniGPT-4 aligned visual features with a large language model to support image-based dialogue and reasoning.`

---

# Large Language Models and Foundation Models

* **{Chen21}** Mark Chen et al. *Evaluating Large Language Models Trained on Code*. arXiv, 2021. `Codex showed the strong potential of language models for code generation and program synthesis.`

* **{Rae21}** Jack W. Rae et al. *Scaling Language Models: Methods, Analysis & Insights from Training Gopher*. arXiv, 2021. `Gopher studied large-scale language model training and performance across many tasks.`

* **{Chowdhery22}** Aakanksha Chowdhery et al. *PaLM: Scaling Language Modeling with Pathways*. arXiv, 2022. `PaLM scaled language modelling with the Pathways system and demonstrated strong few-shot capabilities.`

* **{Hoffmann22}** Jordan Hoffmann et al. *Training Compute-Optimal Large Language Models*. NeurIPS, 2022. `Chinchilla showed that many large language models were undertrained and clarified compute-optimal scaling trade-offs.`

* **{Zeng22}** Aohan Zeng et al. *GLM-130B: An Open Bilingual Pre-trained Model*. ICLR, 2023. `GLM-130B provided a large-scale Chinese-English bilingual pre-trained language model.`

* **{Taylor22}** Ross Taylor et al. *Galactica: A Large Language Model for Science*. arXiv, 2022. `Galactica explored large language models for scientific knowledge, writing, and reasoning.`

* **{Touvron23}** Hugo Touvron et al. *LLaMA: Open and Efficient Foundation Language Models*. arXiv, 2023. `LLaMA became an important open-weight foundation model family for research and downstream adaptation.`

* **{Taori23}** Rohan Taori et al. *Alpaca: A Strong, Replicable Instruction-Following Model*. Stanford CRFM, 2023. `Alpaca demonstrated lightweight instruction tuning using generated instruction data.`

* **{Anthropic23}** Anthropic. *Claude Series*. Technical reports and product releases, 2023–. `Claude is better tracked as a model series rather than a single conventional academic paper.`

---

# Efficient and Alternative Neural Architectures

* **{Jaegle21}** Andrew Jaegle et al. *Perceiver IO: A General Architecture for Structured Inputs and Outputs*. ICLR, 2022. `Perceiver IO proposed a flexible architecture for handling diverse structured inputs and outputs.`

* **{Hasani20}** Ramin Hasani et al. *Liquid Time-Constant Networks*. AAAI, 2021. `Liquid time-constant networks model temporal dynamics with continuous-time neural systems.`

* **{Dao22}** Tri Dao et al. *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*. NeurIPS, 2022. `FlashAttention improved attention efficiency by optimizing memory access patterns on modern hardware.`

* **{Peng23}** Bo Peng et al. *RWKV: Reinventing RNNs for the Transformer Era*. arXiv, 2023. `RWKV explored an RNN-like architecture with Transformer-level language modelling performance.`

* **{Gu23}** Albert Gu and Tri Dao. *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*. arXiv, 2023. `Mamba introduced selective state space models as an efficient alternative for long sequence modelling.`

* **{Liu24}** Ziming Liu et al. *KAN: Kolmogorov-Arnold Networks*. arXiv, 2024. `KAN proposed an alternative neural architecture inspired by the Kolmogorov-Arnold representation theorem.`

* **{TabM}** *TabM: Efficient Model for Tabular Data*. Technical paper / report. `Kept as a model entry for tracking efficient architectures beyond vision and language; source details need verification.`

---

# Recent AI Reports, Demos, and Releases

* **{DeepSeek25}** DeepSeek. *DeepSeek-R1 Technical Report / Technical Card*. 2025. `Track as a reasoning model technical report rather than a conventional peer-reviewed paper.`

* **{Gemini25}** Google DeepMind. *Gemini 2.5 Technical Report*. 2025. `Track as a frontier multimodal model technical report.`

* **{Qwen25}** Qwen Team. *Qwen3 Architecture Report*. 2025. `Track as an architecture report for a major open LLM family.`

* **{ERNIE}** Baidu. *ERNIE Series Updates*. Technical reports and releases. `Track as a Chinese foundation model series rather than a single paper.`

* **{SEAL}** *Self-Adapting Language Models*. Technical paper / report. `Relevant to adaptive and self-improving language model research; source details need verification.`

* **{GeminiRobotics}** Google DeepMind. *Gemini for Robotics Demo*. Technical demo / release. `Track as a robotics and embodied AI system demonstration.`

* **{Veo3}** Google DeepMind. *Veo 3 Release*. Product / technical release. `Track as a video generation system release rather than a conventional academic paper.`

---

# Personal Research Connection

* **{Ronneberger15}** U-Net is directly connected to my hippocampus MRI segmentation background.
* **{He16}** ResNet is important for robust visual representation learning.
* **{Radford21}** CLIP is central to contrastive vision-language representation learning.
* **{Dosovitskiy20}** ViT and **{Liu21}** Swin Transformer are important for modern visual architectures.
* **{Kirillov23}** Segment Anything is important for foundation models in segmentation.
* **{Rombach22}** Latent Diffusion is relevant to biomedical image generation and enhancement.
* **{Gu23}** Mamba and **{Liu24}** KAN are useful for tracking alternative neural architectures.

My current priority is to connect these works to reliable representation learning for medical image analysis, especially medical image segmentation, robust visual representations, self-supervised / contrastive learning, and neural architectures for biomedical data.
