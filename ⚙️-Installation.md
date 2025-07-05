# ⚙️ Installation

Follow these steps to install and run the DNA methylation analysis pipeline in the `DRD_2025_Project` repository.

---

## 📁 1. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/kianinsilico/DRD_2025_Project.git
cd DRD_2025_Project
```
## 🗂️ 2. (Optional) Set Up the Project Structure
If you haven't already created the directory structure, run the setup script in R:

```r
source("scripts/00setup_project_structure.R")
```
This will create necessary folders like data/raw, data/processed, and results/.

## 📦 3. Install Required R Packages
Make sure you're using R version ≥ 4.0. Then run the following commands to install dependencies:
```r
install.packages(c("BiocManager", "gplots", "qqman", "tinytex"))

BiocManager::install(c(
  "minfi", "minfiData", "sva", "shinyMethyl",
  "IlluminaHumanMethylation450kmanifest",
  "IlluminaHumanMethylation450kanno.ilmn12.hg19",
  "AnnotationDbi"
))
```
If you're using a local version of SummarizedExperiment, you can install it like this:
```r
install.packages("./lib/SummarizedExperiment_1.38.0.tar.gz", repos = NULL, type = "source")
```
## 🧪 4. Run the Pipeline
Follow the analysis steps outlined in the docs/FinalReport.Rmd file, or run the scripts sequentially from the scripts/ folder.

Outputs will be saved to the results/ and docs/ directories.

## 🧵 Need Help?
If you run into issues during installation or setup, please open an [Issue](https://github.com/kianinsilico/DRD_2025_Project/issues).