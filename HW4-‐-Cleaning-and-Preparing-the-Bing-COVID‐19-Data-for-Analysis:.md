### Overview of the Bing COVID-19 Dataset ###
The [Bing COVID-19](https://learn.microsoft.com/en-us/azure/open-datasets/dataset-bing-covid-19?tabs=azure-storage) dataset, provided by Microsoft through its Azure Open Datasets platform. It contains daily numbers of confirmed cases, deaths, and recoveries from trusted sources around the world.

In HW3, we used the **SQL Server Import and Export Wizard** to upload the raw CSV file. While this approach is quick and easy, one drawback is that it automatically converts all fields to the string data type. This can be a problem when we want to perform calculations or filter data accurately, especially for numeric and date fields.

For our final project, we’ll be using this dataset to build a data warehouse and create reports. But before diving into analysis or building dashboards, we need to clean the data to ensure it’s consistent and ready for use in a BI environment.

***

### Data Cleanup Areas in the Bing COVID-19 Dataset ###

