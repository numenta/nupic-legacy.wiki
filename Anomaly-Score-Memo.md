[OBSOLETE - Needs Editing]

This technical note describes how the anomaly score is implemented and incorporated into the CLA (Cortical Learning Algorithm).

The anomaly score enables the CLA to provide a metric representing the degree to which each record is predictable. For example, if you have temporal anomaly model that is predicting the energy consumption of a building, each record will have an anomaly score between zero and one.  A zero represents a completely predicted value whereas a one represents a completely anomalous value.

In its current form, the user must specify the model as a TemporalAnomaly type to have the model report the anomaly score.

The anomaly score feature of CLA is implemented on top of the core spatial and temporal pooler, and don’t require any spatial pooler and temporal pooler algorithm changes.

## NontemporalAnomaly model

### Description

The first attempt at adding anomaly detection was to detect "non-temporal" anomalies using the state of the spatial pooler. A non-temporal anomaly is defined as a combination of fields that doesn’t usually occur, independent of the history of the data.

### Computation

Since NontemporalAnomaly models have no temporal pooler, the anomaly score is based on the state within the spatial pooler.  

To compute the nontemporal anomaly score, we first compute the "match" score for each winning column after inhibition

![equation](http://latex.codecogs.com/gif.latex?match_%7Bcol_%7Bk%7D%7D%20%3D%20overlap_%7Bcol_%7Bi%7D%7D*dutyCycle_%7Bcol_%7Bi%7D%7D)

Then, to get the anomaly score (how unusual the data is), we take the inverse of the total matches

![equation](http://latex.codecogs.com/gif.latex?anomalyScore%3D%28%5Csum%20_%7Bcol_%7Bi%7D%5Cepsilon%20winningCols%7Dmatch_%7Bcol_%7Bi%7D%7D+1%29%5E%7B-1%7D)

The addition of 1 is to avoid divide by 0 errors.

### Rationale

The purpose of this anomaly score was to detect input records that represented novel or rare input patterns (independent of the rest of the sequence). If an input pattern has a low overlap score with the winning columns, none of the columns match the input very well, indicating that the CLA has not seen a similar pattern before and this pattern is novel. Conversely, if they duty cycles for a given pattern are generally low, this indicates that a pattern has not been seen for a long time, indicating that it is rare.

### Results

This algorithm was run on some artificial datasets. However, the results were not very promising, and this approach was abandoned. The experiment files can be found at: $NUPIC/examples/opf/experiments/anomaly
 
## TemporalAnomaly model

### Description

The next attempt at creating an anomaly score was to use the temporal pooler to detect novel points in sequences. The idea was that this would detect both novel input patterns (because they have not been seen in any sequence) as well as old spatial patterns that occur in a novel context.

### Computation

A TemporalAnomaly model calculates the anomaly score based on the correctness of the previous prediction. This is calculated as the percentage of active spatial pooler columns that were incorrectly predicted by the temporal pooler.

The algorithm for the anomaly score is as follows:

![equation](http://latex.codecogs.com/gif.latex?anomalyScore%3D%5Cfrac%7B%5Clvert%20A_t-%28P_%7Bt-1%7D%5Cbigcap%20A_t%29%5Crvert%20%7D%7B%5Clvert%20A_t%5Crvert%20%7D)

![equation](http://latex.codecogs.com/gif.latex?P_%7Bt-1%7D%3D%5Ctext%7BPredicted%20columns%20at%20time%20t%7D)

![equation](http://latex.codecogs.com/gif.latex?A_%7Bt%7D%3D%5Ctext%7BActive%20columns%20at%20time%20t%7D)

__Note__: Here, a "predicted column" is a column with a non-zero confidence value. This is not exactly the same as having a cell in the predicted state. For more information, refer the "predicted cells vs. confidences" section below.

Thus, an anomaly score of 1 means that no predicted cells became active and represents a completely anomalous record. A score of 0 means all predicted cells became active and represents a completely predicted record.

### Rationale

The reasoning behind this formulation of the anomaly score was that any record that is not predicted is a novel record. This only holds if we have built the predictive model possible, which we assume we have done via training/swarming. If this is not true, then unpredicted records could simply be false positives.

### Results

This anomaly score was first applied to the __\*REDACTED\*__ datasets. Some promising results were observed on one of the turbines, after taking a moving average of the anomaly score. The anomaly score showed a sharp increase a day before an actual breakdown in the turbine occurred. 

This is the anomaly score that is used when a user requests an anomaly detection model via the API. It has since been used on the __\*REDACTED\*__ and other anomaly detection customer problems.

## Other CLA Modifications

In addition to the base anomaly score calculation, several other modifications were made to the CLA to improve the performance of anomaly detection experiments. Many of these changes were made to reduce the number of false positives in the anomaly score, where others were made to improve the recall on known anomalies.

### The "High Tier" issue

#### Description

To fully understand this issue, we need to detail some of the design choices that were made in the spatial pooler. Boosting is behavior that is fundamental to the design of the CLA. However, if the input space is "sparse" (i.e. does not have a rich enough set of patterns), boosting will cause SDR representations to "oscillate" between sets of columns. That is, for a given input pattern, it will have a certain input pattern for some time while the boost values are low. Then, as boost values on unused columns increase, the pattern will eventually be "stolen" by another set of columns, yielding a new SDR for the same pattern. This behavior can happen over and over, having the SDR essentially "oscillate" between different columns.

To mitigate this oscillation, the inhibition logic in the spatial pooler was modified. Any column that had a 100% overlap with it’s inputs is placed into the "high tier" and is automatically designated a winning column, regardless of its overlap score. 

An issue was observed with this system where some columns with a very small overlap score (~3-5 out of a maximum of 40) were being placed in the high tier. This is because they were only connected to a very small section of the input. These columns are selected as part of the winning set even though, in absolute terms, they do not have a very strong match to the input. Because these columns don’t really match the input data, they occur relatively randomly in noisy data and are hard to predict, leading to many more false positives in the anomaly score. Therefore, the average anomaly score was higher because of the presence of these low match columns.

To fix this, we added an option to the spatial pooler to disable this "high tier" behavior. Instead, the winning columns were determined purely using their overlap scores.

#### Results

During the __\*REDACTED\*__ and __\*REDACTED\*__ data quality investigations, a "high tier disabled" version of each experiment was run. While this flag did seem to reduce the average number of false positives on some datasets, for each investigation the anomaly score behaved very erratically when high-tier was turned off. This erratic behavior was never investigated.

### Random Spatial Pooler

#### Description

Another proposed solution to the "high tier" issue (above) was to eliminate learning in the SP altogether. Instead, the SP would be initialized with random permanence values and connections, and then these would remain fixed for the lifetime of the model. Earlier experiments had shown that these models still offer decent predictive accuracy, and would potentially avoid the high tier issue. This solution was named the "random SP" solution.

#### Results

This was also tested on the __\*REDACTED\*__ and __\*REDACTED\*__ datasets. Although using a random SP did not show the same reduction in false positives as eliminating high tier, it still offered significant reductions and did not suffer from any erratic behavior. Therefore, the decision was made to use a random spatial pooler for all anomaly detection models.

### Min n=50

#### Description

During Phase 1 of the __\*REDACTED\*__ data quality investigation, it was noticed that, on some data sets, the anomaly score became very low (0 – 0.2) and stayed within that range for the rest of the dataset. It turned out that this was because a very low n-value was chosen for the predicted field during the swarm (n=28). Because w=21, this mean that the encoding for the input value could only ever differ by 7 bits. That means, 14 or more bits are always predictable, so the anomaly score would never get very high, even when there was an actual anomalous value.

To remedy this solution, we hand-edited (i.e. not using the swarm) the model parameters where n was found to be low. Whenever a model was found where n was less than 50, n was set to 50 (the value of 50 was chose because it was slightly larger than `2 * 21 = 42`, allowing non-overlapping representations to exist). 

#### Results

When then encoder n was set to 50 manually, we saw a great increase in the detection rate of anomalies. Because of this, it was decided that this constraint should be added to the swarm process for anomaly models. That is, the minimum value for n that would be searched would be 50. 

However, after this constraint was added, and the models were re-swarmed, there was an increase in false positives. It was expected that after the change, for those datastreams where n had been swarmed to equal 28, n would be found to be 50 (the new lower bound). However, it turns out that changing the lower bound on those data streams caused the swarm to set n to much higher values (ex. `n = 352`). At the time of writing this document, this `n=50` change is still in place in the code, but it is recommended that it be removed.

### Confidences vs. Predicted Cells

#### Description

To compute the temporal anomaly score, the intention was to compute a normalized count of how many columns were active and not predicted. As an implementation shortcut, the set of predicted columns was computed by looking at columns with non-zero column "confidences." 

However, it was later discovered that columns with non-zero confidences don’t necessarily have any predicted cells in them. To figure out if a cell is in the predicted state, we use the hard match count (the number of active synapses, after taking into account the permanence threshold). However, to compute the confidences for a cell, the Temporal Pooler uses the soft match count (the number of active synapses, regardless of the permanence values). Therefore, the set of columns with non-zero confidences will always be a superset of the columns containing predicted cells.

When this difference was discovered (~April 2013), an option was added to the CLA to compute the anomaly score based on the predicted cells rather than using confidences. 

#### Results

Some experiments using the predicted cells to compute the anomaly score were run on the __\*REDACTED\*__ experiments. However, because these predictions are a subset of the columns with non-zero confidences, the results necessarily had more false positives. As of the time of writing, no change has been made to the computation of the anomaly score based on these results. The anomaly score is still computed using column confidences.