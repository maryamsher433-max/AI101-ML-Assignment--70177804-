# Data for Task B1: Detecting Fraudulent Job Postings

Dataset: Real or Fake Job Posting Prediction (EMSCAD), Kaggle.
Link: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
Size: 17,880 job postings, 18 columns; 17,014 real and 866 fraudulent.
Licence: see the licence listed on the Kaggle dataset page.

## How to get the data
The data is not stored in this repository. Download it from Kaggle (a Kaggle API token is needed):

    kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/

The notebook expects the CSV file fake_job_postings.csv inside the data folder.
