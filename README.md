Run the following lines in PowerShell:

  First, to clone this repository:
git clone https://github.com/leogundersen/CHOHybDeep.git
cd CHOHybDeep

  Second, to launch notebook with compilation capacity:
"C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvars64.bat"

  (Third: launch notebook using "jupyter notebook" / "code")
  
This repository contains the materials and resources relative to the CHOHybDeep project. 
    "Code" section contains the Python files for the Data generation code and the Hybrid model, for single and multiple mAb, with and without rmAb.
    "Data" section contains datasets for all mAbs evaluated, separated into low or high titre mAbs.
    "Excel" section contains the files necessary to generate data without recalculating vmaxmab/coefficients (Generate_new_data = False). It also stores these files when generated.
    "Results" section serves as a repository for previously trained models, useful for run_training = False
