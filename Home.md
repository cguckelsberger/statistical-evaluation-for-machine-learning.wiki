## Welcome to the STATSREP-ML Wiki! 

We'll add pages to this WIKI on an ongoing basis. For now, there should be everything you need to get started. If you have any questions, feel free to drop us an email!

Please also have a look at our [technical paper](http://tuprints.ulb.tu-darmstadt.de/4294/1/Report_Final.pdf) for additional, detailed instructions!

## Getting Started
Please note that full integration of STATSREP-ML is available e.g. in the DKPro Text Classification (TC) Framework. The following steps are required for using STATSREP-ML with an arbitrary data source.

### Data Preparation
Transform your model performance data, e.g. from WEKA, into the STATSREP-ML format. Please note that dots separate the dataset name and a unique value to indicate matching sub partitions of data, e.g. folds in a cross-validation.

    Train;Test;Classifier;FeatureSet;Measure;Value;IsBaseline
    Boston.1;Boston.1;LibLinear;nGrams: 2, nGrams: 3;Weighted F-Measure;0.955319;0
    Boston.3;Boston.3;LibLinear;nGrams: 2, nGrams: 3;Weighted F-Measure;0.954770;0
    Boston.5;Boston.5;LibLinear;nGrams: 2, nGrams: 3;Weighted F-Measure;0.955319;0
    Boston.6;Boston.6;LibLinear;nGrams: 2, nGrams: 3;Weighted F-Measure;0.953485;0
    Boston.2;Boston.2;LibLinear;nGrams: 2, nGrams: 3;Weighted F-Measure;0.944326;0
    ...
    Boston.4;Boston.4;LibLinear;nGrams: 2;Weighted F-Measure;0.953901;1
    Boston.1;Boston.1;LibLinear;nGrams: 2;Weighted F-Measure;0.952371;1
    Boston.2;Boston.2;LibLinear;nGrams: 2;Weighted F-Measure;0.954965;1
    ...
    Boston.1;Boston.1;LibLinear;nGrams: 2, nGrams: 4;Weighted F-Measure;0.96;0
    Boston.3;Boston.3;LibLinear;nGrams: 2, nGrams: 4;Weighted F-Measure;0.945;0
    Boston.5;Boston.5;LibLinear;nGrams: 2, nGrams: 4;Weighted F-Measure;0.951;0

### Setup
Either import STATSREP-ML in your Java project or extend the present sources. Use the following code for importing the data and triggering the evaluation with default parameters and tests:

    StatsConfig config = StatsConfig.getInstance();
    String csvPath = "src/main/resources/examples/CVFeaturesBaseline.csv";
    String outputPath = "src/main/resources/examples/";
    StatsProcessor.evaluateCV(config, csvPath, outputPath, ';');	

### Results
The results are processed into a latex- and plain-text report. Use them to refine e.g. your parameter settings and/or classifier and feature set selection. Here's a more elaborate example: [Download](http://doc.gold.ac.uk/~cguck001/STATSREP_ML/ExampleReport.pdf).