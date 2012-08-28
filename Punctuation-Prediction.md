### DATA
* Data gathered from transcripts of TV series.
* Training data: punc.tr
* Testing data: punc.ts

### RUN THE PROGRAM

    java Applications.PunctuationPredictor <all|train|test> <configuration file>

### CONFIGURATION FILE

See [Configuration](https://github.com/nvcuong/HOSemiCRF/wiki/Configuration)

### CHANGING FEATURES
Change method **createFeatureGenerator()** in **Applications/PunctuationPredictor.java**
