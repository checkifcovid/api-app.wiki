<img width="509" alt="image" src="https://user-images.githubusercontent.com/17018546/78450482-cb61d580-764c-11ea-93a8-230e20d8f8a1.png">


                There will be two data storage for the survey data. 

## AWS S3
The raw click events and user interaction data will be stored in AWS S3. This data will be used to understand user behavior while interacting with app and the form. We will be storing the data in parquet format and the schema will be maintained in AWS Glue. 

Right now the survey data will also be going here in order to enable data processing and analysis on the data using EMR and other technologies for data science and other use cases.


## Dynamo DB
All the survey in JSON format will be stored in dynamo db in order to enable real time lookups and calculations.This will help any use case where we quickly want to analyze data in real time and provide statistics. 


