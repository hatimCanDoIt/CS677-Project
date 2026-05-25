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

## Local data (not in Git)

Download or copy these SEG-Y files into `data/` before training:

- `issap20_Pp.sgy`
- `issap20_AI.sgy`
- `issap20_Fault.sgy`

After training, the notebook saves `models/unet_fault.pth` locally.

## Quick start

1. Create a virtual environment and install dependencies (`torch`, `segyio`, `numpy`, `matplotlib`, etc.).
2. Add the three `.sgy` files under `data/`.
3. Open and run `Copy of UNet_Fault_Detection_Rewritten.ipynb`.

See the notebook header for Colab vs local path setup.
