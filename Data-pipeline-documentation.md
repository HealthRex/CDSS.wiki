TODO: add SupervisedLearningPipeline._analyze_predictor_traindata to LNPP.py

Workflow for **LabNormalityPredictionPipeline**.py: 
(1) _build_raw_feature_matrix, 
(2) _build_processed_feature_matrix, and 
(3)_train_and_analyze_predictors. 
Among these, (1) will be mostly affected if we are changing the data source (i.e. non-Stanford data). 

(1)_build_raw_feature_matrix() basically calls Class LabNormalityMatrix's __init__ function, which (1.1)_query_patient_episodes by 
(1.1.1) Randomly querying an estimated number of patients who ordered the panel before (by first querying and computing _get_average_orders_per_patient, then applying 'RANDOM()' in a second query), 
(1.1.2) do a CORE query of basic episode (including outcome_label, which is 'all_components_normal')information of these patients' episodes, 

(1.2)_add_features (let _factory to write the following feature into TempFiles: 
(1.2.1.) Previous panel time counts, 
(1.2.2) Summary features of components, 
(1.2.3) Other general features in Class FeatureMatrix, including cycles of admit time (using addClinicalItemFeaturesByCategory), birth/death, race, sex, treatment_team (for these three a function addClinicalItemFeatures is uniformly used, which obtains CORE information clinicalItemEvents from the intermediate clinical_item table, and process uniformly with _processClinicalItemEvents), comorbidity, flowsheet, and general lab_components), and 

(1.3) calls Class FeatureMatrix's _build_matrix (which calls its _factory to gather all TempFile iterators of various features and write into row-by-row, or episode-by-episode).  

Routine change for **ComponentNormalityPredictionPipeline**.py: 
(1.1.1) To _get_random_patient_list, instead of doing two steps and applying 'RANDOM()' in the SQLQuery, do one query that obtains all relevant patients, compute their mean, and use numpy.random.choice to randomly pick. 
(1.1.2) Modify the CORE query accordingly (base_name instead of proc_code). Note that a table join is still necessary since pat_id information does not appear in the stride_order_result table. The outcome label is now 'component_normal'.
(1.2.1) Add binned counts of previous orders (along with results) of the component, instead of the lab panel. Also reflected in FeatureMatrixFactory.py

Routine change for **MichiganNormalityPredictionPipeline**.py: 
import and execute prepareData_UMich. Change features_to_remove.
sqlite does not have the option to set random_state (seed). 
sqlite does not recognize "CAST(pat_id as int)", but requires sth like "CAST(pat_id as int) as pat_id".
In sqlite, rowcount "always" returns -1 unless you do a fetchall().
PlaceHolder also differs. 
pat_id is in the labs table, so no need to join tables to query all base names. (TODO: still predicting lab_panel? what is in the __main__ that we predict?)
Similar to (1.1.1) in Component prediction. 
For the core function (for three features), add parameters like: clinicalItemType='proc_code', clinicalItemTime='order_time', tableName='labs' to directly query tables avoid using intermediate table. 
Use _queryMichiganItemsByName with these new parameters to replace the original (similarly do _queryMichiganItemsByCategory, TODO: delete the originals). 

Routine change for **UCSFNormalityPredictionPipeline**.py. 