<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Motor Fault Detection – QA Documentation</span></h1><h2><span>1. Introduction</span></h2><p><span>This documentation records the quality assurance activities performed on the MATLAB-based Motor Fault Detection project.</span></p><h2><span>2. Testing Summary</span></h2>
Test | Input | Observed Result
-- | -- | --
Healthy motor | Normal_0.mat | HEALTHY
Faulty motor | IR_1.mat | ABNORMAL
Invalid input | Motor choice 11 | Rejected
Dataset generation | AC and BLDC datasets | 51 samples
Model evaluation | Train-test split | 50% accuracy

<h2><span>4. Root Cause Analysis</span></h2><p><span>Each issue was investigated using the Five Whys technique to identify the underlying cause rather than only describing the visible symptom.</span></p><h2><span>5. Corrective Actions</span></h2><ul><li><p><span>Corrected local dataset paths and filenames.</span></p></li><li><p><span>Inspected the DC workbook and deferred classification until reliable labels are established.</span></p></li><li><p><span>Identified the need for correct FFT frequency conversion.</span></p></li><li><p><span>Identified the need for reproducible train-test splitting.</span></p></li><li><p><span>Documented inconsistencies between training and runtime feature extraction.</span></p></li></ul><h2><span>6. Model Evaluation</span></h2><p><span>The preliminary model evaluation produced:</span></p><ul><li><p><span>Accuracy: 50%</span></p></li><li><p><span>Precision: 0.43</span></p></li><li><p><span>Recall: 0.75</span></p></li><li><p><span>F1 Score: 0.55</span></p></li></ul><p><span>The results indicate that further model improvement and validation are required.</span></p><h2><span>7. Project Tracking</span></h2><p><span>GitHub Issues were used to record defects and corrective actions. GitHub Projects was used to organize the five QA issues into Todo, In Progress and Done stages.</span></p><h2><span>8. Conclusion</span></h2><p><span>The QA activity identified five significant software and data-processing issues. Testing, root cause analysis and project tracking were documented to improve the reliability and maintainability of the project.</span></p></body></html><!--EndFragment-->
</body>
</html>