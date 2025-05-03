### Overview

CSV file is one of the most common formats to store data. They are supported by most databases and data analysis tools, making them a common choice for data import tasks. In this article, we’ll walk through how to upload a CSV file and query data in a cloud database with three different methods: 

- SQL Server Management Studio (SSMS)
- Python (Jupyter Notebook), and 
- Databricks (Spark)

Each section walks through setup steps and example code, with tips for beginners.

-------
### SQL Server Management Studio (SSMS)

There are several ways to upload a CSV file to a cloud database. For example, a data practitioner can use the ```BULK INSERT``` command to load the file directly to the server, or use the **Import Flat File** feature to first load the data into a local database and then transfer it to the cloud. This article will focus on the latter approach, as it is one of the simplest methods.


#### Importing CSV Files to Local Instances
1. Open **SSMS** and connect to your local SQL Server instance
2. In the **Object Explorer** window, right-click on **Databases** and select **New Database**
3. In the **New Database** window, name the database you are about to create
4. Click **OK**
5. Right-click on the newly created database, select **Tasks** > **Import data**
6. In the **SQL Server Import and Export Wizard** window, select **Flat File Source** for **Data Source**
7. Choose a CSV file from the **Browse** window, review the data then click **Next**
8. In the **Choose a Destination** step, select **Microsoft OLE DB Provider for SQL Server** as the destination and pick a destination database
9. Review and click **Next** > **Finish**

![Uploading CSV via SSMS](https://github.com/yentingw-gin/BIDD330_Spring2025_Reporting/blob/main/Images/UploadingCSV_SSMS.png)

#### Uploading Local Databases to Cloud




-------
### Python (in Jupyter Notebook)

          
      import pyodbc 
      conn = pyodbc.connect('DRIVER={SQL Server};SERVER=uwc-studentsql.continuum.uw.edu\\uwcbiddsql;DATABASE=gold_ytwang;UID=BICert;PWD=BICert')
      ###conn = pyodbc.connect('DRIVER={ODBC Driver 18 for SQL Server};SERVER=test;DATABASE=test;UID=user;PWD=password')

      cursor = conn.cursor()
      cursor.execute("SELECT TOP 10 * FROM [dbo].[unemployment_raw]")
      for i in cursor:
          print(i)



-------
### Databricks (Spark)

-------
### How to Leverage These Techniques in the Final Project

