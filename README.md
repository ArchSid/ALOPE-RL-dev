# ALOPE-RL-dev

**Adaptive Learning and Optimization for Policy-based Quality Estimation with Reinforcement Learning**

This repository accompanies the paper:

> *Beyond Scalar Scores: Reinforcement Learning for Error-Aware Quality Estimation of Machine Translation*
> Under review at *Natural Language Processing* (Cambridge University Press).
> Preprint: [arXiv:2602.08600]([https://arxiv.org/abs/XXXX.XXXXX](https://arxiv.org/abs/2602.08600))

## About

ALOPE-RL is a policy-based reinforcement learning framework that adapts large language models for machine translation Quality Estimation (QE) in low-resource settings. Models are trained with Group Relative Policy Optimization (GRPO) using multi-component rewards that capture both score accuracy and error awareness, with Translation Quality Remarks (TQR) serving as weak supervision signals.

This work also introduces the first segment-level QE dataset for the English→Malayalam language pair, containing human-annotated Direct Assessment (DA) scores and Translation Quality Remarks.

## Release status

🔒 **The code and dataset are currently under restricted access pending publication of the associated article.**

Upon publication, the link to the actual repository will be updated.

## Citation

If you use this work, please cite the preprint until the journal version is available:

```bibtex
@misc{sindhujan2026scalarscoresreinforcementlearning,
      title={Beyond Scalar Scores: Reinforcement Learning for Error-Aware Quality Estimation of Machine Translation}, 
      author={Archchana Sindhujan and Girish A. Koushik and Shenbin Qian and Diptesh Kanojia and Constantin Orăsan},
      year={2026},
      eprint={2602.08600},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2602.08600}, 
}
```

## License

The license for the code and dataset will be specified upon release.
