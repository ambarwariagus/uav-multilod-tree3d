# Automated Multi-Level of Detail Urban Tree Reconstruction from UAV Imagery Using Self-Training-Based Tree Crown Delineation

Official implementation repository accompanying the manuscript submitted to *Geomatica* (Elsevier).

> [!NOTE]
> The full source code will be published upon acceptance of the manuscript.

## Overview

`uav-multilod-tree3d` provides the scripts, Colab-compatible notebooks, and configuration parameters for an automated operational pipeline that transforms pre-generated UAV photogrammetric products (RGB orthophoto, nDSM, and DTM) into standardized **OGC CityJSON v2.0** 3D urban tree models across three Levels of Detail (**LoD1–LoD3**):

1. **Individual Tree Crown Delineation (ITCD):** Mask R-CNN (`ResNet50-FPN`, initialized with OAM-TCD weights) trained via non-iterative teacher–student self-training with confidence-threshold filtering (`0.7`) and **Large Scale Jittering (LSJ)** augmentation.
2. **Area-Scale Spatial Refinement (DC-GNMS):** Divide-and-Conquer Geometric Non-Maximum Suppression to resolve intra-tile overlap and inter-tile boundary fragmentation across tiled UAV orthophotos.
3. **Tree Parameter Extraction:** Automated extraction of crown centroid (horizontal stem proxy), crown area, Minimum Rotated Rectangle (MRR) crown diameter, nDSM tree height, architectural crown-base proxy (`0.25 H_tree` with slope compensation), and allometric DBH proxy.
4. **Multi-LoD CityJSON Reconstruction & Validation:** Generation of CityJSON v2.0 `SolitaryVegetationObject` models at **LoD1** (crown extrusion), **LoD2** (parametric paraboloid + cylindrical trunk), and **LoD3** (nDSM-triangulated watertight crown with local despike filtering and edge beveling), validated with `cjval` and `val3dity`.

![Overview of the automated multi-LoD urban tree reconstruction pipeline](assets/pipeline_overview.png)

## Repository Structure

```text
uav-multilod-tree3d/
├── itcd/                                     # Core ITCD package (tiling, Mask R-CNN, georeferencing, NMS)
│   ├── __init__.py                           # Package exports
│   ├── config.py                             # ITCDInferenceConfig dataclass
│   ├── tiling.py                             # Raster splitting and tiling utilities
│   ├── detector.py                           # Detectron2 inference engine
│   ├── converter.py                          # RLE bitmask to polygon vectorization
│   ├── georeference.py                       # Pixel to GIS coordinate projection
│   ├── spatial_nms.py                        # Baseline Spatial NMS (from itcd-domain-aware)
│   ├── dc_gnms.py                            # Divide-and-Conquer Geometric NMS (planned)
│   └── pipeline.py                           # Automated end-to-end ITCD pipeline runner
├── tree_params/                              # Tree parameter extraction & allometric DBH estimation
├── tree_cityjson/                            # MATLAB scripts for LoD1–LoD3 reconstruction & CityJSON v2.0 export
│   ├── gen_svo_lod1_val.m                    # LoD1 CityJSON v2.0 generator (crown footprint extrusion)
│   ├── gen_svo_lod2_val.m                    # LoD2 CityJSON v2.0 generator (parametric paraboloid + trunk)
│   └── gen_svo_lod3_val.m                    # LoD3 CityJSON v2.0 generator (native nDSM crown mesh + edge taper)
├── notebooks/
│   └── run_inference.ipynb                   # Google Colab inference & post-processing notebook
├── configs/                                  # Default training, DC-GNMS, and 3D modeling parameters
├── examples/
│   ├── sample_input/                         # Sample RGB tile, nDSM/DTM clip, and raw tile predictions
│   └── sample_output/                        # Refined GeoPackage crowns & validated LoD1–LoD3 CityJSON
├── assets/
│   └── pipeline_overview.png                 # Pipeline illustration figure
├── .gitignore
├── pyproject.toml                            # Package build & metadata configuration
├── requirements.txt                          # Python dependencies
└── LICENSE
```

## Key Default Parameters

| Module | Parameter | Default Value |
| :--- | :--- | :--- |
| Self-training | Pseudo-label confidence threshold | `0.7` |
| Self-training (LSJ) | ResizeScale / FixedSizeCrop | `0.1–2.0` / `1024 × 1024 px` |
| DC-GNMS | Center/Edge inward offset ($\delta$) | `1.0 m` |
| DC-GNMS | Intra-/Inter-tile NMS metric & threshold ($\tau_{\mathrm{NMS}}$) | `IoMin`, `0.50` |
| DC-GNMS | Cross-Zone Filter metric & threshold ($\tau_{\mathit{cross}}$) | `IoA`, `0.15` |
| DC-GNMS | Minimum crown area / DP simplification ($\epsilon$) | `2.0 m²` / `0.05 m` |
| 3D Modeling | Architectural trunk-height proxy ($H_{\mathrm{trunk}}$) | `0.25 H_tree` (clipped `[0.20, 0.55] H_tree`) |
| 3D Modeling (LoD3) | Local despike filter / Edge beveling | `1.5 m` radius, `2.5σ` / `12%` radius (max `1.0 m`) |

## Trained Model Weights

Trained Mask R-CNN (`M3`: Self-training + LSJ) weights and model card will be hosted on Hugging Face:

- **Hugging Face:** `<https://huggingface.co/ambarwariagus/maskrcnn-urban-tree-selftraining>` *(to be updated upon upload)*

## Environment & Installation

Experiments were conducted on Google Colab Pro (Tesla T4 GPU, 15 GB VRAM) with:

- Python `3.12.13`
- PyTorch `2.10` (CUDA `12.8`)
- Detectron2 `0.6`
- Geospatial & 3D libraries: `geopandas`, `shapely`, `rasterio`, `scipy`, `numpy`, `cjio`
- MATLAB (for LoD1–LoD3 3D tree reconstruction and CityJSON export in `tree_cityjson/`)

```bash
git clone https://github.com/ambarwariagus/uav-multilod-tree3d.git
cd uav-multilod-tree3d
pip install -r requirements.txt
pip install -e .
```

## Validation Tools

Generated CityJSON v2.0 models were validated using:
- **Schema validation:** [cjval](https://validator.cityjson.org/)
- **3D geometry & topology validation:** [val3dity](https://github.com/tudelft3d/val3dity)

## Data Availability

Sample inputs and validated LoD1–LoD3 CityJSON outputs are included in `examples/` to support reproducibility. Full-resolution UAV orthophotos, nDSM, and DTM datasets for Cimahi City and Sumur Bandung District are subject to institutional access restrictions from **PT Inovasi Mandiri Pratama** and the **Indonesian National Land Agency (BPN)** and are not redistributed in this repository.

## Citation

If you use this code or model weights in your research, please cite:

```bibtex
@article{ambarwari2026automated,
  title   = {Automated Multi-Level of Detail Urban Tree Reconstruction from UAV Imagery Using Self-Training-Based Tree Crown Delineation},
  author  = {author1, author2, author3, author4, and author5},
  journal = {Geomatica},
  year    = {202X},
  note    = {Under review}
}
```

## License

This repository is released under the **MIT License**. See [LICENSE](LICENSE) for details.
