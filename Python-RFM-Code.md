# RFM CODES

import numpy as np
import pandas as pd
import random
import csv

RFM_Data = pd.DataFrame({'Customer_Id' : range(1,51) ,'Recency' : random.sample(range(0,120),50),
                         'Frequency' : np.random.choice(30,50), 
                         'Monetary' : random.sample(range(0,10000),50)})

#### Basic Statistics
Basic_Stats = pd.DataFrame({'Total_Customers' : len(set(RFM_Data['Customer_Id'])),'Avg_Recency' : np.mean(RFM_Data['Recency']),
                            'Avg_Frequency' : np.mean(RFM_Data['Frequency']),'Avg_Monetary' : np.mean(RFM_Data['Monetary'])},index = [1])


## RFM Percentile
RFM_Percent = pd.DataFrame({'Recency_Percentile': RFM_Data['Recency'].quantile(np.arange(0.01,1.01,0.01)),
              'Frequency_Percentile': RFM_Data['Frequency'].quantile(np.arange(0.01,1.01,0.01)),
              'Monetary_Percentile': RFM_Data['Monetary'].quantile(np.arange(0.01,1.01,0.01))})

RFM_Percent.index = range(1,101,1)

#pd.DataFrame({'Percentile': range(0,101,1),'Lower_perc': RFM_Data['Recency'].quantile(np.arange(0.0,1.01,0.01),'lower'),
#           'Higher_perc': RFM_Data['Recency'].quantile(np.arange(0.0,1.01,0.01),'higher')})

RFM_Percent = RFM_Percent[['Recency_Percentile','Frequency_Percentile', 'Monetary_Percentile']]
RFM_Percent.to_csv("RFM_Percentiles.csv",header = True , index = False)


# Creating R-F-M Segments 

# Recency Flag

RFM_Data.loc[RFM_Data.Recency < 20 , 'Recency_Flag'] = 'High_R'
RFM_Data.loc[RFM_Data.Recency > 80 , 'Recency_Flag'] = 'Low_R'
RFM_Data.loc[(RFM_Data.Recency <= 80) & (RFM_Data.Recency >= 20) , 'Recency_Flag'] = 'Medium_R'

#Frequency Flag

RFM_Data.loc[RFM_Data.Frequency < 10 , 'Frequency_Flag'] = 'High_F'
RFM_Data.loc[RFM_Data.Frequency > 20 , 'Frequency_Flag'] = 'Low_F'
RFM_Data.loc[(RFM_Data.Frequency <= 20) & (RFM_Data.Frequency >= 10) , 'Frequency_Flag'] = 'Medium_F'

# Monetary Flag
RFM_Data.loc[RFM_Data.Monetary < 3500 , 'Monetary_Flag'] = 'High_M'
RFM_Data.loc[RFM_Data.Monetary > 8000 , 'Monetary_Flag'] = 'Low_M'
RFM_Data.loc[(RFM_Data.Monetary <= 8000) & (RFM_Data.Monetary >= 3500) , 'Monetary_Flag'] = 'Medium_M'

# Concatenating all three
RFM_Data.loc[:,'RFM_Flag'] = RFM_Data['Recency_Flag'].str[0] + "-" + RFM_Data['Frequency_Flag'].str[0] + "-" + RFM_Data['Monetary_Flag'].str[0]  

###### RFM Tag 
def RFM_Segment(x):
    if x in (['L-H-H','L-L-H','L-M-H']):
        return 'Super Loyal Churned'
    elif x in (['H-H-H','H-M-H','M-H-H','M-M-H']):
        return 'Super Loyal'
    elif x in (['L-H-M','L-L-M','L-M-M']):
        return 'Potential Inactive'
    elif x in (['M-L-H','M-L-L','M-L-M']):
        return 'Potential'
    elif x in (['H-L-H','H-L-L','H-L-M']):
        return 'New Acquisition'
    elif x in (['H-H-L','H-H-M','H-M-L','H-M-M','M-H-L','M-H-M','M-M-L','M-M-M']):
        return 'Loyal'
    elif x in (['L-H-L','L-L-L','L-M-L']):
        return 'Inactive'

RFM_Data['RFM_Segment'] = RFM_Data['RFM_Flag'].apply(RFM_Segment)


RFM_Flag = pd.DataFrame(RFM_Data.groupby(['RFM_Flag','RFM_Segment'],as_index = False).Customer_Id.count()).rename(
        columns ={'Customer_Id':'Customer_Count'})


#### Exporting to csv
RFM_Flag.to_csv("RFM_Tag", header = True,index = False)

