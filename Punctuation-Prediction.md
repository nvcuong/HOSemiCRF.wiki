### DATA
* Data gathered from transcripts of TV series.
* Training data: [punc.tr](https://github.com/nvcuong/HOSemiCRF/blob/master/run/punc/punc.tr)
* Testing data: [punc.ts](https://github.com/nvcuong/HOSemiCRF/blob/master/run/punc/punc.ts)

### RUN THE PROGRAM

    java Applications.PunctuationPredictor <all|train|test> <configuration file>

### CONFIGURATION FILE

See [Configuration](https://github.com/nvcuong/HOSemiCRF/wiki/Configuration)

### CHANGING FEATURES
Change method **createFeatureGenerator()** in **Applications/PunctuationPredictor.java**
