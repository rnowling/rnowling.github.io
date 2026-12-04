---
layout: post
title:  "Installing Evo 2 for Nvidia Blackwell"
date:   2026-12-02 10:13:19
categories: "system-administration"
tags: ["ai", "llm", "bioinformatics"]
---

I had some difficulty installing the Python library for [Evo 2](https://github.com/arcinstitute/evo2), due primarily
to issues getting some of the dependencies built.  I'm running this on a AMD-based system with 96 GB RAM, a Blackwell RTX PRO 4000
with 24 GB of VRAM, and a Blackwell RTX PRO 4500 with 32 GB of VRAM.  I'm running Ubuntu Linux 26.04 and CUDA 13.4.

Here are the steps that worked for me:

## Dependencies and Build Environment

```bash
$ sudo apt install cudnn9-cuda-13-4 libnccl2 libnccl-dev
$ sudo apt install ninja-build
$ export TORCH_CUDA_ARCH_LIST="10.0;12.0"
$ export NVTE_CUDA_ARCHS="100;120"
$ uv venv evo2-venv
$ source evo2-venv/bin/activate
$ uv pip install packaging psutil setuptools wheel
$ uv pip install torch torchvision --index-url https://download.pytorch.org/whl/cu134
```

## Building Transformer Engine
Following the directions in the Evo 2 README.md for installing transformer engine did install a package
but it later failed to import.  To correctly install it, I had to run:

```bash
$ uv pip install -U transformer-engine[pytorch] --no-build-isolation
```

## Building and Installing Flash Attention
I ran into a few build issues with the flash-attn library.  First and foremost, I got an error about accessing
an invalid URL.  The solution for this was to set `FLASH_ATTENTION_FORCE_BUILD=TRUE`.  Secondly,
I got an error about need a C++20-compatible compiler.

It turns out that flash-attn's `setup.py` hard codes the compiler to C++-17 but PyTorch requires C++20
as documented in this [GitHub issue](https://github.com/Dao-AILab/flash-attention/issues/2863).
I had to build the library from the GitHub repo in order to get the fix.

```bash
$ git clone --recursive https://github.com/Dao-AILab/flash-attention.git
$ cd flash-attention
$ FLASH_ATTN_CUDA_ARCHS="120" FLASH_ATTENTION_FORCE_BUILD=TRUE uv pip install . --no-build-isolation
```

Note that building flash-attn takes a LONG time, even when restricting to just my GPU architecture version.

## Installing Evo2
With flash-attn installed, I could then install Evo 2:

```bash
$ uv pip install evo2
```

## Testing it Out
To test out the installation, I ran the very simple embedding example from the Evo 2 README.md:

```python
# test_evo2.py
import torch
from evo2 import Evo2

evo2_model = Evo2('evo2_7b')

sequence = 'ACGT'
input_ids = torch.tensor(
    evo2_model.tokenizer.tokenize(sequence),
    dtype=torch.int,
).unsqueeze(0).to('cuda:0')

layer_name = 'blocks.28.mlp.l3'

outputs, embeddings = evo2_model(input_ids, return_embeddings=True, layer_names=[layer_name])

print('Embeddings shape: ', embeddings[layer_name].shape)
```

I restricted the run to my RTX PRO 4500 using `CUDA_VISIBLE_DEVICES`.  I had to specify the other
environment variable to allow the transformer library to load a pickled file.

```bash
$ NVTE_ALLOW_UNSAFE_PICKLE_EXTRA_STATE=1 CUDA_VISIBLE_DEVICES="0" python test_evo2.py
```

## Related Papers
My reason for going through all of this effort to set up Evo 2 (and similar models like DNABERT-2 and NucleotideTransformer)
that I want to evaluate their utility for feature extraction.  Are the embeddings more useful than k-mers for classification
and clustering tasks?  Along those lines are two informative papers on the performance of these models across different
genomic data and tasks:

1. Civale, Vincenzo Yuto, Andrew David Bagdanov, and Alberto Magi. 2026. ["What DNA Foundation Models Learn beyond Sequence Composition."](https://arxiv.org/abs/2610.15711)
1. Feng, Haonan, Lang Wu, Bingxin Zhao, Chad Huff, Jianjun Zhang, Jia Wu, Lifeng Lin, Peng Wei, and Chong Wu. 2025. ["Benchmarking DNA Foundation Models for Genomic and Genetic Tasks."](https://www.nature.com/articles/s41467-025-65823-8) Nature Communications 16 (1): 10780.

