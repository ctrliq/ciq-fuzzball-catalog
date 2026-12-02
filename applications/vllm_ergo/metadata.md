# Copyright 2026 CIQ, Inc. All rights reserved.
---
id: "ciq/ml_and_ai/vllm_ergo"
name: "Amazon Ergo"
template: vllm
category: "ML_AND_AI"
tags:
- LLM
- inference
- autoscaling
- OpenAI API
- vllm
- Amazon
- ai
- model
---
Serves Amazon Ergo (mixture-of-experts, 1.1T parameters, 55B active) from an
autoscaled pool of [vLLM](https://docs.vllm.ai/en/stable) replicas, on NVIDIA
GB200 or GB300 NVL72 racks. This is the `vllm` catalog entry preconfigured
from the model's
[vLLM recipe](https://github.com/vllm-project/vllm/blob/main/recipes/models/Amazon-FMR/Ergo.yaml).

- **Checkpoint**: `Amazon-FMR/Ergo` (MXFP4 experts, 626 GB)
- **License**: Amazon Ergo Open-Weights License (see the HuggingFace model card)
- **Context preset**: 1048576 tokens
- **GPU fit**: two 4-GPU GB200 or GB300 trays in one NVLink domain per replica

Each replica spans two trays and runs the recipe's 8-GPU layout across them:
attention split by tensor parallelism, experts split by expert parallelism.
NCCL reaches the other tray over NVLink, which needs an IMEX channel in each
container: `ExtraEnv` asks for one with `NVIDIA_IMEX_CHANNELS=0`, and
`GpuModel` keeps replicas on the NVL72 nodes. Fuzzball places both nodes of a
replica inside one NVLink domain when one has room. This needs Fuzzball v4.4.0
or later, and IMEX set up on the nodes.

The checkpoint is downloaded from the HuggingFace Hub once, at workflow start,
into the workflow's volume (data ingress); replicas serve fully offline from
that local copy. At 626 GB, set `Volume` to a persistent volume, so a restart
does not download it again.

```
fuzzball workflow catalog start "Amazon Ergo" --values Volume=my-models
fuzzball workflow catalog start "Amazon Ergo" --values Volume=my-models,GpuModel=GB300
```

Access, scaling, and gateway discovery are exactly the `vllm` entry's: a
LiteLLM proxy holds the endpoint by default, and with `Proxy=false` the pool
publishes per-replica endpoints with the `ciq.com/api`/`ciq.com/model`
annotations that the LiteLLM Model Gateway entry (`litellm`) discovers. See
the `vllm` entry description for details and scaling caveats.

## Notes

- No vLLM release serves Ergo yet, so `VllmImage` is vLLM's Ergo launch image (`vllm/vllm-openai:amazon-fmr-ergo`).
- The recipe's DSpark speculative decoding and attention tuning take JSON arguments, which `ExtraArgs` does not accept, so this entry serves without them. The recipe's throughput figures assume DSpark.
- Ergo always reasons before it answers. The `ergo` reasoning parser returns the reasoning apart from the answer.
- The recipe gives the engine 30 minutes to start (`VLLM_ENGINE_READY_TIMEOUT_S=1800`), so `ScaleUpCooldown` is 1800 seconds.
