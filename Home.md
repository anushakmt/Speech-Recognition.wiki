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
The number of mixes for each phone depends on how many occurrences the phone has in the database. We use an empirical formula here, that mixes = count/100.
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
A Monophone refers to a single phone.
Triphone is simply a group of 3 phones in the form "L-X+R" - where L is the phone to it's left and R is the phone to it's right.

For triphone models we need flat start monophones. ***EDIT***
We need to use the HCompv tool of HTK instead of HInit.
When no labelled data is available, a flat start can be used. In this case all of the phone models are initialized to be identical and have state means and variances equal to the global speech mean and variance.

HCompV works in exactly the same way as described above for HInit. It reads in a prototype HMM definition and
some training data and outputs a new definition in which every mean and co-variance is equal to
the global speech mean and co-variance
We start with a single mixture HMM. For this we create a proto of 3 states and 1 mixture and feed this along with the MFCC list and configuration file to the HCompv command
This command creates 2 files proto and vFloors in the folder mentioned in the command. (Say hmm0)

The proto generated is used to create the hmmdefs file. This file consists of all phones with a ~h symbol preceding it
For ex: ~h "ae" and following this, line 5 onwards (i.e. starting from "<BEGINHMM>" to "<ENDHMM>") of the proto file.
Another file that needs to be created here is the macro file. This file has the first 3 lines of the proto file followed by the vFloors file content.
Both these files must be in the hmm0 folder.

**Re-estimation:**

The Flat Start Monophones are re-estimated using the HERest tool.  The purpose of this is to load all the models in the hmm0 folder (these are contained in the hmmdefs file of hmm0), and re-estimate them using the MFCC files to create a new model set (hmmdefs and macros) in hmm1. The Re-estimation is repeated once more,resulting in new model files in hmm2.
The inputs to the HERest tool are the hmmdefs and macros files last created, the mfcc list and also a phones0.mlf file.
The phones0.mlf file is a phone level mlf with 'sil' silence phone added at the end of each word. (That is, following the last phone of each word.)(This is done, to avoid creation of cross word triphones in later stages)

**Re-aligning the training data.**

We used HVite to create a file aligned.mlf.
The HVite command can consider all pronunciations for each word (in the case where a word has more than one pronunciations), and then output the pronunciation that best matches the acoustic data.To this command we feed the last created model files, the monophones list, the dictionary (the one used previously for monophone recognition system) and also a word level mlf file.
Following this, we re-estimate with HERest twice to create model files in hmm4 and hmm5. The inputs here will be the aligned.mlf and the mfcc list

**Monophone transcription to Triphone transcription**

To convert the monophone transcriptions in the aligned.mlf file to an equivalent set of triphone transcriptions, we need to execute the HLEd command.
This command will produce the triphone list and the triphone mlf file. The inputs to the command are the aligned.mlf file and a edit script which has WB and TC commands. The TC command produces triphones.
The word boundary marker sil after each word added earlier, is identified by HLED using the WB command. This makes the TC command use biphones rather than triphones at word boundaries.


**Tied state triphones:**

A problem in building context-dependent HMM systems is data insufficiency. The more complex the model set, the more data is needed to make robust estimates of its parameters.Parameter tying allows data to be pooled so that the shared parameters can be robustly estimated.
It does not make sense to share states between monophones, because they are so different.The point is that we want different sounds to be modeled separately, so the speech recognition engine can tell them apart. 
However, in triphones, each with its own hmm definition, we get multiple instances of triphones with states that are similar enough that the data can be shared among a group of triphones. This sharing process is called 'tying'.We can 'tie' the states of many triphone hmms so that they share the same set of parameters. This way, when we re-estimate the new tied parameters, the data from each of the original untied parameters is pooled so that a better estimate can be obtained.
When states are tied, the state with the broadest variances and as few as possible zero mixture component weights is selected from the pool and used as the representative. When mean vectors are tied, the average of all the mean vectors in the pool is used and when variances are tied, the largest variance in the the pool is used. In all other cases, the last item in the tie-list is arbitrarily chosen as representative.
The HHEd command is used to produce triphone models from monophones. The inputs to this command are the monophones list, the last created hmmdefs and macros files and the mktri.hed edit script. The edit script contains a clone command 'CL' followed by a series of 'TI' commands to 'tie' HMMs so that they share the same set of parameters.
 CL cdlist
The effect of this command is that for each model l-p+r in cdlist it makes a copy of the monophone p.   

Following this, we Re-estimate with HRest with inputs being, the triphone mlf file, the last created model files and the mfcc list. This command will create the re-estimated models. Along with this, in the last HRest command a stats file needs to be generated by invoking the -S option.This file is needed for state-clustering.

To create a triphone dictionary we use the HDMan command. This generates the triphone dictionary, and also creates a fulllist0 file. The contents of this fulllist0 file needs to be appended to the monophones0 file, and remove repetitions. The HDMan command uses an edit script. The TC edit command in the script directs HDMan to output triphones.

**Decision tree clustering:**

Decision tree clustering allows previously unseen triphones to be synthesized by using a phonetic decision tree where models are organized in a tree and the parameters passed are called questions. The decoder asks a question on phone context and decides what model to use.
A phonetic decision tree is a binary tree in which a yes/no phonetic question is attached to each node.  The question at each node is chosen to maximize the likelihood of the training data, given the final set of state tyings.

Initially all states in a given item list (typically a specific phone state position) are placed at the root node of a tree. Depending on each answer, the pool of states is successively split and this continues until the states have trickled down to leaf-nodes. All states in the same leaf node are then tied

We create a tree.hed file which has commands like the following:
RO - outlier threshhold
1st "TR" - trace level
QS - question - defined by the user(each QS command loads a single question and that question is defined by a set of contexts)
2nd "TR" - enables intermediate level progress reporting
TB - clusters one specific set of states
AU - synthesize previously unseen triphones, i.e. use the set of newly created decision trees to make all the triphones included in the list
CO - compact the model set: some state definitions will be exactly the same (same means and variances etc.).
To save space, only one of these states is kept in the definition, others are added to the tiedlist.
ST - save the decision trees in a file

Add the following lines to the end of the tree.hed file 
TR 1
AU "fulllist" 
CO "tiedlist" 
ST "trees" 

All of the possible phonetic questions must be loaded into HHED using QS commands.   The question at each node is chosen to (locally) maximise the likelihood of the training data given the final set of state tyings. Before any tree building can take place, all of the possible phonetic questions must be loaded into HHED using QS commands . Each question takes the form "Is the left or right context in the set P?" where the context is the model context as defined by its logical name. The set P is represented by an item list and for convenience every question is given a name. As an example, the following command
 QS "L_Nasal" { ng-*,n-*,m-* }
defines the question ``Is the left context a nasal?'

The HHEd command takes the triphones list, the last model files and the tree.hed as input generating new model files with tied state triphones.
Following this, we again re-estimate twice with HERest.

The final model files thus generated can be used for the recognition process.


**Mixture Splitting**
***
The early stages of triphone construction, particularly state tying, are best done with single Gaussian models. Indeed, if tree-based clustering is to be used there is no option.The mechanism provided to do this is the HHED MU command which will increase the number of components in a mixture by a process called mixture splitting. This approach to building a multiple mixture component system is extremely flexible since it allows the number of mixture components to be repeatedly increased until the desired level of performance is achieved. 

The MU command  has the form
 MU 3 {aa.state[2-4].mix}
Where the digit following MU gives the number of mixtures.
The splitting would be performed on states 2-4 of phone 'aa'.


