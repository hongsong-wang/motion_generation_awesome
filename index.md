#  [Awesome Human Motion Generation](https://hongsong-wang.github.io/motion_generation_awesome/), [Github](https://github.com/hongsong-wang/motion_generation_awesome/)
Representive papers of our groups for human motion generation, including human motion prediction, text-to-motion generation, music-to-dance generation. For more works, please refer to [Motion Intelligence Lab](https://hongsong-wang.github.io/Motion-Intelligence-Lab/).

# [PVRED: A Position-Velocity Recurrent Encoder-Decoder for Human Motion Prediction](https://arxiv.org/abs/1906.06514), TIP, 2021
This is the first work to use temporal positional encoding for human motion prediction and, to the best of our knowledge, the second work to adopt quaternion representations for joint angles. Our work was submitted to CVPR 2019, ICCV 2019 (receiving one borderline and two weak accept reviews), and CVPR 2020. Unfortunately, it was rejected on all three occasions.
![Position-Velocity RED pipeline](images/ScreenShot_2026-12-25_182536_290.png)

# [Velocity-to-velocity human motion forecasting](https://github.com/hongsong-wang/motion_generation_awesome/blob/main/Velocity-to-velocity%20human%20motion%20forecasting.pdf), PR, 2022
This is the first paradigm for velocity-to-velocity motion synthesis. This work was conducted in 2019. Unfortunately, it was rejected by both IEEE Transactions on Cybernetics and IEEE Transactions on Image Processing. Fortunately, it was eventually published in Pattern Recognition in 2022.
![Velocity-to-velocity motion pipeline](images/ScreenShot_2026-12-25_184700_720.png)

# [Controllable Dance Generation with Style-Guided Motion Diffusion](https://arxiv.org/pdf/2406.07871), MIR, 2026, [Code](https://github.com/mucunzhuzhu/DGSDP)
This is the first few works for controllable dance generation, and the first work that models dance style, e.g., dance genere, dance style description. We study the important yet underexplored task of controllable dance generation and propose a style-guided motion diffusion to address it.
![Style-Guided Motion Diffusion](images/ScreenShot_2026-12-25_190253_404.png)

# [PAMD: Plausibility-Aware Motion Diffusion Model for Long Dance Generation](https://arxiv.org/pdf/2505.20056), VI, 2026, [Code](https://github.com/mucunzhuzhu/PAMD), [Demo](https://mucunzhuzhu.github.io/PAMD-page/)
This is the first work that models physical plausibility for dance generation, and provide benchmarks for both music-to-dance generation and long dance generation. 
![PAMD pipeline](images/ScreenShot_2026-12-25_191039_237.png)

# [SoPo: Text-to-Motion Generation Using Semi-Online Preference Optimization](https://arxiv.org/pdf/2412.05095), NeurIPS, 2025, [Code](https://github.com/Xiaofeng-Tan/SoPO), [Demo](https://xiaofeng-tan.github.io/projects/SoPo/)
This is our first work for text-to-motion generation, which studies preference optimization for text-to-motion to address fine-grained alignment between text and motion.
![PAMD pipeline](images/ScreenShot_2026-12-25_191658_294.png)

# [ReAlign: Text-to-Motion Generation via Step-Aware Reward-Guided Alignment](https://arxiv.org/pdf/2511.19217), AAAI, 2026, [Code](https://github.com/wengwanjiang/ReAlign), [Demo](https://wengwanjiang.github.io/ReAlign-page/)
This is the first work to leverage a motion-text retrieval model to improve motion generation at inference time. We propose ReAlign, which comprises a step-aware reward model and a reward-guided sampling strategy to improve text-motion alignment.
![ReAlign pipeline](images/ScreenShot_2026-12-25_192309_104.png)

# [Temporal Consistency-Aware Text-to-Motion Generation](https://arxiv.org/pdf/2602.18057), VI, 2026, [Code](https://github.com/Giat995/TCA-T2M/), [Demo](https://giat995.github.io/video_vis/)
This is the first work that models temporal consitency for text-to-motion generation, and integrates cyclic temporal alignment constraints into discrete representation learning.
![Temporal consistency pipeline](images/ScreenShot_2026-12-25_192736_247.png)

# [EasyTune: Efficient Step-Aware Fine-Tuning for Diffusion-Based Motion Generation](https://arxiv.org/pdf/2602.07967), ICLR, 2026, [Code](https://github.com/Xiaofeng-Tan/MotionRFT), [Demo](https://xiaofeng-tan.github.io/projects/MotionRFT/)
This is the first work thats finetune diffusion-based text-to-motion models with a differentiable reward, and introduce self-refinement preference learning to fine-tune a pre-trained retrieval model for preference evaluation without human-annotated preference pairs.
![EasyTune pipeline](images/ScreenShot_2026-12-25_193250_588.png)

# [BiMoGen: Bidirectional Motion-Text Generation via Unified Masked Discrete Diffusion](https://arxiv.org/pdf/2609.35407), NeurIPS, 2026, [Code](https://github.com/wengwanjiang/BiMoGen), [Demo](https://wengwanjiang.github.io/BiMoGen-Page/)
This is the first work for bidirectional motion-text generation based on discrete diffusion, and also the first work that applies self-correction for motion generation. We formulate text-to-motion and motion-to-text under a shared bidirectional architecture of unified masked discrete diffusion.
![Bidirectional Motion-Text Generation pipeline](images/ScreenShot_2026-12-25_193548_836.png)

**If you find these works useful, please cite them.**
