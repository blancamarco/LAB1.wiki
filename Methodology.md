Here several images are offered that aim to show the methodological procedure of each part of the work, as well as images for each part.

TRANSITION MAP

A) Raw SEEG signals are recorded in the brain and converted into connectivity matrices (CM) at every second. The connectivity state of ith node (in this example, the analysis is performed in node 2) is encoded in the ith out-connectivity row and the ith in-connectivity column of the CM. 
B) The values of connectivity of the ith node are extracted into 2D vectors and compared with the ones from the previous seconds with the use of ML classifiers (SVM). The resulting accuracy of the SVM classification is used as a measure of the overall connectivity change of that node and stored in the TM.

![image](https://github.com/blancamarco/LAB1/assets/134495073/3fbaaae7-12b1-4aa9-8066-c33d20ff8a20)

These summarizes the information about the connectivity changes in the studied areas of the brain

STATE FRECUENCY

A) Visual representation of the application of the minimax rule on the TM with a window size of 3 seconds. The TM values shown here are just a simplification (the real values range from 0.5 to 1) 
B) The maxima and minima of the minimax scores are fed into a ML classifier (Random Forest) that learns to associate them to binarized CMs. 
C) CMs are continuosly binarized into BMs and classified into active (with value 1) and inactive (with value 0) states, creating binary streams. The state frequency is the average of these streams in a sliding window.

![image](https://github.com/blancamarco/LAB1/assets/134495073/cca50a66-9a2f-45ba-bd74-27be3fb2b87c)

These allows for the observation of the competition between networks
