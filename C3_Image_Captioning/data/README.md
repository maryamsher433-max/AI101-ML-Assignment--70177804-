# Data for Task C3: Image Captioning

Dataset: Flickr8k, Kaggle.
Link: https://www.kaggle.com/datasets/adityajn105/flickr8k
Size: 8,091 images, 5 captions each (40,455 captions).
Licence: CC0 (Public Domain), as listed on the Kaggle dataset page.

## How to get the data
The data is not stored in this repository. Download it from Kaggle (a Kaggle API token is needed):

    kaggle datasets download -d adityajn105/flickr8k --unzip -p data/

The images and the captions file are used by the notebook. The split is made by image (6,000 train / 1,000 validation / 1,091 test, seed 42).
