* * *
> WARNING: This document may contain outdated terminology. It was lifted from an internal Numenta document with the last revision in June 2013.

* * *

This document is intended to describe the classification ability of Grok
within the engine, API server and client libraries.

The classification API provides the ability to give labels to each point
in a prediction stream. The model uses the labeled points as example
classifications and will identify similar points later in the prediction
stream. When a label is added or removed, all points after the point
where the label is added or removed will be reclassified and the labels
will be updated.

The model will automatically label points with an anomalyScore above a
threshold. When the threshold is updated, all points will be
recalculated based on the new threshold values.

For details on the API and client library additions of Grok
Classification, see the document Grok Classification API.docx.

10,000 foot view
----------------

The main function of the classifier is to take in model state, represent
it using a vector, and assign a labeling of if the vector is anomalous
or not. Currently, the classifier uses the KNN algorithm that assigns
the vector in question the labeling of the closest vector stored in the
KNN. The KNN only includes anomalous vectors for efficiency and uses a
maximum distance parameter to ensure only vectors within a certain
distance share a label.

Anomaly Classification in the Engine 
=====================================

Set Up
------

An anomaly model is specified by using the **TemporalAnomaly** inference
type. Additional properties are exposed to control the behavior of the
auto detection of anomalies.

The properties are explained in greater detail in section 2.2.

### Using Description.py File

The additional properties can be specified in the description.py file as
follows:

```json
config = { ...,
    "modelParams": { ...,
        "inferenceType": "TemporalAnomaly",
        "anomalyParams": {
            "autoDetectThreshold": 1.1,
            "autoDetectWaitRecords": 1000,
            "anomalyCacheRecords": 1000
        }
    }
}
```

### expDescription and ExpGenerator

ExpGenerator can automatically create description.py file with these
properties using the experiment description properties:

```json
expDescription = {
    ...,
    "inferenceType": "TemporalAnomaly",
    "anomalyParams": {
        "autoDetectThreshold": 1.1,
        "autoDetectWaitRecords": 1000,
        "anomalyCacheRecords": 1000
    },
    ...
}
```

Additional Model Properties
---------------------------

Anomaly models expose additional properties that may be set through the
API using commands. These properties are internal to an AnomalyModel and
are exposed through various methods of
grokengine/production/modelrunner.py.

### anomalyThreshold

Anomaly models may automatically flag anomalies by specifying a
threshold on the anomaly score. This is a floating-point number. Values
above 1.0 will label no points and values below 0 will label all points.
Values between 0 and 1 will label points with anomaly scores above the
value.

The default is controlled by the configuration variable
**nupic.model.temporalAnomaly.auto\_detect\_threshold** currently set to
1.1.

### trainRecords

This property specifies the number of records to wait until the model
begins to automatically flag anomalies above the threshold. This allows
the model to wait until after the initial learning is done and the
anomaly scores settle down.

This defaults to the number of post-aggregated records in the stream at
the start of the swarm.

### cacheSize 

This property specifies the number of records the model will store in
its internal cache. Only points within this cache can have their set of
labels updated. These cached records will be recomputed when labels are
added/removed or the threshold is updated. The larger this number, the
further back in the prediction stream labels may be added/removed.
Increasing this number will increase the model’s memory footprint.

### classificationVectorType

This property specifies the vectory that is used for classification.
Values:

**1** - uses the TP active cells after learning

**2** - concatenates the SP active columns with the SP columns that were
predicted but did not become active.

Default is set to 1.

### \_classificationMaxDist

This property indicates the maximum distance two vectors may be for a
vector to be labeled. The distance is calculated using rawOverlap of two
vectors.

Exposed Model Commands
----------------------

The anomaly parameter are modified and accessed via model commands
through the API. These are exposed from
grokengine/production/modelrunner.py where commands are processed. The
commands exposed are:

**getLabels** - returns list of labels

**addLabel** - add a label to a group of points

**removeLabels** - removes labels from a group of points

**setAutoDetectThreshold** - set the threshold and re-compute

**getAutoDetectThreshold** - get the current threshold

**setAutoDetectWaitRecords** - set the trainRecords and re-compute

**getAutoDetectWaitRecords** - get the trainRecords value

These commands are exposed through the API and are outlined in more
details in the Grok Classification API document.

Anomaly Model Network
---------------------

An anomaly model adds an instance of the
**KNNAnomalyClassificationRegion** to the network of the model. This new
region is added via the model helper command
\_**addAnomalyClassifierRegion**. The region is connected to the sensor,
SP, and TP regions. The region is hooked to the SP’s bottomUpOut or to
the encoder’s dataOut in the event of no SP. The region is also hooked
up to the TP’s topDownOut and lrnActiveStateT and raises an exception in
the event of no TP. These three inputs from the SP/encoder and the TP
are used for the classification vector used within the classification
region.

Since the current network system does not permit values of strings to be
transmitted from region to region, the
**KNNAnomalyClassificationRegion** has no outputs. Instead, the region
exposes the command **getLabelResults** to get the resulting list of
labels for a point after running the **compute** method.

KNNAnomalyClassificationRegion
------------------------------

The KNNAnomalyClassificationRegion is the main host of anomaly
classification. Internally, the region has a KNNClassifierRegion and
supporting plumbing and functionality. The main role of the
KNNAnomalyClassificationRegion is to correctly compute and update
records based on the model’s encoder/SP/TP state and feed them into the
KNNClassifierRegion appropriately. The KNNClassifierRegion is then
responsible for classifying points as anomalies.

### KNNClassifierRegion

The KNNAnomalyClassificationRegion has a KNNClassifierRegion internally.
The default properties of this KNNClassifierRegion uses K=1 and stores
up to 1000 patterns before it begins to replace them.

### compute

The main function of the region is the compute() function. It processes
the inputs, calculates the appropriate classification vector and runs
classification. It does not return anything and stores the results
internally.

### getLabelResults

Since the CLA network cannot pass string values between regions, the
output of the **KNNAnomalyClassificationRegion** is stored internally
and accessed through the helper method **getLabelResults**. This method
returns a list of strings that are the labels of the previously computed
step.

Classification Steps
--------------------

### Construct Classification Record

The region first constructs a \_CLAClassificationRecord (see section
2.7) from the state of the model. This will be used to generate the
resulting labels of the compute step.

### Wait for training

The assumption is that all points before trainRecords are valid and not
anomalous. Thus, compute skips categorizing all points before
trainRecords.

### Classify

For records after the training phase, they are run through
classification and added to the KNN if they are found to be anomalous.
The resulting labels are stored internally for access by the model.

### Parameter Updates

Upon updating a parameter, all the internal records that may have been
impacted are recomputed. The getLabels() command then provides a way for
the user to get the new labels.

\_CLAClassificationRecord
-------------------------

Each step of the TemporalAnomaly model creates an instance of
\_CLAClassificationRecord which stores the classification vector, the
anomaly score, the ROWID, and the set of labels of the record. The model
stores an internal cache of these records to be able to quickly access
and recomputed the labels on user input.

Labelings
---------

The KNNAnomalyClassificationRegion has some additional plumbing to
support additional labels. Each set of labels is given a unique value
and then added to the KNNClassifierRegion. This means that a new point
will be classifier to the combination of labels instead of classified on
each labeling independently. To help facilitate this functionality these
helper functions are provided within the region:

\_**categoryToLabelList** - Takes an integer representing the unique
list of labels and returns the list of labels.

\_**labelListToCategoryNumber** - Takes a list of labels and returns a
single value representing the unique combination of labels.

\_**labelToCategoryNumber** - Takes a single label and returns an
integer representation

This takes each label and represents it as a power of two. Thus, the sum
of the integer representations of a list of labels is unique to that
list.

Future Work 
============

Multiple Labels
---------------

Currently, each unique set of labels is stored as a single
classification. On classification, a record takes on the labels of the
nearest neighbor within a maximum distance. However, it may be desired
to create a separate classifier for each label. This would give better
flexibility upon labeling new records.

Storage Parameters
------------------

Currently the KNN will store a maximum of 1,000 points and then will
begin to replace classified points.

Labeling Sensitivity
--------------------

Currently the KNN stores only anomalous vectors and uses a distance
metric to determine a valid labeling. Instead, storing all vectors will
remove the need for a distance metric and make the anomalous labels
based on the data instead. Furthermore, the KNNClassifierRegion uses K=1
which may be very sensitive when going to a more general system.
