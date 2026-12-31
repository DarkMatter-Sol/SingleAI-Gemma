# Gemma 4

This is the Gemma 4 program. The Qwen program stays in [singleai-qwen](../singleai-qwen). Do not copy files between them.

## Model

`models/gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` from [unsloth/gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF/blob/main/gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf). The fused window is `dist/SingleAI-Gemma.exe`. llama.cpp is `171527522610996f5f0acf12334e185156ca8f44` (v1.1.0, build b12774, 2026-11-26), the same pin as Qwen.

## Thought

The model writes the thought in the reply, between `<|channel>thought` and `<channel|>`. The program hides that stretch. The prompt does not open the thought first. That is the opposite of Qwen, whose template writes `<think>` before the model speaks.

## Tools

Gemma's own tags: `<|tool_call>` and `<tool_call|>`. A call runs only when that closing tag is in the reply. The program checks the format is Gemma 4's. It does not look for Qwen's `<tool_call>`, `<function=`, or `<parameter=` tags.

## Sampling

`top_k` 64, `top_p` 0.95, `min_p` 0, temperature 1.0. There is no presence penalty. The thought budget is 1024 tokens. A reply stops at 2048 tokens. The context is 32768, then 16384, then 8192 if the larger one does not fit. On GPU, those sizes are tried again with three quarters of the layers, then half, then one quarter. The KV cache is not quantized.

## What both programs do

The soul is compiled into the program. [soul.md](soul.md) is the same text. The chat log is `system\chat log.txt`. The tools only see the `workspace` folder next to the program. The latest message sent to the model ends with the PC's local time. That line is not shown and is not saved in the chat log.

A tool can list, read, write, and patch a file, and rename or delete a file. It can create a folder, rename or move a folder, and delete a folder and what is inside it. It cannot delete the workspace, move a folder into itself, or follow a link out of the workspace. The first failed change stops the rest of that reply. A later success does not erase it.

Build steps are in [BUILD.md](BUILD.md).
