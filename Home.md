Welcome to the summer2017 wiki! Below is the primitive description of a few main files in this repository. Further update is on the way. 

This project aims to classify music genres using neural networks. 
## Preprocessing
* melParseMSD.py - converted songs from Million Song Dataset (MSD) into mel-spectrograms. Packaged into training, testing and hold-out groups. Songs are stored as 4-D arrays.
* parseAudio.py (obsolete) - primal fast Fourier Transform from tzanetakis dataset. Packaged into training, testing and hold-out groups. Songs are stored as 4-D Arrays. 

## Training
* trainAudio.py - Keras CNN model. Modified from cifar10.
* rnnTutorial.py - Tensorflow RNN model. Multilayered LSTM. Not really a tutorial anymore. 
* torchRnn.py - Pytorch RNN model. Vanilla Rnn with mini-batching.