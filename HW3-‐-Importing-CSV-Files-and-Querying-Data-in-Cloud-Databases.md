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

#### Backing up Local Instances & Uploading them to Cloud
1. Right-click on the database to upload, select **Tasks** > **Export Data-tier Application**
2. In the **Export Setting** window, click *Brwose* to specify the local disk
3. Click **Next** to review the summary and hit **Finish**
4. Connect to the cloud server
5. In the **Object Explorer** window, right-click on **Databases** and select **Import Data-tier Application** > **Next**
6. In the **Import Settings** window, select the backup file you've exported. 
7. Review the **Database Settings** and **Summary***, click **Finish**


-------
### Python (in Jupyter Notebook)

          
    import pyodbc
    conn = pyodbc.connect(
        'DRIVER={SQL Server};SERVER=uwc-studentsql.continuum.uw.edu\\uwcbiddsql;DATABASE=gold_ytwang;UID=BICert;PWD=BICert'
        )


    cursor = conn.cursor()
    cursor.execute("SELECT TOP 10 * FROM [dbo].[unemployment_raw]")
    for i in cursor:
        print(i)




-------
### Databricks (Spark)

-------
### How to Leverage These Techniques in the Final Project

