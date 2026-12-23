# Hi, I'm Jaehun Ryu 👋

**Deep learning compiler engineer at [Rebellions](https://rebellions.ai/), making AI models run fast on NPUs.**

I work where models meet hardware: compiler optimizations for neural processing units, and efficient ways to deploy large language models on them.

[![Blog](https://img.shields.io/badge/Blog-jaehun.me-2563eb?style=flat-square)](https://jaehun.me/en/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jaehunryu-0a66c2?style=flat-square)](https://www.linkedin.com/in/jaehunryu/)
[![Email](https://img.shields.io/badge/Email-jaehunryu%40icloud.com-475569?style=flat-square)](mailto:jaehunryu@icloud.com)

### 🔬 Research

**[One-Shot Tuner for Deep Learning Compilers](https://doi.org/10.1145/3497776.3517774)** · CC 2022 · [code](https://github.com/ryujaehun/one-shot-tuner)<br>
Jaehun Ryu, Eunhyeok Park, Hyojin Sung

Auto-tuning compilers spend most of their time measuring candidates on real hardware. We train a performance predictor ahead of time instead, which **speeds up compilation by 2.81× to 67.7×** over prior work with comparable or better inference time on CNNs and Transformers.

### 🛠️ Open source

- **[pytorch-gpu-benchmark](https://github.com/ryujaehun/pytorch-gpu-benchmark)** ![Stars](https://img.shields.io/github/stars/ryujaehun/pytorch-gpu-benchmark?style=flat-square&label=%E2%98%85&color=eab308)<br>
  Training and inference speed of CNN models across GPUs, from the GTX 1080 Ti to the A100. Extended from [JunhongXu's original](https://github.com/JunhongXu/pytorch-benchmark-volta).
- **[Apache TVM](https://github.com/apache/tvm/pulls?q=is%3Apr+author%3Aryujaehun+is%3Amerged)**<br>
  Merged contributions, including a DenseNet fix in the Relay tests.

### ✍️ Writing

I write about LLM inference and systems at **[jaehun.me](https://jaehun.me/en/)**, mostly paper reviews and code reading.

- [LLM inference](https://jaehun.me/en/categories/llm-inference/): speculative decoding, serving, and scheduling
- [KV cache](https://jaehun.me/en/tags/kv-cache/): compression, eviction, offloading, and prefix reuse
- [Inference engine code reading](https://jaehun.me/en/categories/code-series/): following open-source engines from end to end
- [Abseil and C++](https://jaehun.me/en/categories/abseil/): Tips of the Week, translated into Korean

### 🧰 Toolbox

`MLIR` · `C++` · `PyTorch` · `Python` · `TVM`
