The PyTorch implementation of Glove was tested as follpws: 

1. Test co-occurrence matrix is correct: Verified manually that the IDs /m/011k07 (Tortoise) and /m/0120dh (Sea Turtle) were correctly counted by manually using grep to make a fake file and generate the co-occurrence
2. Test match between label indexes and items: Verified images tagged by using grep against the image file and the image-label file ie. that there was not some sort of mismatch between label IDs etc
3. The reason Tortoise and Sea Turtle are linked is that a human tagger has tagged the same image with 2 terms. 
4. Some images for example https://farm2.staticflickr.com/241/517653917_bdd23a0357_o.jpg / ab99aa710d59ca21 will have co-occurrences for things that may have nothing to do with each other. This image is of a woman sitting in front of a fountain in which there is a statue of a tortoise. 
5. Test that Glove implementation is capable of learning:
	1. Construct a test file containing only the concepts Woman, Girl, Man, Boy, Tortoise, Sea Turtle, Chair, Table, Bench. Expect to see sensible clusters
	2. Clusters are not observed. Counts appear to be correct 
	3. Outstanding questions:
		1. Do "blank" embeddings matter? For example we are still creating embeddings for the others of the 19994 concepts that have counts 0
		2. The TSNE appears to return a uniformly distributed set of items
6. Runing the same code exactly as described in https://nlpython.com/implementing-glove-model-with-pytorch/ results in successful learning, so the algorithm is fine.
	1. Embedding dimension for Glove / wikipedia is 300, for 1000000 unique tokens.
	2. Using the same reasoning, since we have approx. 20000 unique concepts, we should use embedding dimension of 6
	3. Indeed, this works better and we get sensible clusters. 
7. Multiple TSNE runs show correct clusters but in different locations in 2D space. 