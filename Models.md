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

Version 1: 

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
TODO
</dd>

</dl>

