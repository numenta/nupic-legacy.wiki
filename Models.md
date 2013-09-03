Models are used by the Online Prediction Framework (OPF). However, "The OPF does not create models. It is up to the client code to figure out how many models to run, and to instantiate the correct types of models"

## Important modules

[`nupic.frameworks.opf.modelfactory`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/modelfactory.py)

## Types of Model

### CLA

...

### TwoGram

... 

### PreviousValue

...

### Custom

You can subclass [`nupic.frameworks.opf..model.Model`](https://github.com/numenta/nupic/blob/master/py/nupic/frameworks/opf/model.py) to create your own OPF model.

## modelParams schema

`nupic.frameworks.opf.modelfactory.ModelFactory` takes a configuration, which is a declaration of parameters as a nested `dict`.

<dl>
<dt>
model
</dt>
<dd>The type of model which will be created by ModelFactory.
<ul>
<li>"CLA" => CLA</li>
<li>  
</ul>
</dd>
</dl>

