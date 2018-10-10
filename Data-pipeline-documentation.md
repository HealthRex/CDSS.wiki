Workflow for **LabNormalityPredictionPipeline**.py: 
(1) _build_raw_feature_matrix, 
(2) _build_processed_feature_matrix, and 
(3)_train_and_analyze_predictors. 
Among these, (1) will be mostly affected if we are changing the data source (i.e. non-Stanford data). 

(1)_build_raw_feature_matrix() basically calls Class LabNormalityMatrix's __init__ function, which (1.1)_query_patient_episodes by 
(1.1.1) Randomly querying an estimated number of patients who ordered the panel before (by first querying and computing _get_average_orders_per_patient, then applying 'RANDOM()' in a second query), 
(1.1.2) do a CORE query of basic episode/outcome information of these patients' episodes), 

(1.2)_add_features (let _factory to write the following feature into TempFiles: 
(1.2.1.) Previous panel time counts, 
(1.2.2) Summary features of components, 
(1.2.3) Other general features in Class FeatureMatrix, including cycles of admit time, birth/death, race, sex, treatment_team (for these three a function addClinicalItemFeatures is uniformly used, which obtains CORE information clinicalItemEvents from the intermediate clinical_item table, and process uniformly with _processClinicalItemEvents), comorbidity, flowsheet, and general lab_components), and 

(1.3) calls Class FeatureMatrix's _build_matrix (which calls its _factory to gather all TempFile iterators of various features and write into row-by-row, or episode-by-episode).  

Routine change for **ComponentNormalityPredictionPipeline**.py: 
(1.1.1) To _get_random_patient_list, instead of doing two steps and applying 'RANDOM()' in the SQLQuery, do one query that obtains all relevant patients, compute their mean, and use numpy.random.choice to randomly pick. 
(1.1.2) Modify the CORE query accordingly (base_name instead of proc_code). Note that a table join is still necessary since pat_id information does not appear in the stride_order_result table. 

