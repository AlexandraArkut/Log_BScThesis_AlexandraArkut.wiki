# LOG
## Bachelor Thesis AI - Alexandra Arkut


***
**Monday 11 April**
* Met with Maarten Marx and Hosein Azarbonyad to discuss project
* Created Github account

***
***
**Tuesday 12 April**
* Started looking for relevant articles
* Started reading articles
* Created file containing bibliographic details of relevant articles (See also [Assignment 3](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/tree/master/Assignment3)) 

As assignment 3 of the bachelor project is due 15 April, the focal point of this project week will be on the tasks mentioned
in [this file](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment4/Assignment4_desciption.md).
***
***
**Wednesday 13 April**
* Read parts of [relevant literature](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment3/RelevantArticles_BscThesis.pdf) and summarised main points
* Started working on concept map

***
***
**Thursday 14 April**
* Worked on problem definition
* Worked on cmap
* Continued reading and summarising articles

***
***
**Friday 15 April**
* Finished short problem definition
* Read and summarised articles

I accidentally referred to the assignment as Assignment 3, while it is in fact Assignment 4. As I am not very experienced
with Github and have not found a way to delete a folder, there are now two folders, Assignment3 and Assignment4, which both refer to the same assignment (4). Apologies for the inconvenience. 
***
***
**Saturday 16 April**
* -

***
***
**Sunday 17 April**
* Started [Assignment 6](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment_5_6/Assignment_5_6_Description.md)

***
***
**Monday 18 April**
* Started working with word2vec algorithm to learn how it functions

***
***
**Tuesday 19 April**
* Started [Assignment 5](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment_5_6/Assignment_5_6_Description.md)
 
***
***
**Wednesday 20 April**
* Worked on extracting sentences from the New York Times corpus
* Worked on presentation for Friday ([Assignment 5](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment_5_6/Assignment_5_6_Description.md))

***
***
**Thursday 21 April**
* Met with Hosein to discuss project proposal and data parsing
* Worked on [Assignment 5 and 6](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment_5_6/Assignment_5_6_Description.md)

***
***
**Friday 22 April**
* Presentation Project Proposal
* Worked on [Assignment 6](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Assignment_5_6/Assignment_5_6_Description.md)

***
***
**Saturday 23 April**
* -

***
***
**Sunday 24 April**
* Worked on extracting sentences from New York Times corpus

***
***
**Monday 25 April**
* Created draft of data description and parsing the data (not finished). See also [this folder](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/tree/master/Thesis_Documents).
* Worked on extracting full text from New York Times dataset. In particular, worked on solving problem where
some paragraphs in the full text block are recognised as None Type.

***
***
**Tuesday 26 April**
* Worked on solving None Type errors when parsing NYT dataset
* Inspected files where None Type errors were raised during parsing

***
***
**Wednesday 27 April (King's Day)**
* -

***
***
**Thursday 28 April**
* Meeting with Maarten: discussed thesis document, parsing data and training word2vec algorithm
* Worked on introduction and related work for thesis document (uploaded to [this folder](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/tree/master/Thesis_Documents))
* Added the option to extract data into two documents (before and after) ([this file](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Code/extract_sentences.py))
* Extracted NYT data before (and including) and after 9/11
* Worked on parsing the extracted data
* Expected to train word2vec algorithm this evening to see if this is feasible with my computer
 
***
***
**Friday 29 April**
* Configured Google Cloud Virtual Machine (4 cores, 26GB RAM, 150GB SSD, Ubuntu 14.04)
* Installed most of the necessary packages on VM
* Transfered data to VM

***
***
**Saturday 30 April**
* - 

***
***
**Sunday 01 May**
* Installed remaining packages necessary for the project being able to run on VM
* Performed final parsing step of data before training the word2vec algorithm. As some memory issues occurred, I tried another method to perform this step. However, some memory problems remain, most likely due to inefficient code.
* Tried to solve memory issues

***
***
**Monday 02 May**
* Parsed data after 9/11 into pickled list
* Solved memory issue by creating generator that iterates over pickled list
* Training word2vec model including bigrams and trigrams for data after 9/11

***
***
**Tuesday 03 May**
* Finished training word2vec model before 9/11 (with punctuation)
* Performed test-queries on model, obtained results seem logical
* Parsed data before 9/11 and removed punctuation, casted all words to lowercase
* Training word2vec model on NYT data before 9/11 (without punctuation and lowercase)

***
***
**Wednesday 04 May**
* Finished training word2vec model before 9/11 without punctuation
* Performed test queries on model to see if results seem logical
* Meeting with Maarten: talked about adding a timeline of meaning for 'artificial_intelligence'
* Worked on thesis introduction and methodology
* Preparing data after 9/11 for training the word2vec model

***
***
**Thursday 05 May (Ascension Day/Liberation Day)**
* Made changes to code that tokenizes extracted text so as to be able to handle the large amount
of NYT data before 9/11
* Tokenized NYT data before 9/11 
* Started training word2vec model with NYT data after 9/11

***
***
**Friday 06 May**
* Word2Vec model with data after 9/11 expected to be completely trained this evening

***
***
**Saturday 07 May**
* - 

***
***
**Sunday 08 May**
* - 

***
***
**Monday 09 May**
* Created [Provisional Results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS) wiki page (and added content)
* Created [Miscellaneous Ideas](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/MISCELLANEOUS-IDEAS) wiki page (and added content)
* Performed tests using the Word2Vec models before (and including) and after 9/11 (see [Provisional Results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS))

***
***
**Tuesday 10 May**
* Wrote code that (in theory) counts the number of occurrences of words in NYT dataset (before and after 9/11)
* Worked on methodology in thesis document
* Started gathering general information regarding the Word2Vec models
* Created [issue](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues) for next meeting with Maarten

***
***
**Wednesday 11 May**
* Looked into linear mapping method
* Trained linear mapping method on Word2Vec models before and after 9/11
* Looked for terms related to 9/11
* Made changes to code that (in theory) counts the number of occurrences of words in NYT dataset (before and after 9/11)
* Worked on methodology 

***
***
**Thursday 12 May**
* Meeting with Maarten; discussed topics in issue **Agenda voor 12-05-2016**
* Fixed problems concerning code that counts occurrences of words in text before and after 9/11
* Counted occurrences of words in text before and after 9/11
* Created code that measures the overlap of the two vocabularies (before and after 9/11)
* Measured overlap in two vocabularies and counted occurrences of unique words (that appear either only before or after 9/11)

***
***
**Friday 13 May**
* Meeting with Hosein; discussed Word2Vec models and upcoming stages of project (stability / agreement) 

***
***
**Saturday 14 May**
* -

***
***
**Sunday 15 May (Pentecost)**
* -

***
***
**Monday 16 May (Pentecost Monday)**
* Created ordered lists of unique vocabulary words in Word2Vec models before and after 9/11

***
***
**Tuesday 17 May**
* Used linear mapping from after word2vec model to before word2vec model to perform queries (see [Provisional Results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS))
* Creating mapping from before model to after model; the plan is to map several word back and forth, and see how well the mappings function by comparing the original word with the outcome of the double mapping.
* Created issue for meeting with Maarten on Thursday and updated issue from last week
* Created code that performs double mapping (before -> after -> before and vice versa)

***
***
**Wednesday 18 May**
* Performed some similarity queries using the linear mappings (see [Provisional Results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS))
* Created code that computes the cosine similarity between mapped words and original words for mappings before -> after and after -> before for all words that occur in both vocabularies
* Created lists of both vocabularies (before and after)
* Counted uni, bi and trigrams in both vocabularies; no trigrams were found
* Recounted vocabulary overlap (previous overlap counted vocabulary before bi and trigrams were created)
* Created ordered lists of cosine similarities between mapped vectors and original vectors (see [ab](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Code/sorted_ab_sim) and [ba](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Code/sorted_ba_sim) files)
* Worked on Methodology
* Looked at some of the words with low cosine similarity and performed queries based on these words

***
***
**Thursday 19 May**
* Meeting with Maarten; discussed this week's issue
* Meeting with Hosein; discussed linear mapping evaluation and neighbour method
* Recomputed cosine similarity for words occurring in both vocabularies, this time not removing the bias; it seems something went wrong, as the similarities do not seem logical when compared to the results without bias

***
***
**Friday 20 May**
* Recomputed cosine similarity and average cosine similarity with bias; [results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS) are logical.
* Computing similarity for double mappings (before -> after -> before and vice versa)

***
***
**Saturday 21 May**
* Computed average cosine similarity for double mappings (before -> after -> before and vice versa); [results](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/wiki/PROVISIONAL-RESULTS) seem logical

***
***
**Sunday 22 May**
* - 

***
***
**Monday 23 May**
* Attended Academic English class (part of the bachelor project)
* Working on obtaining stability measure through neighbour-method; some errors are thrown which have not been solved yet
* Worked on midterm presentation

***
***
**Tuesday 24 May**
* Fixed issues with code for neighbour-method; code is running
* Tried out own method inspired by neighbour-method
* Updated [issue from last week](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/3)
* Created [new issue](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/4) for meeting with Maarten on Thursday
* Created code that computes the number of words that map to themselves for the four methods
* Thought about results that would be good to include in the midterm presentation on Friday

***
***
**Wednesday 25 May**
* Worked on midterm progress presentation
* Ran neighbour-method code
* Ran code that computes the number of words that map to themselves

***
***
**Thursday 26 May**
* Meeting with Maarten; discussed presentation and remaining topics from this week's issue
* Worked on midterm progress presentation for tomorrow

(neighbour-method code still running)


***
***
**Friday 27 May**
* [Midterm presentation](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Thesis_Documents/MidtermPresentation_AlexandraArkut.pdf)
* Worked on new version of [Literature Review](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Thesis_Documents/LiteratureReview_AlexandraArkut.pdf) (to be submitted on Monday for Academic English class)
* Worked on [thesis documents](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/blob/master/Thesis_Documents); revised introduction and related work, moved technical details from methodology to Appendix
* Encountered indentation mistakes in neighbour code (most likely due to compatibility issues with editors in which the file was created/opened); sent mail to Hosein to ask if it is possible to send the code again. 

***
***
**Saturday 28 May**
* Ran neighbour-code with correct indentation
* Worked on variation on neighbour-method

***
***
**Sunday 29 May**
* Tried out variation on Neighbour-method

***
***
**Monday 30 May**
* Read one of the articles collected by Kaspar Beelen 
* Worked on revised Literature Review for Academic English class

***
***
**Tuesday 31 May**
* Meeting with Hosein; discussed neighbour-method results, threshold should be higher with more iterations
* Fixed measure of own neighbour method
* Created code that is capable of computing measure of own neighbour-method for every word in the vocabularies
* Computed some linear mapping results with bias
* Updated [issue from last week](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/4)
* Created [issue](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/5) for meeting with Maarten on Thursday

***
***
**Wednesday 01 June (VIA day trip)**
* -
* (code own neighbour-method still running)

***
***
**Thursday 02 June**
* Meeting with Maarten; discussed possible evaluation methods and thesis
* Meeting with Hosein; discussed results of own neighbour-method
* Worked on Methodology

***
***
**Friday 03 June**
* Looked at Maarten's feedback on Methodology
* Started shaping the contents of Evaluation form
* (code own neighbour-method still running. After it has finished running, I will look at ways to make the code more efficient.)

***
***
**Saturday 04 June**
* Obtained results from own neighbour-method; it seems something went wrong in computing the measure, as the values of the highest agreement are slightly above one and values of the lowest agreement slightly below zero.
* Ran original neighbour-method with more iterations and higher threshold.

***
***
**Sunday 05 June**
* Worked on Methodology using Maarten's feedback

***
***
**Monday 06 June**
* Academic English Class 2
* Made code own neighbour-method more efficient
* Created new agreement measure for own neighbour-method

***
***
**Tuesday 07 June**
* Attended Hosein's talk about detecting controversy using word-embeddings
* Worked on own neighbour-method; solved problem where obtained measure is above one or below zero.
* Worked on methodology

***
***
**Wednesday 08 June**
* Worked on Methodology
* Worked on visualising data (visualise Word2Vec vectors)
* Updated [issue from last week](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/5)
* Created [new issue](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/6) for meeting tomorrow

***
***
**Thursday 09 June**
* Meeting with Maarten; discussed results and evaluation
* Meeting with Hosein; discussed results and evaluation
* Worked on summarisation of own neighbour-method; uses similarity and agreement
* Worked on Introduction for Academic English assignment due tomorrow

***
***
**Friday 10 June**
* Worked on Introduction for Academic English assignment
* Worked on summarisation for graph neighbour-method

***
***
**Saturday 11 June**
* - 

***
***
**Sunday 12 June**
* Worked on summarisations; added combined summarisations that uses agreement measures from original neighbour-method and own neighbour-method and looked at summarisation settings for the individual methods 
* Created Google form (so far without summarisations as the final summarisations are not ready, but the overview has been created)
* Ran own neighbour-method, this time with 100 neighbours instead of 50

***
***
**Monday 13 June**
* Made small adjustment in own neighbour-method; ran code again with 100 neighbours
* Worked on Methodology; uploaded to Github, sent e-mail to Maarten concerning Methodology feedback

***
***
**Tuesday 14 June**
* Created list of concepts for evaluation based on literature and personal opinion (checked with own summarisation method)
* Summarised concepts with summarisation method based on own agreement measure (two more methods will be used)
* Updated [issue from last week](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/6)
* Created [new issue](https://github.com/AlexandraArkut/Afstudeerproject-Bsc-KI/issues/7) for meeting with Maarten on Thursday

***
***
**Wednesday 15 June**
* Made final adjustments to summarisation methods
* Obtained final summarisations
* Created Google form questions using obtained summarisations

***
***
**Thursday 16 June**
* Meeting with Maarten; discussed formulas, evaluation and results
* Meeting with Hosein; discussed formulas, evaluation and results
* Sent evaluation forms to peers
* Individual feedback session Academic English
* Worked on rephrasing formulas

***
***
**Friday 17 June**
* Worked on rephrasing formulas and on methodology

***
***
**Saturday 18 June**
* Worked on Thesis

***
***
**Sunday 19 June**
* Worked on Thesis; sent email to Maarten for possible feedback

***
***
**Monday 20 June**
* Worked on Thesis (also based on Maarten's feedback)

***
***
**Tuesday 21 June**
* Worked on Thesis, planning to send updated Methodology for additional feedback

***
***
**Wednesday 22 June**

***
***
**Thursday 23 June**

***
***
**Friday 24 June**

***

