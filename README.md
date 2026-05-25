# CS677 Project — U-Net Seismic Fault Detection

**Author:** Hatem AlSakhboori  
**Course:** CS677 — Spring 2026

PyTorch U-Net for fault detection on 2D seismic sections (ISSAP20 dataset).

## Repository layout

```
CS677_Project/
├── Copy of UNet_Fault_Detection_Rewritten.ipynb   # main notebook
├── data/              # place .sgy files here (not tracked in Git)
├── models/            # trained weights saved here (not tracked in Git)
├── final/             # report and presentation
├── seismic1.png       # sample inputs / outputs for inference demo
├── seismic2.png
├── sesmiclabel.png
└── actual_results.png
```

## Files too large for GitHub

These files are **not** in this repository (GitHub’s limit is 100 MB per file). Download the seismic volumes from Google Drive and place them in `data/`:

| File | Approx. size | Location after download |
|------|-------------|-------------------------|
| `issap20_Pp.sgy` | ~184 MB | `data/` |
| `issap20_AI.sgy` | ~184 MB | `data/` |
| `issap20_Fault.sgy` | ~184 MB | `data/` |

**Download:** [Equinor Synthetic model (Google Drive)](https://drive.google.com/drive/folders/1jJhpmoAsMmA-kB1dL1lGDW_aRSTbkprV?usp=drive_link)

That folder also includes `example_load_seismic_segyio.ipynb` and `FORCE_model_Info.pptx` (dataset documentation).

The trained checkpoint `models/unet_fault.pth` (~132 MB) is also excluded from Git. Run the notebook to generate it locally, or copy your own checkpoint into `models/` after training.

## Quick start

1. Create a virtual environment and install dependencies (`torch`, `segyio`, `numpy`, `matplotlib`, etc.).
2. Add the three `.sgy` files under `data/`.
3. Open and run `Copy of UNet_Fault_Detection_Rewritten.ipynb`.

See the notebook header for Colab vs local path setup.
