Census labels as generated are available at [Shivam's drive](https://drive.google.com/drive/folders/1JCwg9r8mMONoplxUEL3QF19oZYOUbsCb)

To get the district data we use mainly 3 sources
1. MODIS
2. DMSP OLS, night lights
3. Landsat classification

Use [download_builtup_area_districtwise.py](https://github.com/saurabhkumar13/gee/blob/master/download_builtup_area_districtwise.py) to download Landsat classification and night light features

MODIS data is aggregated at [districtIndia2011.csv](https://docs.google.com/spreadsheets/d/179U7P257rQZtOQSUKsIFkKD03GUwpR_YwjyVP2W8qzs/edit#gid=1279803539)

After merging this data we get [district.csv](https://github.com/saurabhkumar13/gee/blob/master/diff_dist.csv)

We can use [census_prediction2.py](https://github.com/saurabhkumar13/gee/blob/master/census_prediction2.py) to get the confusion matrices on census labels with the gathered data
