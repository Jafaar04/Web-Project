# Web-Project
This project used one dataset: the MIMIC-III Clinical Database Demo v1.4, which is freely available on PhysioNet. It covers 100 patients and 129 hospital admissions.

From that dataset you used four tables:

ADMISSIONS: hospital admission records, used to group diagnoses by admission (HADM_ID).
DIAGNOSES_ICD: the ICD-9 diagnosis codes for each admission, the 1,761 records the network is built from.
D_ICD_DIAGNOSES: the dictionary of ICD-9 code descriptions, used only to label the nodes.
PATIENTS: patient information, used for the patient-level network and the gender breakdown in Fig. 1.

The procedure and ICU tables in MIMIC-III weren't needed.

the report also used the Charlson and Elixhauser ICD-9 coding rules from Quan et al. (2005) to label each node with clinical categories. Those are published lookup tables, not a second dataset, so if you're asked, the accurate answer is one dataset (MIMIC-III Demo) plus these published coding tables for the clinical comparison

All dataset and the code file can be found on this page.
