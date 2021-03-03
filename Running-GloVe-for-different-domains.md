## Overview
The GloVe algorithm has been implemented for different domains:
* Words
* Audio
* Images

It takes as input a co-occurrence matrix and outputs a Pytorch serialised dictionary of embeddings. These embeddings can then be used in other models. 

* You must have a Python environment with either this repository downloaded as a Git checkout, or installed as a package along with `torch` (PyTorch). Instructions for this are out of scope of this document. 

## Steps to re-run
For a full run of GloVe, the co-occurrence matrix should be recalculated. This is only required for the audio and images datasets. The algorithm for the words dataset is fast enough that the co-occurrence matrix can be calculated on the fly. 


## Regenerating co-occurrence statistics
### Images
* You will need the code in https://github.com/roads/spond/blob/develop/spond/experimental/openimage/readfile.py
* Download the required files
   * OpenImage required files are listed at https://github.com/roads/spond/wiki/Co-occurrence-data--notes#openimage
   * You need to download 3 files. They are too big to be in source control.  
       1. The image-label mappings, currently `oidv6-train-annotations-human-imagelabels.csv` , that describes which images contain which labels. 
       2. The label-name mappings, currently `oidv6-class-descriptions.csv`, that maps the machine ID labels to human-readable names
       3. The image ID file, currently `oidv6-train-images-with-labels-with-rotation.csv`. The image index in the co-occurrence matrix is a function of the line number that the specific image ID is found in this file. 
   * Edit the variable names in the `__main__` section of https://github.com/roads/spond/blob/develop/spond/experimental/openimage/readfile.py to reflect the paths to these files. The comments in the code describe what file should go where. 
* Run the script as follows: `python readfile.py`
* The co-occurrence matrix will be saved as `co_occurrence.pt` in the same directory you ran the script


### Audio
* You will need the code in https://github.com/roads/spond/blob/develop/spond/experimental/audioset/readfile.py
* Audioset required files are listed at https://github.com/roads/spond/wiki/Co-occurrence-data--notes#audioset
   * You need to download 4 files and combine them. One of the files is the class descriptions file for the OpenImage dataset so you may already have this. 
      1. The label-name mappings file for the OpenImage dataset - currently `oidv6-class-descriptions.csv`, as the same machine ID labels are used for both OpenImage and AudioSet. 
      2. The label-name mappings file for the AudioSet dataset - currently `class_labels_indices.csv`
      3. Two segment to label mappings files- `balanced_train_segments.csv` and `unbalanced_train_segments.csv`. After downloading, concatenate these two files together and call it `all_train_segments.csv`
   *  Edit the variable names in the `__main__` section of https://github.com/roads/spond/blob/develop/spond/experimental/audioset/readfile.py to reflect the paths to these files. The comments in the code describe what file should go where. 
* Run the script as follows: `python readfile.py`
* The co-occurrence matrix will be saved as `co_occurrence_audio_all.pt` in the same directory you ran the script