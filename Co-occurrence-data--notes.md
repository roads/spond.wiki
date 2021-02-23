Glove was run on all of the 3 datasets and plots created to verify that things were implemented correctly

## OpenImage

The co-occurrence matrices generated from OpenImage were generated from the following:

http://storage.googleapis.com/openimages/web/download.html

* https://storage.googleapis.com/openimages/v6/oidv6-train-annotations-human-imagelabels.csv - image IDs to label tags
* https://storage.googleapis.com/openimages/v6/oidv6-train-images-with-labels-with-rotation.csv - image IDs to image URLs
* https://storage.googleapis.com/openimages/v6/oidv6-class-descriptions.csv - label IDs to label names

Some notes about this data
* The tagging is not infallible. For example, images containing "Tortoise" are also tagged as "Sea Turtle". They are not the same animal.
* Example of such an image -  https://farm2.staticflickr.com/241/517653917_bdd23a0357_o.jpg

## Audioset
The co-occurrence matrices generated from AudioSet were generated from the following:

*  http://storage.googleapis.com/us_audioset/youtube_corpus/v1/csv/class_labels_indices.csv - labels, which are the same as the OpenImage labels hence the file from OpenImage above was also combined with this
* Segment to label files are
  - http://storage.googleapis.com/us_audioset/youtube_corpus/v1/csv/balanced_train_segments.csv
  - http://storage.googleapis.com/us_audioset/youtube_corpus/v1/csv/unbalanced_train_segments.csv


## Wiki words
* The word co-occurrence data was calculated from the `text8` input listed at the original implementation page:  https://nlpython.com/implementing-glove-model-with-pytorch/
* It is not yet in separate co-occurrence matrix form because unlike the OpenImage data its calculation is fast enough to do inline. 