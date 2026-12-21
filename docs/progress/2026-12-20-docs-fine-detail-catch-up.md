# 2026-12-20 — Docs catch up with Fine detail

Two docs still described Fine detail as it was before 0.4.0:
- **`docs/architecture.md`** listed `repixel-upscale-diffusion` as "not yet offered in the app", and said its
  transformer runs only on Candle. Its row now says Fine detail has been in the app since 0.1.5, with the transformer
  on Candle on a Mac and on Burn elsewhere, taking turns with the VAE on the card.
- **`docs/model-support.md`** said a Windows PC needs a graphics card with at least 8 GB of its own memory for Fine
  detail. It now says 4 GB, with 8 GB marked as the requirement until 2026-12-11. The RTX 3070 figures from 2026-12-09
  are marked as measured before then, and the 4 GB entry adds that day's measurements on the RTX 3070: at most 2.61 GB
  of the card per tile after the first, 4.61 GB briefly on the first tile, and a run that finished on a simulated 4 GB
  card. It is still not tried on a real 4 GB card.

No code changed.
