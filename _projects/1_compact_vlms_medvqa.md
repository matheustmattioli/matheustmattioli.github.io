---
layout: page
title: Compact VLMs for Medical VQA
description: Parameter-efficient adaptation of ~2B-parameter vision-language models to medical imaging (CIARP 2026).
importance: 1
category: Vision-Language Models
related_publications: true
---

Training large medical vision-language models (VLMs) is expensive, and many hospitals and research groups do not have the
compute for it. In this project, I study whether **compact VLMs (around 2B parameters)** can be adapted to
**Medical Visual Question Answering (Med-VQA)** with **parameter-efficient fine-tuning (PEFT)**.

The study asks two questions:

1. **Does a medical vision encoder help?** On Granite Vision 3.2-2B, I replaced the original SigLIP encoder with
   PubMed-CLIP and MedCLIP, connected through a small trainable adapter. The medical encoders performed worse than the
   original SigLIP in all configurations.
2. **Which matters more, the base model or the PEFT method?** Comparing LoRA, DoRA and AdaLoRA on Granite Vision,
   Qwen2-VL-2B and SmolVLM2-2.2B, the choice of base model had a larger effect than the choice of PEFT method.
   SmolVLM2 + LoRA reached the best exact-match accuracy (54.4%), and Qwen2-VL gave the best accuracy–efficiency trade-off.
   On the gastrointestinal benchmark Kvasir-VQA-x1, however, the ranking changed, and Granite Vision + LoRA was the best model.

The experiments use a combined benchmark of SLAKE, VQA-RAD, Path-VQA and VQA-MED (ImageCLEF 2019).

This work is part of my Master's project, _Exploring Lightweight Deep Learning Models for Medical Visual Question Answering_,
supervised by Prof. Jurandy Almeida and funded by FAPESP
([grant 2025/24680-8](https://bv.fapesp.br/pt/bolsas/238961/explorando-modelos-de-aprendizado-profundo-leves-para-a-tarefa-de-resposta-a-perguntas-visuais-medic/)).

**Code:** [github.com/matheustmattioli/benchmark-medvlm](https://github.com/matheustmattioli/benchmark-medvlm)

{% cite mattioli2026domain %}
