# FMCW Radar Breathing Rate Estimation
## Requirements
- MATLAB R2026


## Setup
1. Download and extract this repository.
2. Download the experimental dataset using the Google Drive link provided in the repository below.
3. Extract the 1023dataset folder into the code directory.

Dataset:
https://github.com/phish-tech/mmWave-Heartbeat-Dataset-Preprocessing-Toolbox-


## Running the Analysis
1. Open `final_proj_script.m` in MATLAB.
2. Right-click the desired `.bin` file and select "Copy as path".
3. Replace the `filename` variable near the beginning of the script with the copied path.
4. Run the entire script.

```matlab
filename = "C:\Users\YourName\Documents\simulated_Raw_0.bin";
```
Expected runtime: Under 1 minute per recording.

## Generating Simulated Data
1. Open `generateDataBin.m`.
2. Modify the desired parameters at the beginning of the script.
3. Run the script.
4. A new `simulated_Raw_0.bin` file will be generated in the same directory.
5. Follow the analysis instructions above.
Expected runtime: Under 1 minute.

## Reference Files
`preprocessing.m` and `hw8_fmcw_main.m` are included for reference only and do not need to be executed.
