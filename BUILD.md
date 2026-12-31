# Building SingleAI Gemma 4

This is the Gemma 4 program. The Qwen program stays in [singleai-qwen](../singleai-qwen). How this program differs is in [GEMMA4.md](GEMMA4.md).

llama.cpp is pinned by `scripts/fetch-llama.ps1` at `171527522610996f5f0acf12334e185156ca8f44` (v1.1.0, build b12774, 2026-11-26). The model file stays in `models/` on the Windows machine. It is not stored here.

The headers this harness includes are in that tree: `include`, `ggml/include`, `common`, and `vendor`. The Windows build flags in `scripts/build-windows.ps1` match option names in this llama.cpp.

From this folder, in a Developer PowerShell with the Vulkan SDK set:

```
powershell -File scripts\fetch-llama.ps1
powershell -File scripts\build-windows.ps1
python scripts\fuse.py build\Release\singleai-gemma-win.exe models\gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf dist\SingleAI-Gemma.exe
build\Release\singleai-gemma-probe.exe dist\SingleAI-Gemma.exe
```

Fuse the window, `singleai-gemma-win.exe`, not the console program. The probe should say `gguf=yes`.

Do not copy these files into `singleai-qwen`.
