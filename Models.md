Models are used by the Online Prediction Framework (OPF). However, "The OPF does not create models. It is up to the client code to figure out how many models to run, and to instantiate the correct types of models"

## Important modules

[`nupic.frameworks.opf.modelfactory`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/modelfactory.py)

## Types of Model

### CLAModel

Standard model to apply the CLA to the OPF.

### TwoGramModel

... 

### PreviousValueModel

...

### Custom

You can subclass [`nupic.frameworks.opf.model.Model`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/model.py) to create your own OPF model.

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
<dd>The type of model which will be created by ModelFactory. Values are case sensitive.
<ul>
<li>"CLA" => [`nupic.frameworks.opf.clamodel.CLAModel`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/clamodel.py)</li>
<li>"TwoGram" => [`nupic.frameworks.opf.two_gram_model.TwoGramModel`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/two_gram_model.py)</li>
<li>"PreviousValue" => [`nupic.frameworks.opf.previousvaluemodel.PreviousValueModel`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/previousvaluemodel.py)</li>
</ul>
</dd>

<dt>
version
</dt>
<dd>Format of the modelParams dict.</dd>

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
  <dl>
  <dt>inferenceType</dt><dd>The type of inference that this model will perform. Legal values include <ul><li>TemporalNextStep</li><li>TemporalMultiStep</li><li>...</li></ul></dd>

  <dt>sensorParams</dt>
  <dd>
    <dl>
    <dt>verbosity</dt><dd>Sensor diagnostic output verbosity control. If &gt; 0, then the sensor region will print out on screen what it's sensing at each step.
<ol start="0">
<li>silent</li>
<li>some info</li>
<li>more info</li>
<li>even more info (see compute() in py/regions/RecordSensor.py)</li></ol>
</dd>
    <dt>encoders</dt><dd>...</dd>
    </dl>
  </dd>

  <dt>sensorAutoReset</dt>
  <dd>A `dict` specifying the period for automatically-generated resets from a RecordSensor. Legal values include:
<ul>
<li><b>None</b> => disable automatically-generated resets. (They are also disabled if all of the specified values evaluate to 0).
<li>A combination of the following: `days`, `hours`, `minutes`, `seconds`, `milliseconds`, `microseconds`, and `weeks`, e.g. `dict(days=1,hours=12)`</li>
</dd>
  </dl>
</dd>
</dl>

