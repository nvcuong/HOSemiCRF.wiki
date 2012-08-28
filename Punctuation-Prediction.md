### DATA
* Training data: run/punc/punc.tr
* Testing data: run/punc/punc.ts

### RUN THE PROGRAM

    java Applications.PunctuationPredictor <all|train|test> <configuration file>

### CONFIGURATION FILE

See [Configuration](https://github.com/nvcuong/HOSemiCRF/wiki/Configuration)

### CHANGING FEATURES
Change method **createFeatureGenerator()** in **Applications/PunctuationPredictor.java**
