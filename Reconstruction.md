_obsolete_

Reconstruction is the process of producing predictions by "reconstructing" the input bits.  The predicted columns in the [TP](Temporal-Pooler) are used to determine the predicted coincidences (=columns) in the [SP](Spatial-Pooler).  These are then used to determine the predicted input bits based on which input bits are connected to the predicted coincidences.  The predicted input bits are then turned into a predicted value based on the data type.

Reconstruction was replaced by the [CLA classifier](CLA-Classifier), which produces better results.