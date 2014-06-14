### DATA
* Adapted from the [Cora Information Extraction dataset](http://people.cs.umass.edu/~mccallum/data.html).
* Training data: [ref.train](https://github.com/nvcuong/HOSemiCRF/blob/master/run/ref/ref.train)
* Testing data: [ref.test](https://github.com/nvcuong/HOSemiCRF/blob/master/run/ref/ref.test)

### RUN THE PROGRAM

    java Applications.ReferenceTagger <all|train|test> <configuration file>

### CONFIGURATION FILE

See [Configuration](https://github.com/nvcuong/HOSemiCRF/wiki/Configuration)

### CHANGING FEATURES
Change method **createFeatureGenerator()** in **Applications/ReferenceTagger.java**
