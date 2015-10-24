Models are used by the Online Prediction Framework (OPF). However, "The OPF does not create models. It is up to the client code to figure out how many models to run, and to instantiate the correct types of models"

## Important modules

[`nupic.frameworks.opf.modelfactory`](https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/modelfactory.py)

## Types of Model

### CLAModel

[`nupic.frameworks.opf.clamodel.CLAModel`](https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/clamodel.py)

Standard model to apply the CLA to the OPF.



### TwoGramModel

[`nupic.frameworks.opf.two_gram_model.TwoGramModel`](https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/two_gram_model.py)

...

### PreviousValueModel

[`nupic.frameworks.opf.previousvaluemodel.PreviousValueModel`](https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/previousvaluemodel.py)

Takes the current sensor input and predicts that the next input will be that value, with the probability of 1.  

...

### Custom

You can subclass [`nupic.frameworks.opf.model.Model`](https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/model.py) to create your own OPF model.

## ModelFactory

The OPF provides a ModelFactory class that can simplify the process of creating new models. 
`nupic.frameworks.opf.modelfactory.ModelFactory` takes a configuration, `modelParams`, which is a declaration of parameters as a nested `dict`.

If you create your own Model subclass, you will need to create this yourself as ModelFactory will not know what to do here.

### modelParams schema

For demonstrated usage, see the hotgym and cpu examples.

#### Version 1: 

<dl>

<dt>
model
</dt>
<dd>String field. Controls the type of model which will be created by ModelFactory. Values are case sensitive.<br> Legal values include:
<ul>
<li>"CLA" => <a href="https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/clamodel.py"><code>nupic.frameworks.opf.clamodel.CLAModel</code></a></li>
<li>"TwoGram" => <a href="https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/two_gram_model.py"><code>nupic.frameworks.opf.two_gram_model.TwoGramModel</code></a></li>
<li>"PreviousValue" => <a href="https://github.com/numenta/nupic/blob/master/src/nupic/frameworks/opf/previousvaluemodel.py"><code>nupic.frameworks.opf.previousvaluemodel.PreviousValueModel</code></a></li>
</ul>
</dd>

<dt>
version
</dt>
<dd>Integer field. Describes the format of the modelParams dict.</dd>

<dt>
predictAheadTime
</dt>
<dd>
...
</dd>


<dt>
modelParams
</dt>
<dd>
<code>dict</code> field. Defines the parameters for the model.
  <dl>
  <dt>anomalyParams</dt>
  <dd>
    <dl>
      <dt>anomalyCacheRecords</dt><dd>... can be None</dd>
      <dt>autoDetectThreshold</dt><dd>... can be None</dd>
      <dt>autoDetectWaitRecords</dt><dd>... can be None</dd>
    </dl>
  </dd>
  <dt>inferenceType</dt><dd>String field. The type of inference that this model will perform. <br> Legal values include <ul><li>TemporalAnomaly</li><li>TemporalNextStep</li><li>TemporalMultiStep</li></ul></dd>

  <dt>sensorParams</dt>
  <dd>
  <code>dict</code> field.
    <dl>
    <dt>verbosity</dt><dd>Integer field. Sensor diagnostic output verbosity control. When greater than 0, the sensor region prints out on screen what it's sensing at each step.</dd>

   <dt>aggregationInfo<dt>
   <dd><code>dict</code> field. Controls which field in the modelInput are aggregated and by how much.<br> This example will tells the model to aggregate the consumption and sum fields into hour bins.
<pre>{
        'days': 0,
        'fields': [('consumption', 'sum')],
        'hours': 1,
        'microseconds': 0,
        'milliseconds': 0,
        'minutes': 0,
        'months': 0,
        'seconds': 0,
        'weeks': 0,
        'years': 0
}</pre></dd>

    <dt>encoders</dt><dd><code>dict</code> field.</dd>
    </dl>
  </dd>

  <dt>sensorAutoReset</dt>
  <dd><code>dict</code> field that accepts <code>None</code>. Controls the period for automatically-generated resets from a <code>RecordSensor</code>. Legal values include:
<ul>
<li><code>None</code> => disable automatically-generated resets. (They are also disabled if all of the specified values evaluate to 0).
<li><code>dict(kwargs)</code> where <code>kwargs</code> is combination of the following: <code>days</code>, <code>hours</code>, <code>minutes</code>, <code>seconds</code>, <code>milliseconds</code>, <code>microseconds</code>, and <code>weeks</code>, e.g. `dict(days=1,hours=12)`</li>
</dd>
  </dl>
</dd>

<dt>spEnable</dt>
<dd>Boolean field. Controls whether spatial pooling (SP) is enabled.</dd>

<dt>spParams</dt>
<dd>
  <dl>
    <dt>spVerbosity</dt><dd>Integer field. Controls the verbosity of the spatial pooling. Legal values are 0-6.</dd>
    <dt>globalInhibition</dt><dd>Integer field.</dd>
    <dt>columnCount</dt><dd>Integer field. Controls the number of cell columns in the cortical region. Should be the same number as the temporal pooling.</dd>
    <dt>inputWidth</dt><dd>Integer field.</dd>
    <dt>maxBoost</dt><dd>Float field.</dd>
    <dt>numActivePerInhArea</dt><dd>Integer field. Controls the maximum number of active colums in the spatial pooling region's output. When there are more columns than the maximum, weaker columns are suppressed.</dd>
    <dt>seed</dt><dd>Integer field.</dd>
    <dt>coincInputPoolPct</dt><dd>Float field. Controls what percent of columns' receptive fields are available for potential synapses. At initialization time, we will choose <code>coincInputPoolPct * (2*coincInputRadius+1)^2</code></dd>
    <dt>synPermConnected</dt><dd>Float field. Controls the default threshold of when synapses are deemed to be connected. Any synapse whose permanence value is above the connected threshold is a "connected synapse", meaning it can contribute to the cell's firing. Typical value is 0.10. Cells whose activity level before inhibition falls below <code>minDutyCycleBeforeInh</code> will have their own internal <code>synPermConnectedCell</code> threshold set below this default value.</dd>
    <dt>synPermActiveInc</dt><dd>Float field.</dd>
    <dt>synPermInactiveDec</dt><dd>Float field.</dd>
  </dl>
</dd>

<dt>tpEnable</dt>
<dd>Whether temporal pooling (TP) is enabled. Legal values include <code>True</code> and <code>False</code>. TP is necessary for making temporal predictions, such as predicting subsequent inputs. Without TP, the model is only capable of reconstructing missing sensor inputs (via spatial pooling).</dd>

<dt>tpParams</dt>
<dd>
  <dl>
    <dt>verbosity</dt><dd>Integer field. Controls the output of the temporal pooling. Legal values are 0-6/</dd>
    <dt>columnCount</dt><dd>Integer field. Controls the number of cell columns in the cortical region. Should be the same number as spatial pooling.</dd>
    <dt>cellsPerCount</dt><dd>Integer field. Controls the number of cells, i.e. states, that are allocated per column.</dd>
    <dt>inputWidth</dt><dd>Integer field.</dd>
    <dt>seed</dt><dd>Integer field.</dd>
    <dt>temporalImp</dt><dd>String field. Selects which implementation of Temporal Pooling to use. Legal values include cpp.</dd>
    <dt>newSynapseCount</dt><dd>Integer field that accepts <code>None</code>. Controls the count of new synapse formation. When set to <code>None</code>, use the value of <code>spNumActivePerInhArea</code>.</dd>
    <dt>maxSynapsesPerSegment</dt><dd>Integer field. Controls the maximum number of synapses per segment. > 0 for fixed-size CLA. -1 for non-fixed-size CLA.</dd>
    <dt>maxSegmentsPerCell</dt><dd>Integer field. Controls the maximum number of segments per cell. > 0 for fixed-size CLA. -1 for non-fixed-size CLA.</dd>
    <dt>initialPerm</dt><dd>Float field.</dd>
    <dt>permanenceInc</dt><dd>Float field.</dd>
    <dt>permanenceDec</dt><dd>Float field that accepts <code>None</code>. Controls the permanence decrement. If set to <code>None</code>, defaults to the value of <code>tpPermanenceInc</code>.</dd>
    <dt>globalDecay</dt><dd>Float field.</dd>
    <dt>maxAge</dt><dd>Integer field.</dd>
    <dt>minThreshold</dt><dd>Integer field that accepts <code>None</code>. Controls the minimum number of active synapses for a segment to be considered during search for the best-matching segments. If <code>None</code> is given, then use the default value.</dd>
    <dt>activationThreshold</dt><dd>Integer field that accepts <code>None</code>. Controls the segment activation threshold. A segment is active if it has &lt;= <code>tpSegmentActivationThreshold</code> connected synapses that are active due to <code>infActiveState</code>. If <code>None</code> is given, then use the default value.</dd>
    <dt>outputType</dt><dd>String field. Legal values include "normal".</dd>
    <dt>pamLenth</dt><dd>Integer field. "Pay Attention Mode" length. This tells the Temporal Pooler how many new elements to append to the end of a learned sequence at a time. Smaller values are better for datasets with short sequences, higher values are better for datasets with long sequences.</dd>
  </dl>
</dd>

<dt>clParams</dt>
<dd>
 <dl>
  <dt>regionName</dt><dd>...</dd>
  <dt>clVerbosity</dt><dd>Integer field. Controls the classifier diagnostic output verbosity. Legal values are the integers 0-6 inclusive.</dd>
  <dt>alpha</dt><dd>Float field. Controls how fast the classifier learns and forgets. Higher values make it adapt faster, meaning it forgets older patterns more quickly.</dd>
  <dt>steps</dt><dd>Integer field. This is set after the call to <code>updateConfigFromSubConfig</code> and is  computed from the <code>aggregationInfo</code> and <code>predictAheadTime</code>.</dd>
 </dl>
</dd>

<dt>trainSPNetOnlyIfRequested</dt><dd>...</dd>

</dl>
