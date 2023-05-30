Here several images are offered that aim to show the results of each part of the work. 

STATES FREQUENCIES

A) Averaged minimax scores calculated with a window size of 1 second, separated by network (Epileptogenic Network (EN) red, Non Epileptogenic Network (NN) green, Undefined Network (UN) orange) and outcomes (left favorable, right unfavorable). B) Averaged State Frequencies calculated with minimax window size 1, also separated by network and outcomes. C) State Frequencies calculated only with parts of the Connectivity Matrices (inner, inner-outer and outer connectivity), separated by outcome (favorable top, unfavorable bottom). Periods where the average values of the EN/UN are significantly different from the NN are marked with a black line on top of the plot. In all plots, the Seizure Onset (SO) is marked with a vertical red bar

![image](https://github.com/blancamarco/LAB1/assets/134495073/c96a4f6c-8de9-4a6d-9901-bee1621aaf15)


A) Description of the calculation of trend balances and AUCs. B) Trend balances obtained with inner (top plots) and outer (bottom plots) connectivity for both EN-NN (red-green lines) and UN-NN (orange-green lines) at different minimax window sizes (1s, 3s and the one that obtained highest AUC values, that is 10s for inner-connectivity and 5s for outerconnectivity). The two State Frequencies used to calculate every trend balance are plotted in fainter colors. The SO is marked with a vertical red bar. C) AUC values for inner (top) and outer (bottom) connectivity and for all minimax window sizes, calculated by integrating from -30 to 30 seconds and from -60 to 60 seconds.

![image](https://github.com/blancamarco/LAB1/assets/134495073/19d9c31c-3566-4d23-bef3-71cf4a690e55)


GLOBAL SCORE (GS)

A. Best GS using all methods after 2(x−1/2) normalization (chance level to zero) and respective distance ∆. Individual GS are plotted along with favorable (red) and poor-outcome (orange) randomly scattered in the x-axis only for visualization purposes, group median (thick line), space between 1st and 3rd quartile (rectangles), calculated minimum and maximum (whiskers); outliers are plotted above or below whiskers. B. PEC-GS (1st column), example of ICOH with methods other than PEC (2nd column) and example of non-directional methods (3rd column) and respective ∆ C. Times each method appears in a full discrimination, sorted by most frequent andseparated per band when applicable.

![image](https://github.com/blancamarco/LAB1/assets/134495073/7b602d51-c7d1-4861-aa08-03f6025ebe84)


GENETIC ALGORITHM

Genetic algorithm applied on the two poor-outcome subjects that obtained the
best GS. A) State of the population of subsets at different iterations in a simplified 2D representation of the node positions. The color tone represents the number of times a node appeared in the population (of 40 individuals). The gray nodes in the second example are nodes that fell into regions of white matter and did not record electrical activity. B) Plots of the mean fitness and maximum fitness of the two subjects. The shape parameter of the fitness function is only applied from the iteration 150 to the end, to give the algorithm less restriction to explore in the first iterations. The application of the shape parameter is notorious in the first subject, where a decrease in the fitness can be observed. The algorithm rapidly adjusts to the updated fitness function.

![image](https://github.com/blancamarco/LAB1/assets/134495073/9a073819-bab7-4008-bf61-ad56986b67cf)


In concluion, with these results the study employed mathematical models and advanced data analysis techniques to extract meaningful information from the recorded brain signals. These techniques allowed him  to identify specific patterns and frequencies associated with epileptogenic states. The findings highlighted the importance of directional methods, which reveal the flow of information between brain regions, in understanding the complex interactions underlying epilepsy.

The study also explored the predictive power of connectivity dynamics for surgical outcomes. Using a novel scoring system, the researchers successfully differentiated between patients who achieved favorable outcomes and those who experienced poor outcomes. This information not only helped identify patients who would benefit most from surgery but also indicated cases where surgery might not be the optimal treatment option, potentially saving patients from unnecessary risks.



