## Summary
Heart-rate variability research depends on clean heartbeat data, but wrist- and arm-worn PPG sensors are easily corrupted by movement and breathing. This repo documents the data-cleaning and quality-control protocol I designed for the Granny Green study at UCSD's XR Lab. It validates each window of PPG-green data from an EmotiBit sensor against:
- **Respiration**: Using 9-24 breaths/min window as recommended by Laborde et al.(2017)
- **Participant movement**: burst-movement detection to drop motion-corrupted windows
- **Published QC thresholds**: N/A - Currently in v0 of cleaning/QC protocol

**Current Result:** 34.5% of intervals dropped, largely due to 0-values in the respiration measurements, indicating that there were a significant number of windows in which respiration belt was not tight enough(the green light on the vernier respiratory belt was not on the entire time).

The rest of this README is internal documentation for the lab's data-cleaning team.

### Where To Find The Data Files
- Case Study 2.1 Data Files: Google drive link under my name in the "Assigned Data Files" tab on the main Data Cleaning team google sheets
- Respiratory Data File: In the google drive under /03_RA TEAM & Training/Practice Data/Case Study 1/Respiratory/
    - It's the csv file Ellah put in there
    - In my file structure I placed it in a folder called /unofficial-data-files in the root directory. This keeps respiratory data separate from emotibit data. The code assumes this file structure.

### Important Notes
- This Emotibit data(Case Study 2.1) was from the arm. The paper I used for the PPG quality control rules also placed their emotibits on the arm.
- We are deriving heartbeat data from PPG-Green, as we did not have the Polar H10 belt when this participant did the study.

### CURRENT ISSUES
- It is not yet fully reusable on other case studies. Reasons why are:
    - Future case studies will have Polar ECG data
    - Other case studies might not have respiration data(this one only has it unofficially)
    - The current PPG-Peak-Detection protocol makes sense with emotibit arm placement, but other case studies use the wrist.
    - The movement drop thresholds are based on burst movement, but for a participant who moved more(fidgiting and whatnot), we might need to reconsider
    - Some cross-check cells in ppg-peak-detection may crash on other case studies, but we also need to evaluate which cross checks we actually are going to stick with. 
    - See /human-docs/reusability.md for a more detailed description.
