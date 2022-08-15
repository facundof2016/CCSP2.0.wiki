Welcome to the CCSP2.0 wiki! This wiki describes the overall coding logic for CCSP2.0 and provides two video examples of producing CCS predictions with CCSP 2.o.

![CCSP 2 0 Logo File](https://user-images.githubusercontent.com/22593272/183507755-02baef2f-ab3e-4b2d-a180-694e9cf0043d.png)


***
# CCSP Illustrated Workflow

In general, the major steps of Collision Cross Section Predictor 2.0 can be broken into: (a) Data Preparation, (b) Model Training, (c) Model Simplification [optional], (d) Model Validation, and (e) Model Application. Graphical illustrations of each step are below.

![CCSP Wiki (a)](https://user-images.githubusercontent.com/22593272/184676654-360b69c6-456f-49ec-a693-3a6a2f5de838.png)

(a) Training, test and target molecular structures are downloaded in the simplified molecular-input line-entry system (SMILES) form. Training and test molecules require experimental CCS values such as those from the McLean Unified CCS Compendium, then split randomly using a 70:30 ratio within the notebook script. SMILES for molecules for which CCS predictions are desired must be obtained from the PubChem chemical database or equivalent. The Python package Rdkit is used to convert SMILES structures into molecular (.mol) files, then the Python package Mordred uses the .mol files to calculate 1613 molecular descriptors (MD) for each molecule. The MD are then scrubbed, removing those that are constant in the training set or inapplicable in any set. An example of an inapplicable MD would be one that applies over the length of n bonds, yielding division-by-zero errors for smaller molecules. The remaining MD in each set are normalized using the training set mean and standard deviation, and any MD with outliers in the test or target sets are removed. The result of these procedures in the X and y matrices for the training and test sets, together with the X matrix for the target set. 

![CCSP Wiki (b)](https://user-images.githubusercontent.com/22593272/184677749-e4d01317-e6f4-4e79-9a3b-72926bdded42.png)

(b) The cost (C) and epsilon (ϵ) hyperparameters of a support vector regression (SVR) model are selected by investigating every combination of C and ϵ from a provided list using the GridSearchCV module of the Python project SciKit-Learn. Each combination is used to construct a linear-SVR model using the SVM module of SciKit-Learn, and the hyperparameter pair yielding the lowest root-mean-square-error in cross-validation (RMSECV) from a 5-fold scheme is selected.

![CCSP Wiki (c)](https://user-images.githubusercontent.com/22593272/184677761-3baf270b-57e0-40e2-87ca-f5622866bcd1.png)

(c) The full SVR model from step (b) is simplified using a recursive feature elimination (RFE) approach within the RFECV module of SciKit-Learn. The absolute feature weights of the full SVR model are ranked, and the lowest ranking descriptors are iteratively removed and the RMSECV recalculated. The simplified model that is finally selected includes only the retained MD that minimize RMSECV. 

![CCSP Wiki (d)](https://user-images.githubusercontent.com/22593272/184677779-02cd5e9a-0e74-47c3-9956-757573012756.png)

(d) The selected SVR model (full set of MD or RFE-simplified) is externally validated using the test set. The MD of molecules in the test set are used to predict their CCS values and compared to the experimentally-measured CCS. The results are then parsed on a molecular class or superclass basis if desired.

![CCSP Wiki (e)](https://user-images.githubusercontent.com/22593272/184677796-e17d57b8-f04f-4d6a-900e-77f58823814a.png)

(e) MD for the target molecules are used with the SVR model of choice to predict their CCS values, which are then used as input to filtering algorithms. Predicted CCS values can also be used to populate databases for new sets of compounds. 

