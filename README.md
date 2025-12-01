# NAS_Energy_Generation

This is the official github repository for the paper "Neural Architecture Search for Global Multi-Step Forecasting of Energy Production Time Series".

## **Contributions**
Our paper delivers three contributions to the literature of global, multi-step time series forecasting:  <br>
- we design of a novel macro NAS search space consisting of efficient network components selected to capture
the complex temporal patterns inherent in energy-related time series, e.g., local
semantic information of the input sequences, multiple trend and periodic com-
ponents, etc. 
- we formulate of a novel reward
signal, which accounts for challenges related to both
performance generalization in the energy domain and the maximal exploration of
different regions of the search space. 
- in an empirical context, we demonstrate that our NAS approach outperforms state-of-the-art transformer architectures and pre-trained models in both computational efficiency and predictive accuracy on multiple energy production-related datasets across 15 out-of-time test subsets. <br>

The Figure below exemplies the patterns in total energy production time series in three EU countries:
![Alt text](Results_Visualization/Images/EGExamples.png)


## **Key Results**
- The Reinforcement Learning agent, i.e., Actor-Critic (AC) controller, trained with our novel reward signal (WV-GED) traverses more diverse search space regions in comparison to AC trained with an an entropy-based baseline, thereby effectively mitigating local optimum points encountered during NAS:<br>
![Alt text](Results_Visualization/Images/Explored_Search_Space.PNG)

- The best performing ensemble of NAS models consists of MTSMixer blocks only, and makes use of novel composite nonlinearities. The Figure below visualizes key elements of the explored search space under both reward signal formulations:<br>
![Alt text](Results_Visualization/Images/Explored_Search_Space_Components_1.PNG)
![Alt text](Results_Visualization/Images/Explored_Search_Space_Components_2.PNG)

- The final evaluation of our approach takes into account 4 predictive error criteria, as well as a metric quantifying runtime efficiency, i.e., the toal number of minutes necessary for each model to complete the training and inference phases. We intergrate the individual evaluation metrics using TOPSIS with different preference schemes. The figure below shos that our NAS approach achieves the best aggregated rank, reflecting its advantages concerning predictive accuracy and runtime efficiency in comparison to 12 baselines approaches:<br>
![Alt text](Results_Visualization/Images/MCDM_PredictiveError_RuntimeEfficiency_Evaluation.PNG)



## **Reproducibility**
1. Install requirements. ```pip install -r requirements.txt```

2. Data Preprocessing: , application of the 14 causal discovery techniques included in our study and evaluation of inferred graphs: you can use the notebook ```Causal_Graph_Inference_and_Evaluation.ipynb``` in the folder  ```./Src/```. The notebook shows how to define the values for the experimental factors of the synthetic data generating process, and how to run and evaluate the models on a demo-version of the simulation (smaller proportion of the simulated datasets). Since the pickle-files containing the simulated datasets, the evaluations and the pandas dataframe containing all results exceed the allowed 25 MB size on github, we provide you with a gdrive link, which you can use in order to download all results files: https://drive.google.com/drive/folders/1UOlMKeqokCwFhF1AkyeMdAKLtE46JfXa?usp=drive_link. So that you are able to reproduce the evaluation of the results, and the visualizations (3. step below), you should save the downloaded files in the folder ```./Performance_Evaluation_Framework/Results/```.

3. Generation of visualizations included in the results section of the study:
you can use the notebook ```Large_Scale_Sensitivity_Analysis.ipynb``` in the folder  ```./Src/```. The class for generating the visualizations is in the folder  ```./Performance_Evaluation_Framework/Results/Results_Visualization/```.


## **Acknowledgements**

We appreciate the following github repositories very much for the valuable code base:

gCastle: https://github.com/huawei-noah/trustworthyAI/tree/master/gcastle

DAGMA: https://github.com/kevinsbello/dagma/blob/main/README.md

DAS (DoDiscover): https://github.com/py-why/dodiscover

NoTears: https://github.com/xunzheng/notears

NoCurl: https://github.com/fishmoon1234/DAG-NoCurl

R2-SortnRegress (CausalDisco): https://github.com/CausalDisco/CausalDisco


## **Contact**

If you have any questions or concerns, please contact us: velegeor@hu-berlin.de, stefan.lessmann@hu-berlin.de. 

## **Citation**

If you find this repo useful in your research, please consider citing our paper as follows:

```
@article{VelevLessmann-2024-CausalDiscovery,
  title     = {Neural Architecture Search for Global Multi-Step Forecasting of Energy Production Time Series},
  author    = Velev, Georg and
              Lessmann, Stefan},
  journal = {arxiv preprint arXiv:2511.00035},
  year      = {2025}
}
```