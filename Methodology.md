Here several images are offered that aim to show the methodological procedure of each part of the work, as well as images for each part.

TRANSITION MAP

A) Raw SEEG signals are recorded in the brain and converted into connectivity matrices (CM) at every second. The connectivity state of ith node (in this example, the analysis is performed in node 2) is encoded in the ith out-connectivity row and the ith in-connectivity column of the CM. 
B) The values of connectivity of the ith node are extracted into 2D vectors and compared with the ones from the previous seconds with the use of Machine Learning classifiers (Suppor Vector Machines(SVM)). The resulting accuracy of the SVM classification is used as a measure of the overall connectivity change of that node and stored in the Transition Map.

![image](https://github.com/blancamarco/LAB1/assets/134495073/3fbaaae7-12b1-4aa9-8066-c33d20ff8a20)

These summarizes the information about the connectivity changes in the studied areas of the brain

STATE FRECUENCY

A) Visual representation of the application of the minimax rule on the TM with a window size of 3 seconds. The Transition Map values shown here are just a simplification (the real values range from 0.5 to 1) 
B) The maxima and minima of the minimax scores are fed into a Machine Learning classifier (Random Forest) that learns to associate them to binarized CMs. 
C) CMs are continuosly binarized into Binary Matrices and classified into active (with value 1) and inactive (with value 0) states, creating binary streams. The state frequency is the average of these streams in a sliding window.

![image](https://github.com/blancamarco/LAB1/assets/134495073/cca50a66-9a2f-45ba-bd74-27be3fb2b87c)

These allows for the observation of the competition between networks

GLOBAL SCORE
A) Visual representation of the division of the TM in 4 groups
and the use of Machine Learning classifiers (SVM) to discriminate between before and after Seaizure Onset. B) Schematic representation of the calculation of the score.

![image](https://github.com/blancamarco/LAB1/assets/134495073/85f0f4fd-0230-47f0-a701-919a3b5a7006)

This allows the author to predict a surgery outcome 


EPILEPTOGENIC ZONE MAPPING
The objective of this section is to provide an algorithm that automatically finds the set of nodes that, when labeled as epileptogenic network, are able to provide the maximum Global Score possible for a patient. To do that he emplemented a genetic algorithm, which is a metaheuristic inspired in the evolutionary processes of natural selection, mutation and recombination that iterates over a randomly chosen population of individuals (in this case,
subsets of features) in order to find and optimize a solution to the problem.



