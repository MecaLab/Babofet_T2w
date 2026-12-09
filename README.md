# Babofet_T2w: Fetal Brain MRI Processing Pipeline

This project provides a complete, end-to-end pipeline for processing fetal baboons T2-weighted (T2w) MRI scans. The workflow starts with raw, multi-slice MRI data and produces high-resolution 3D brain volumes, tissue segmentations, and finally, 3D cortical surface models. The pipeline is built upon a BIDS dataset format.

Any doubt? ask DeepWiki : [https://deepwiki.com/MecaLab/Babofet_T2w](https://deepwiki.com/MecaLab/Babofet_T2w)

## How to install ?

To set up the environment for this project, you can follow the steps below. This will ensure that you have all the necessary dependencies installed and that your paths are correctly configured.

```bash
# 1. Clone the repository with its two submodules (LongiSeg and surface_processing, at the pinned versions), and create virtual env using conda
git clone --recurse-submodules git@github.com:MecaLab/Babofet_T2w.git # or https://github.com/MecaLab/Babofet_T2w.git
cd Babofet_T2w
git submodule update --init  # needed only if you cloned without --recurse-submodules (LongiSeg/ and surface_processing/ are empty)
conda create -n longiseg python=3.12  # if an env named longiseg already exists, conda offers to delete it: answer n to keep it
conda activate longiseg
which python  # must be .../envs/longiseg/bin/python; if not (e.g. the python of a module), run "module purge" and activate again
export PYTHONNOUSERSITE=1  # ignore the packages installed with "pip install --user"

# 2. Install PyTorch 2.11.0 first, from the index that matches your machine (https://pytorch.org/get-started/locally/)
python -m pip install --no-cache-dir torch==2.11.0 --index-url https://download.pytorch.org/whl/cpu  # For Linux without GPU (Niolon)
# or
python -m pip install --no-cache-dir torch==2.11.0 --index-url https://download.pytorch.org/whl/cu126  # For Linux with GPU (Mesocentre)

# 3. Install the Python packages of the project, LongiSeg and surface_processing, with the exact versions of requirements.txt
#    (torch is already there, so pip keeps the build installed in step 2)
python -m pip install --no-cache-dir -r requirements.txt -r surface_processing/requirements.txt

# 4. Install LongiSeg (submodule, cloned in step 1) without its dependencies: step 3 installed them all,
#    with difference-weighting 0.1.0 (LongiSeg alone would fetch the latest version)
python -m pip install --no-cache-dir --no-deps -e LongiSeg

# 5. Set paths (Run these lines once to append to your .bashrc (check first with: grep LongiSeg ~/.bashrc), make sure to replace the paths with the actual paths on your system)
echo 'export LongiSeg_raw="/envau/work/meca/data/babofet_DB/2024_new_stuff/LongiSeg_raw"' >> ~/.bashrc
echo 'export LongiSeg_preprocessed="/envau/work/meca/data/babofet_DB/2024_new_stuff/LongiSeg_preprocessed"' >> ~/.bashrc
echo 'export LongiSeg_results="/envau/work/meca/data/babofet_DB/2024_new_stuff/LongiSeg_trained_models"' >> ~/.bashrc

# 6. After editing the file, do
source ~/.bashrc # to activate the new paths
# an easy way to check if it works is to do:
conda activate longiseg # MANDATORY
echo $LongiSeg_raw  # it will display the path you set 

# 7. Check the installation
python -m pip check  # must print "No broken requirements found."
python -c "import torch, ants, longiseg, difference_weighting, monai; print('torch', torch.__version__, '| GPU', torch.cuda.is_available())"
LongiSeg_predict -h | head -3  # must not print "Could not find LongiSeg_raw environment variable"
chmod u+x run_them_all.sh  # Make the main script executable
```

### Submodules

`LongiSeg/` and `surface_processing/` are git submodules: this repository records the exact commit of each one, so every clone uses the same versions.

| Folder | Upstream repository | Pinned commit |
|---|---|---|
| `LongiSeg/` | [MIC-DKFZ/LongiSeg](https://github.com/MIC-DKFZ/LongiSeg) | `eba7e53` |
| `surface_processing/` | [fetpype/surface_processing](https://github.com/fetpype/surface_processing) | `cbf39c9` |

`git submodule status` shows the commit checked out in each folder. A `+` in front of it means the folder is not at the pinned commit.

After a `git pull` that changes a pinned commit, run `git submodule update --init` to move the folders to it.

To use another version of a submodule, check it out in its folder and commit the new pointer, for example:

```bash
git -C LongiSeg fetch
git -C LongiSeg checkout <commit>
git add LongiSeg
git commit -m "LongiSeg: pin <commit>"
```

Keep the table above up to date when you do.

**Workflow:**

1.  🧠 **`nifty_module/`**
    -   **Input**: Raw, multi-slice T2w NIfTI files.
    -   **Process**: This module is responsible for the 3D reconstruction of the fetal brain MRI. It uses **NiftyMIC** to take multiple low-resolution 2D slices and reconstruct them into a single high-resolution, motion-corrected 3D volume. This step is crucial for correcting fetal and maternal movement during the scan.
    -   **Output**: A 3D brain volume (`..._rec-niftymic_desc-brainbg_T2w.nii.gz`).

2.  🎨 **`segmentation_module/`**
    -   **Input**: The 3D reconstructed brain volume from the `nifty_module`.
    -   **Process**: This module performs tissue segmentation on the reconstructed 3D volume. It utilizes **LongiSeg**, a deep learning-based tool, to classify different brain tissues such as gray matter, white matter, and cerebrospinal fluid (CSF).
    -   **Output**: A 3D segmentation mask (`..._desc-longiseg_dseg.nii.gz`).

3.  ✨ **`extraction_module/`**
    -   **Input**: The 3D segmentation mask from the `segmentation_module`.
    -   **Process**: The final module in the pipeline is for surface extraction. It takes the segmentation mask, registers an atlas to the subject's brain, splits the brain into left and right hemispheres, and then extracts the cortical surfaces, particularly the inner surface of the cortical plate (the future white matter surface).
    -   **Output**: 3D surface files for each hemisphere (`..._hemi-L_white.surf.gii` and `..._hemi-R_white.surf.gii`).

---

## Pipeline Overview

The project is organized into three main modules that are designed to be run in sequence. The output of one module serves as the input for the next.

You can run each module independently, but they are designed to work together in sequence for a complete processing workflow.

To do so, ensure that the output from one module is correctly placed in the expected input location for the next module, as defined in `configuration.py`.
Then you can just run the `run_them_all.sh <SUBJECT> <SESSION>` (eg, `./run_them_all.sh sub-Borgne ses-01`)  script to execute the entire pipeline for that module.
Or if you want to run the modules one by one, you can follow the instructions in each module's `README.md` file.

---

## Additional Scripts

### `bids_script/`
This folder contains helper scripts for organizing and managing data according to the Brain Imaging Data Structure (BIDS) format. This ensures that the data is standardized and easily shareable.

## Configuration
The file `configuration.py` contains all the paths for the BIDS dataset, as well as for the inputs and outputs of the different modules. It is the main configuration file for the entire pipeline.

## How to Use

Each module contains its own set of scripts and a detailed `README.md` file with specific instructions on how to run its pipeline.

To process data from start to finish, run the modules in the following order:

1.  **Navigate to `nifty_module/`** and follow its README to reconstruct your raw MRI data.
2.  **Navigate to `segmentation_module/`** and follow its README to segment the reconstructed volumes.
3.  **Navigate to `extraction_module/`** and follow its README to extract the cortical surfaces from the segmentations.