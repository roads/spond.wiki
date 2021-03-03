## Overview
The GloVe algorithm has been implemented for different domains:
* Words
* Audio
* Images

It takes as input a co-occurrence matrix and outputs a Pytorch serialised dictionary of embeddings. These embeddings can then be used in other models. 

## Steps to re-run
For a full run of GloVe, the co-occurrence matrix should be recalculated. This is only required for the audio and images datasets. The algorithm for the words dataset is fast enough that the co-occurrence matrix can be calculated on the fly. 

## Regenerating co-occurrence statistics
### Images
* You will need the code in https://github.com/roads/spond/blob/develop/spond/experimental/openimage/readfile.py
* Download the required files
   * OpenImage required files are listed at https://github.com/roads/spond/wiki/Co-occurrence-data--notes#openimage

### Audio
* You will need the code in 
* Audioset required files are listed at https://github.com/roads/spond/wiki/Co-occurrence-data--notes#audioset