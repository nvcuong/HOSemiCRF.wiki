### Steps for training
1. Create a dataset object from your training data.
2. Create a label map object from your training data.
3. Create an array list of feature types.
4. Create a parameter object from your configuration file and your label map.
5. Create a feature generator object from your features types and the parameters.
6. Initialize your feature generator using your training data.
7. Create a high-order semi-CRF model from your feature generator.
8. Call the train(...) method of the high-order semi-CRF model.

### Steps for testing
