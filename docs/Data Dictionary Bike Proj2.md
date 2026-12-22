**Data Dictionary**  
**Datasource 1 \- Trip Data ([https\://s3.amazonaws.com/tripdata](https://s3.amazonaws.com/tripdata))** 

ride\_id \- Unique id for the ride (str)  
rideable\_type \- Electric or classic bike (str)  
started\_at \- Datetime for start (dt)  
ended\_at \-  Datetime for finish (dt)  
start\_station\_name \- Name for station (str)  
start\_station\_id \- ID of start station (str)  
end\_station\_name \- Name of end station (str)  
end\_station\_id \- ID of end station (str)  
start\_lat \- Starting latitude (float)  
start\_lng \- Starting longitude (float)  
end\_lat \- Ending latitude (float)  
end\_lng \- Ending longitude (float)  
member\_casual \- Casual or member (membership tier)

**Legacy (Before February 2021\)**  
**\***highlighted items are unique to legacy  
Trip Duration \- (Stop Time \- Start Time) in minutes (int)  
Start Time \- Datetime for start (dt)  
Stop Time \- Datetime for finish (dt)  
Start Station ID \- Unique ID of start station (int)  
Start Station Name \- Name of start station (str)  
Start Station Latitude \- Same  
Start Station Longitude \- Same  
End Station ID \-  Unique id of end station (int)  
End Station Name \- Same  
End Station Latitude \- Same  
End Station Longitude \- Same  
Bike ID \- Unique ID for bike (int)  
User Type \-  Customer or subscriber (membership tier)  
Birth Year \- Year of birth (int)  
Gender \- Stored as 1 for male 2 for female (int) 0 for unknown

**Random Notes**

* Files with JC are out of scope (New Jersey) meaning we can’t just go month by month partitions until 2024  
* For months with more than 1 million trips, trips data is split into multiple CSVs within the same compressed file 

**Questions Answered By**

1. D1  
2. D1  
3. D1  
4. Ride charges?  
5. Client system?  
6. Work Orders?  
7. Event stream \- bikes available and stations reporting  
8. Event stream \- station empty stretches  
9. History Table \- Repair/work orders  
10. History Table \- Prices