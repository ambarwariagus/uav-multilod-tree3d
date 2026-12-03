# uav-multilod-tree3d

**Automated Multi-Level of Detail Urban Tree Reconstruction from UAV Imagery Using Self-Training-Based Tree Crown Delineation**

Official implementation repository accompanying the manuscript submitted to *ISPRS Open Journal of Photogrammetry and Remote Sensing* (Agus Ambarwari, Emir Husni, Reza Darmakusuma, Deni Suwardhi, and Nabil Mahmood Hewahi).

## Overview

`uav-multilod-tree3d` provides the scripts, Colab-compatible notebooks, and configuration parameters for an automated operational pipeline that transforms pre-generated UAV photogrammetric products (RGB orthophoto, nDSM, and DTM) into standardized **OGC CityJSON v2.0** 3D urban tree models across three Levels of Detail (**LoD1–LoD3**):

1. **Individual Tree Crown Delineation (ITCD):** Mask R-CNN (`ResNet50-FPN`, initialized with OAM-TCD weights) trained via non-iterative teacher–student self-training with confidence-threshold filtering (`0.7`) and **Large Scale Jittering (LSJ)** augmentation.
2. **Area-Scale Spatial Refinement (DC-GNMS):** Divide-and-Conquer Geometric Non-Maximum Suppression to resolve intra-tile overlap and inter-tile boundary fragmentation across tiled UAV orthophotos.
3. **Tree Parameter Extraction:** Automated extraction of crown centroid (horizontal stem proxy), crown area, Minimum Rotated Rectangle (MRR) crown diameter, nDSM tree height, architectural crown-base proxy (`0.25 H_tree` with slope compensation), and allometric DBH proxy.
4. **Multi-LoD CityJSON Reconstruction & Validation:** Generation of CityJSON v2.0 `SolitaryVegetationObject` models at **LoD1** (crown extrusion), **LoD2** (parametric paraboloid + cylindrical trunk), and **LoD3** (nDSM-triangulated watertight crown with local despike filtering and edge beveling), validated with `cjval` and `val3dity`.

## Repository Structure

```text
uav-multilod-tree3d/
├── notebooks/
│   ├── 01_self_training_maskrcnn_lsj.ipynb   # Teacher–student self-training & LSJ (Google Colab)
│   ├── 02_dc_gnms_postprocessing.ipynb       # Area-scale DC-GNMS & sensitivity analysis
│   └── 03_multilod_cityjson_builder.ipynb    # Parameter extraction & LoD1–LoD3 CityJSON generation
├── src/
│   ├── dc_gnms.py                            # Standalone DC-GNMS implementation
│   ├── tree_parameters.py                    # Geometric parameter extraction & allometric DBH proxy
│   └── cityjson_reconstructor.py             # LoD1, LoD2, and LoD3 CityJSON v2.0 builders
├── configs/
│   └── default_params.yaml                   # Default training, DC-GNMS, and 3D modeling parameters
├── examples/
│   ├── sample_input/                         # Sample RGB tile, nDSM/DTM clip, and raw tile predictions
│   └── sample_output/                        # Refined GeoPackage crowns & validated LoD1–LoD3 CityJSON
├── requirements.txt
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

```bash
git clone https://github.com/ambarwariagus/uav-multilod-tree3d.git
cd uav-multilod-tree3d
pip install -r requirements.txt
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
  author  = {Ambarwari, Agus and Husni, Emir and Darmakusuma, Reza and Suwardhi, Deni and Hewahi, Nabil Mahmood},
  journal = {ISPRS Open Journal of Photogrammetry and Remote Sensing},
  year    = {2026},
  note    = {Under review}
}
```

## License

This repository is released under the **MIT License**. See [LICENSE](LICENSE) for details.
