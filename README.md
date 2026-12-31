# catalinb13

I work on graphics and systems software for Apple Silicon. I’m particularly interested in what happens between a Windows game issuing a draw call and the GPU rendering a frame.

## Featured project

<a href="https://github.com/catalinb13/Silver-Bullet-M1">
  <img src="https://raw.githubusercontent.com/catalinb13/Silver-Bullet-M1/main/assets/banner.png" alt="Silver Bullet - M1 — a RustingStrata fork for Apple M1 Max on Aurora Linux" width="100%">
</a>

**[Silver Bullet - M1](https://github.com/catalinb13/Silver-Bullet-M1)** — an experimental RustingStrata fork for Apple M1 Max running Aurora Linux. It serves NemoChonk 95B-A7B with partial MoE residency, DFlash2 + suffix speculative decoding, 180k context, and a hardened launcher. Not production ready; [install and notes](https://github.com/catalinb13/Silver-Bullet-M1#readme).

## Selected contributions

| Project | Merged work |
| --- | --- |
| [Mullion](https://github.com/dttdrv/mullion/pull/640) | Made Metal reuse compiled pipelines when only the shader’s embedded debug data changes. |
| [MetalSharp Wine](https://github.com/metalsharp/MetalSharp-Wine/pull/267) | Exported the macOS driver functions that DXMT and mtld3d need to attach to Wine. |
| [MetalVulkan](https://github.com/metalsharp/MetalVulkan/pull/63) | Added an option to compile DXVK graphics pipelines asynchronously. |

I also contribute to Linux on Apple Silicon, from GPU power management to the tools that show what the hardware is doing, and build local inference experiments like Silver Bullet - M1.

[Open pull requests](https://github.com/pulls?q=is%3Apr+author%3Acatalinb13+is%3Aopen) · [Merged contributions](https://github.com/pulls?q=is%3Apr+author%3Acatalinb13+is%3Amerged)

Most of my repositories are forks for upstream contributions. I archive them when I’m done with a patch. For releases and support, follow the upstream projects.
