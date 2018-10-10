Workflow for LabNormalityPredictionPipeline.py: __init__, Call SupervisedLearningPipeline's __init__, then _build_raw_feature_matrix, _build_processed_feature_matrix, and  
_train_and_analyze_predictors.

For _build_raw_feature_matrix(), it basically calls Class LabNormalityMatrix's __init__ function, which _query_patient_episodes, _add_features, and calls Class FeatureMatrix's _build_matrix.  