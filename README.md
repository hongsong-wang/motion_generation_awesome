#  [Awesome Human Motion Generation](https://hongsong-wang.github.io/motion_generation_awesome/)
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

If you find these works useful, please cite them:
```
@article{wang2021pvred,
  author  = {Hongsong Wang and Jian Dong and Bin Cheng and Jiashi Feng},
  title   = {{PVRED}: A Position-Velocity Recurrent Encoder-Decoder for Human Motion Prediction},
  journal = {IEEE Transactions on Image Processing},
  year    = {2021},
  volume  = {30},
  pages   = {6096--6106},
  doi     = {10.1109/TIP.2021.3089380}
}

@article{wang2022velocity,
  author  = {Wang, Hongsong and Wang, Liang and Feng, Jiashi and Zhou, Daquan},
  title   = {Velocity-to-velocity Human Motion Forecasting},
  journal = {Pattern Recognition},
  volume  = {124},
  pages   = {108424},
  year    = {2022},
  doi     = {10.1016/j.patcog.2021.108424}
}

@article{wang2026controllable,
  title   = {Controllable Dance Generation with Style-Guided Motion Diffusion},
  author  = {Wang, Hongsong and Zhu, Ying and Geng, Xin and Wang, Liang},
  journal = {Machine Intelligence Research},
  year    = {2026},
  doi     = {10.1007/s11633-026-1641-1}
}

@article{wang2026pamd,
  author  = {Wang, Hongsong and Zhu, Ying and Lai, Qiuxia
             and Zhang, Yang and Xie, Guo-Sen and Geng, Xin},
  title   = {{PAMD}: Plausibility-Aware Motion Diffusion
             Model for Long Dance Generation},
  journal = {Visual Intelligence},
  year    = {2026},
  volume  = {4},
  number  = {1},
  pages   = {20},
  doi     = {10.1007/s44267-026-00123-3}
}

@inproceedings{tan2025sopo,
  title     = {{SoPo}: Text-to-Motion Generation Using
               Semi-Online Preference Optimization},
  author    = {Tan, Xiaofeng and Wang, Hongsong
               and Geng, Xin and Zhou, Pan},
  booktitle = {Advances in Neural Information Processing
               Systems},
  volume    = {38},
  year      = {2025},
  pages     = {67535--67568}
}

@inproceedings{weng2026realign,
  author    = {Weng, Wanjiang and Tan, Xiaofeng and Wang, Junbo
               and Xie, Guo-Sen and Zhou, Pan and Wang, Hongsong},
  title     = {{ReAlign}: Text-to-Motion Generation via
               Step-Aware Reward-Guided Alignment},
  booktitle = {Proceedings of the AAAI Conference on
               Artificial Intelligence},
  volume    = {40},
  number    = {13},
  pages     = {10621--10629},
  year      = {2026},
  doi       = {10.1609/aaai.v40i13.38035}
}

@article{wang2026temporalconsistency,
  author  = {Wang, Hongsong and Yan, Wenjing
             and Lai, Qiuxia and Geng, Xin},
  title   = {Temporal Consistency-Aware Text-to-Motion Generation},
  journal = {Visual Intelligence},
  year    = {2026},
  volume  = {4},
  number  = {1},
  pages   = {7},
  doi     = {10.1007/s44267-026-00110-8}
}

@inproceedings{tan2026easytune,
  author    = {Tan, Xiaofeng and Weng, Wanjiang
               and Lei, Haodong and Wang, Hongsong},
  title     = {{EasyTune}: Efficient Step-Aware Fine-Tuning
               for Diffusion-Based Motion Generation},
  booktitle = {International Conference on Learning Representations},
  year      = {2026}
}

@inproceedings{weng2026bimogen,
  title     = {{BiMoGen}: Bidirectional Motion-Text Generation
               via Unified Masked Discrete Diffusion},
  author    = {Weng, Wanjiang and Wu, Yongliang
               and Tan, Xiaofeng and Zhu, Xingyu
               and Zhu, Wenbo and Wang, Hongsong},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026}
}
```


