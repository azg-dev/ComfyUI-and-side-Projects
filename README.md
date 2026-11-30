## Fork notes (azjhf-dev)

Fork of [Mantux775/ComfyUI-and-side-Projects](https://github.com/Mantux775/ComfyUI-and-side-Projects), pinned at
upstream `main` commit **`5bb06f4175c3fb85cfbb05771895e0f0ed7df1ab`** ("Jeveration-VJ: a gentler drop, none right
after the start", 2026-11-30). Forked 2026-11-30. Everything below this section is the unmodified upstream README.

**The piece this fork is for: [`Jeveration-Test/`](Jeveration-Test/)** — the standalone draft → cull → finish app:
ten 512×512 Jeveration drafts in about two seconds, pick one, finish at 1024×1024 with Qwen-Image-2512 + Wuli Turbo
LoRA (4 steps) in the app's own bundled ComfyUI (v0.46.0, pinned at build time). App license: MIT; Jeveration,
Qwen3.5-4B, Qwen-Image-2512 and the Wuli LoRA are Apache-2.0; ComfyUI is GPL-3.0.

Use it as the cheap culling stage before MiniMax H3: cull composition variants at ~0.15–0.2 s each, finish the winner,
then spend H3 minutes only on the picked frame. Full workflow write-up lives in the sibling fork
[azjhf-dev/NVAI-open](https://github.com/azjhf-dev/NVAI-open) (Jeveration is built into NVAI-open since 1.2.0; this
app is the no-NVAI option).

Requirements (from upstream, not verified by me): NVIDIA with 16 GB VRAM, RTX 30 or newer — no AMD/Intel/Apple;
Windows 10/11; ~55–60 GB installed with both model groups.

Supply-chain notes (static review, 2026-11-30, of the pinned commit): no binaries checked in; app talks only to its
local ComfyUI on 127.0.0.1; model downloads are `huggingface_hub` with pinned revisions and byte sizes
(`app/download_models.py`); deps from lock files (`setup/jeveration.lock`, `setup/comfyui.lock`); Jeveration code
fetched as a GitHub archive zip pinned at `cf74be36` (`setup/build-setup.ps1`). Setup downloads Python/PyTorch at
install time — standard, but it is a script fetching runtimes; reviewed statically, not executed.

---

# ComfyUI and side projects

Here come all the side projects.

- [HyperFlow in ComfyUI](HyperFlow%20in%20ComfyUI/): face pass for small, distant faces in low-VRAM MiniMax H3 / pi-H3 videos (nodes, workflow, measurements)
- [Jeveration-VJ](Jeveration-VJ/): live visuals for music, words and sounds, drawn by Jeveration at about five pictures per second; spoken and sung words become the picture, VJ animation sets (hardware, measurements). Download: [Jeveration-VJ-1.0.0.zip](https://github.com/Mantux775/ComfyUI-and-side-Projects/releases/download/jeveration-vj-v1.0.0/Jeveration-VJ-1.0.0.zip)
- [Jeveration-Test](Jeveration-Test/): Windows app to try Jeveration, an image model that writes the whole picture in one forward pass of a language model: ten drafts in about two seconds, the picked one finished with Qwen-Image-2512 + Wuli Turbo (hardware, measurements). Download: [Jeveration-Test-Setup-1.0.0.exe](https://github.com/Mantux775/ComfyUI-and-side-Projects/releases/download/jeveration-test-v1.0.0/Jeveration-Test-Setup-1.0.0.exe)
