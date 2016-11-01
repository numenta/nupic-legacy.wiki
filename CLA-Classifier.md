## The CLA CLassifier 

[![CLA Classifier](http://img.youtube.com/vi/QZBtaP_gcn0/hqdefault.jpg)](http://www.youtube.com/watch?v=QZBtaP_gcn0)

 The CLA Classifier is not biologically inspired, but is a useful tool for interpreting the SDR output from the temporal memory and generating predictions. Essentially, it attempts to learn a function of an SDR at time ![](https://latex.codecogs.com/png.latex?t) (![](https://latex.codecogs.com/png.latex?%24SDR_t%24)), such that it produces a probability distribution over the predicted field (![](https://latex.codecogs.com/png.latex?PF)), ![](https://latex.codecogs.com/png.latex?k) steps into the future: 

![](https://latex.codecogs.com/png.latex?f%28SDR_t%29%20%5Crightarrow%20P%28PF_%7Bt%20&plus;%20k%7D%29)

The CLA Classifier takes the following parameters:
 
* `alpha`: The value used to compute the moving average. Lower `alpha` values give a longer memory
* `steps`: The set of steps into the future that the classifier will learn and predict for, eg. (1,3,7,12).

To do this, for each predicted step (![](https://latex.codecogs.com/png.latex?k)), the CLA Classifier maintains a mapping of:

   ![](https://latex.codecogs.com/png.latex?f%28SDR_%7Bt-k%7D%29%20%5Crightarrow%20PF_t)

  This mapping essentially stores a history of input SDRs it has seen, so, given an input, it can refer to the history and determine the probability distribution over the PF from a given input. It does this by:
* If we are predicting a categorical value, the moving average array is omitted.
* Storing two arrays `H` and `A`, with shape `N x B`, where `N` is the number of bits in the SDR and `B` is the number of buckets on the PF as defined by the input encoding:
 * `H`: A histogram that stores the relative frequency of bucketed input values from when its corresponding SDR bit (`n`) is active. That is:
  		![](https://latex.codecogs.com/png.latex?H%5Bn%5D%5Bb%5D%20%3D%20%5Cfrac%7B%5Ctext%7Btimes%20bucketed%20input%20was%20seen%20when%7D%7En%7E%5Ctext%7Bwas%20active%7D%7D%7B%5Ctext%7Btimes%7D%7En%7E%5Ctext%7Bwas%20active%7D%7D)
  		
 * `A`: A moving average of the input values, whose length is defined by `alpha`. When this array's corresponding SDR bit `n` is active with a given predicted field value `v` that falls into bucket `b`, the array is updated by:

   ![](https://latex.codecogs.com/png.latex?A%5Bn%5D%5Bb%5D%20%3D%28%281-%20%5Calpha%29%20%5Ctimes%20A%5Bn%5D%5Bb%5D%29%20&plus;%20%5Calpha%20%5Ctimes%20v)

   This ensures that when a bucket covers a range of values (ie. non-categorical values), we don't get a prediction about a particular range, but rather, the average value that fell into that bucket.
* For a given input SDR of length ![](https://latex.codecogs.com/png.latex?N) with ![](https://latex.codecogs.com/png.latex?N%27) active bits, predictions are generated for each bucket (`b`) of the predicted field, at each timestep (`k`) by averaging the product of the associated histogram value and moving average table for each active bit:

   ![](https://latex.codecogs.com/png.latex?P%28PF_%7Bt&plus;k%7D%29%20%3D%20%5Cleft%5C%7B%20%5Cfrac%7B1%7D%7BN%27%7D%5Csum_%7BSDR%5Bn%5D%3D1%7DA%5Bn%5D%5Bb%5D%5Ctimes%20H%5Bn%5D%5Bb%5D%20%3A%20b%20%5Cin%20%5B1%2CB%5D%20%5Cright%5C%7D)
  	
 Thus we have a probability for each bucket of the predicted field, which may end up being very low for all buckets. We can use the bucket given the highest probability as our prediction, or not, depending on the context and the significance of the prediction. For example, the highest prediction may be for 100% engine load with a 0.1% probability, such a low probability would not necessitate the same response that a 95% probability would with the same load.
  	
  Another useful property of these predictions, is that they essentially form an ensemble, since each on-bit's associated prediction makes a small contribution to the final probability distribution.

## History

- The CLA classifier was introduced as an alternative to [Reconstruction](Reconstruction) and has shown better results in general.