# Welcome to the Speech-Recognition wiki!
Speech Recognition
HTK(Hidden Markov Model Toolkit )consists of a set of library modules and tools available in C source form. The tools provide sophisticated facilities for speech analysis, HMM training, testing and results analysis.

Structure and development of the Project:
**-Monophone Recognition system**
**-Monophone system with Bigram language Model**
**-Triphone recognition system (Tied state triphones)**
**-Triphone model with Mixture splitting**

_**Monophone Recognition system**_
***
_1) Extract MFCC from the speech training data._

We use HCopy (HTK Command to extract the MFCCs) which takes a maptable and speech configuration file as input.
HCopy  is a general-purpose tool for copying and manipulating speech files.
By specifying an appropriate configuration file, HCOPY is also a speech coding tool,and hence we use it to extract the MFCCs here.
Mel Frequency Cepstral Coefficients(MFCCs)are derived from FFT-based log spectra of waveforms.
The configuration file mentioned above gives required details like Number of MFCC coefficients to extract
****EDIT****
We keep it as 39 coefficients (13 MFCCs, 13 Delta coefficients and 13 Delta-Delta)
To view the output MFCCs HList command can be used.

2)Label files

The TIMIT database has .phn files(phoneme level label files) and also .wrd files(word level label files)
The label files have timing information given in terms of number of samples. We require to convert that to nanoseconds.
The Ts(Sampling Period) is 100ns.
The HLEd command can do this (It is a text editor command of HTK). Simultaneously we can also obtain the phone list(List of all phonemes in the speech database)
The inputs to this command are a timit.led script file (uploaded in the code section) and a lablist which gives the paths to the .phn files.

3)Building monophone HMMs

The next step is to generate Models.

Proto Generation:

First, we generate prototypes (with all means and variances initialized to 0 and 1 respectively)
For this we use a MakeProtolHMMSet script (uploaded in the code section)
A configuration file is needed here too. This file gives information regarding ......*EDIT*

Here we set the number of states as 3 for all the phonemes.
3 states because --*EDIT**
Now that we have asked for 3 state HMMs, there will be 5 states actually. With 1 for Entry and 1 for Exit.
The number mixes for each phone depends on how many occurrences the phone has in the database. We use an empirical formula here, that mixes = count/100.
The MakeProtol script also uses a protoname file. (Dynamically change the name in this file to the phone name for each phoneme we create the proto)

Hinit and HRest:

HInit is used to get the initial parameter estimated for the HMM model. It iteratively performs the  Viterbi alignment.
The Speech vectors are repeatedly pooled into the gaussian mixtures with the highest Maximum Likelihood score.
The process starts with uniform segmentation of all the training data.It takes the prototypes created in the previous step as input which gives information regarding the HMM topology. HInit estimates transition probabilities by counting the number of times each state is visited during the alignment process. *EDIT***

HRest re-estimates the created models
HRest performs basic Baum-Welch re-estimation of the parameters of a single HMM using a set of observation sequences. It's operation is very similar to HInit except that, it expects the input HMM definition to have been initialized and it uses Baum-Welch re-estimation in place of Viterbi training.That is,the probability of an observation being associated with any given Gaussian mixture component given as a soft probabilities instead of a hard probabilities (0 or 1) as in Viterbi algorithm.
HRest loads the HMM definition for phones from a given directory, re-estimates the parameters using the speech segments labelled with this phone and writes back the new definition.

4)LEXICON

The lexicon folder has the Dictionary, Netowrk and the Model files.
Creating the Dictionary

The Dictionary needed in recognition is a map between words and the phones they are made of.
That is how recognition of speech happens. When a series of phones are detected, the engine knows that this is the word spoken from the dictionary.
The HTK tool HDMan is used to prepare a pronunciation dictionary. HDMan is given edit commands from a input file.
Each definition line in the output file starts with a word and is followed by a sequence of phones that define the pronunciation.
**EDIT**

Building the network

HBuild command is used to build the network.
This allows a word-level recognition network to be decomposed into a number of sub-networks which can be reused at different points in the network.Once defined, a sub-network can be substituted into a higher level network using an L field in a node definition.
Here, we are not using a language model yet. One of the most common form of recognition network is the word-loop where all vocabulary items are placed in parallel with a loop-back to allow any word sequence to be recognized. HBuild can build such a loop automatically from a list of words.


Genrating the model file:

The model file is generated by simply concatenating all the monophone files created in the previous step into a single file.

5)Testing:

HVite:
HVite is a general-purpose Viterbi word recogniser. It will match a speech file against a network
of HMMs and output a transcription for each.
This command takes the dictionary, model file, network and the test mfcc file paths as input.
*EDIT***

To see the accuracy of the output we use the command HResults
It reads in a set of label files output from HVite and compares them with the corresponding reference transcription files.
and displays the Correct percentages at the Sentence and word level.

_**Monophone system with Bigram Language model**_
***
To invoke the Language model into the previously constructed system, we need to only change the Network file.
Firstly, we need to create the bigram language model.
The HLstats command does this.
When using the bigram generating options for HLStats, each transcription is assumed to have a unique entry
and exit label which by default are !ENTER and !EXIT.
HLStats processes all input transcriptions and maps all labels to a set of unique integers in
the range 1 to L, where L is the number of distinct labels.For each adjacent pair of labels i and
j, it counts the total number of occurrences N(i, j). And with these scores a bigram matrix is generated.
This command takes the model files and the label files as input.
The network is rebuilt, now with the Language model as input ***EDIT***

**-Triphone recognition system (Tied state triphones)**
***
