### DATA
* Download from: http://www.seas.upenn.edu/~taskar/ocr/

### RUN THE PROGRAM

    java OCR.OCR <all|train|test> <configuration file> <Fold>

### CONFIGURATION FILE

See [Configuration](https://github.com/nvcuong/HOSemiCRF/wiki/Configuration)

Note: There is no need to specify the **maxSegment** parameter in the configuration file.

### CHANGING FEATURES
Change method **createFeatureGenerator()** in **OCR/OCR.java**
