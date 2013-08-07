Encoders turn different data types into [sparse distributed representations](Sparse-Distributed-Representations).  They take external inputs and convert them into a binary representation understood by the [CLA](Cortical-Learning-Algorithm), similar to how the retina or cochlea turn external signals and convert them into binary neural representations.

## Current Encoders

- Identity
- Scalar
- Adaptive Scalar
- Category
- Date
- Delta (derived encoder for scalars)
- Log
- Multi - Takes multiple values and creates a combined SDR from multiple other encoders.
- Non-uniform scalar
- More?

## Identity / Pass through Encoder

This encoder is useful when your raw input data is already in the SDR format (sparse distributed representation), so it would be pointless to run in through the Spatial pooler (to get a SDR again). 
This is not really an encoder per se, but we are now able to feed data directly to the Temporal pooler, which is exactly what we need here. 
Please see  `nupic/examples/tp/hello_tp.py` for details. 

 

## Scalar Encoders

Our scalar encoders use a few parameters to determine the encoding for a given value.  There is a `minval` and a `maxval` that determines the absolute value range.  Then there is a number of bits, `n`, and a width, `w`.  The encoding will have `n` total bits with `w` on bits (1's).  Values are put into buckets.  There are `(n-w)+1` buckets that each represent an equally-sized value range between `minval` and `maxval`.  The smallest bucket is represented with the first `w` bits on and the rest off.  The next larger bucket is represented by shifting the on bits to the right by one position.  In this way, adjacent buckets have the most overlap which helps to capture the semantics of scalar values.

Example: A scalar encoder with a range from `0` to `100` with `n=12` and `w=3` will produce the following encoers:

- `1` becomes `111000000000`
- `7` becomes `111000000000`
- `15` becomes `011100000000`
- `36` becomes `000111000000`

The first thing to note is that values that fall into the same bucket are represented identically as you can see with `1` and `7`.  For values that fall into separate buckets, however, the closest buckets share the most overlapping bits.  For instanct, here are two overlapping bits for `7` and `15` but only one for `15` and `36`.  And there aren't any for `7` and `36`.

## Adaptive Scalar Encoder

This encoder is identical to the scalar encoder except that it will increase `maxval` if it sees a larger value and it will decrease `minval` if it sees a smaller value.  In our implementation we did not update the spatial pooler connectedness to the input bits so the spatial patterns that had been learned would become out of date as the min and max values changed.  As such, we recommend using the regular scalar encoder with a fixed min/max range.