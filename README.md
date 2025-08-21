# netflix-data-cleaning
 
This project focuses on the systematic cleaning and preprocessing of the **Netflix Movies and TV Shows dataset**.<br>  
The primary objective is to convert the raw, unrefined data into a **well-structured, consistent, and analysis-ready format**.<br>  
Such preparation is essential for effective exploratory data analysis, meaningful visualization, and the development of robust machine learning models.<br>  

## Data Cleaning Procedures  
- Standardized column names to ensure uniformity across the dataset.<br>  
- Eliminated duplicate records to maintain data integrity.<br>  
- Addressed missing values by removing entries with critical omissions and labeling other missing fields as “Unknown.”<br>  
- Converted data types as appropriate, including parsing date fields and decomposing the *duration* attribute into numeric values and categorical units.<br>  
- Rectified inconsistencies within rating and duration fields to establish standard formats.<br>  
- Removed extraneous spaces from text fields to enhance data quality.<br>  
- Generated new date-related features, such as year, month, day, and weekday, to facilitate temporal analysis.<br>  
- Exported the final, cleaned dataset for subsequent use.<br>  

## Repository Contents  
- **netflix_titles.csv** → The original, unprocessed dataset sourced from Kaggle.<br>  
- **Netflix_cleaning.ipynb** → Jupyter Notebook containing all data cleaning steps and detailed explanations.<br>  
- **netflix_titles_cleaned.csv** → The finalized, cleaned dataset.<br>  

## Tools and Libraries Utilized  
- Python<br>  
- Pandas<br>  
- NumPy<br>  

## Potential Applications  
The refined dataset supports a range of downstream tasks, including:<br>  
- Exploratory Data Analysis (EDA)<br>  
- Data visualization<br>  
- Recommendation system development<br>  
- Machine learning pipelines<br>  

## Dataset Source  
The dataset was obtained from Kaggle:<br>  
[Netflix Movies and TV Shows](https://www.kaggle.com/shivamb/netflix-shows)<br>  

---

## License  
This project is distributed under the MIT License.<br>  
Please refer to the LICENSE file for further details.<br>  
