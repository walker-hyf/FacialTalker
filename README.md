# FacialTalker
Let Me Look at You: Advanced Facial Expression Modeling for Conversational Speech Synthesis (Accepted by MM'2026)

[Paper](https://arxiv.org/abs/2607.24430) | [Dataset](https://huggingface.co/datasets/walkerhyf/VSDD-1K)

## Overview

FacialTalker is a facial-expression-aware framework for conversational speech synthesis. It introduces AUTokenizer to encode facial expressions into compact discrete tokens and DualDPO to improve multimodal context modeling through joint preference optimization of visual and speech tokens.

## To-Do List

- [x] Release the VSDD-1K dataset.
- [ ] Release the data processing pipeline.

## VSDD-1K Dataset

VSDD-1K is a large-scale multimodal dialogue dataset collected from real-world Internet conversations through a fully automated pipeline. It contains over **1,033 hours** of synchronized speaker videos and speech, with more than **85%** of frames containing valid faces.

The dataset is available on Hugging Face:

**[Download VSDD-1K](https://huggingface.co/datasets/walkerhyf/VSDD-1K)**

## Citation

If you find our work or dataset useful in your research, please cite:

```bibtex
@article{hu2026facialtalker,
  title={Let Me Look at You: Advanced Facial Expression Modeling for Conversational Speech Synthesis},
  author={Hu, Yifan and He, Shuwei and Liu, Rui and Li, Haizhou},
  journal={arXiv preprint arXiv:2607.24430},
  year={2026},
  doi={10.48550/arXiv.2607.24430},
  url={https://arxiv.org/abs/2607.24430}
}
```
