The co-occurrence data is now stored in OSF at https://osf.io/bxqk9/ . OSF has a command line / Python client that allows fetching of the data remotely. 

The last bit of garble, `bxqk9` is the OSF project ID and this is what is used to interact with the OSF storage. The spond datasets are stored in a public project so you will not need any authentication

1. `conda install -c conda-forge osfclient` - change this to install to whatever specific conda environment you want
2. `osf -p bxqk9 fetch /osfstorage/audio_set_v1/train_all/labels.csv` for example. The path you should use should exclude the "spond-datasets" at the top level. 

I couldn't get any sense out of the Python client. Just use the command line client. 