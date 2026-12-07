# DFT+U Investigation of La-Zn Co-doped M-type SrFe₁₂O₁₉

This repository contains the input files, raw data, and analysis scripts associated with our manuscript:
**"A DFT+U investigation of the structural stability and magnetic properties of La–Zn co-doped M-type SrFe₁₂O₁₉"** (Submitted to *Computational Materials Science*).

## 1. Computational Details

All first-principles calculations were performed using the **VASP** code (Version 6.2.1). 

* **Exchange-Correlation Functional**: PBE (Perdew-Burke-Ernzerhof) generalized gradient approximation.
* **DFT+U Parameters**: A Hubbard *U* value of 5.3 eV was applied to the Fe 3d states.
* **Plane-wave Cutoff**: 500 eV.
* **k-point Mesh**: 5*5*2 Monkhorst-Pack grid.

## 2. Data Processing & Visualization

The raw output data was processed and visualized using **VaspKit** (Version 1.3.5) and VESTA. 

## 3. Directory Structure

The repository is organized into 10 main directories, each corresponding to a specific structural configuration of the pristine or La/Zn co-doped SrFe₁₂O₁₉. The 10 configurations are named as follows:

* **`SrM/`**: The pristine M-type SrFe₁₂O₁₉ structure.
* **`4f1N/`** & **`4f1F/`**: Zn substitutions at the 4f₁ Wyckoff site (N and F denote different substitution configurations).
* **`4f2N/`** & **`4f2F/`**: Zn substitutions at the 4f₂ Wyckoff site.
* **`2a/`**: Zn substitutions at the 2a Wyckoff site.
* **`12kN/`** & **`12kF/`**: Zn substitutions at the 12k Wyckoff site.
* **`2bN/`** & **`2bF/`**: Zn substitutions at the 2b Wyckoff site.

Inside each of these 10 structure directories, the VASP files are further categorized into 5 subdirectories based on the computational workflow:

* **`structure_optimization/`**: Input and output files for the initial structural relaxation.
* **`static_scf/`**: Files for the static self-consistent field (SCF) calculations.
* **`nscf_dos/`**: Files for the non-self-consistent field (NSCF) calculations used to obtain the Density of States (DOS).
* **`nscf_band/`**: Files for the NSCF band structure calculations.
* **`MAE/`**: Files related to the Magnetic Anisotropy Energy (MAE) calculations.

## 4. Citation

If you use the data in this repository, please cite our paper:

## 5. Contact

For any questions regarding the computational methods or data, please contact:

* **Jihua Zhai** (Corresponding Author) - jihuazhai@scu.edu.cn
* **Wang Tian** (Author) -wagntian@stu.scu.edu.cn

