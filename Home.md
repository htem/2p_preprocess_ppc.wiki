Welcome to the 2p_preprocess_ppc wiki!


Master preprocessing script is `new_LD187_preprocessing.m`


## Description of `new_LD187_preprocessing.m`
### Prereqs
% Needs constrained_foopsi https://github.com/epnev/constrained-foopsi
% Needs HarveyLab helper functions (abfload) https://github.com/HarveyLab/helperFunctions
% Needs matlab signal processing toolbox

### Inputs
master path for raw data is `/n/groups/htem/temcagt/datasets/ppc/2P_data` 
original files from Laura are at  
`~/NeuroShare/HarveyLab/Tier2/Former lab members/Laura Driscoll/code_workspace/LD187/Virmen`
`~/NeuroShare/HarveyLab/Tier2/Former lab members/Laura Driscoll/DATA/imaging/PPC/manuscript_mice/LD187`

1. **lineUpSession** synchronizes behavioral data (from virmen) to synchronization signal (pclamp) and saves output to `master/code_workspace/LD187/virmen/`
2. Load suite2p data from `master/scanimage` 
3. Perform deconvolution and export to `master/code_workspace/deconvData`   
Note: `master/code_workspace` has been saved to ext HD, so I've generally loaded it here (on my laptop) for subsequent steps
4. Calculate SNR metrics
