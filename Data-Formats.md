# Data Formats

GWAT supports two formats for data\
IMPORTANT NOTES: 
```
* Data should be quality controlled before using the GWAT
* Any non-numeric or outlier value (ex: -1000000,-9999999,-999) will be ignored and pruned out of the input data
```

## Format 1
The first format is a file that contains both header data and profile data in separate sections, with the underscores being filled in with actual data values:
```
Flight Information:
Launch Date:            	      	                        	________________	     	                       	          	Launch Time: 	     	            	_____  	          	        	End of Ascent:	     	         	______
Station name:           	      	                        	______            	     	                       	          	Serialnumber:	     	            	_______
Ground values:
Pressure:               	      	                        	___ hPa              	     	                       	          	Temperature: 	     	            	___ °C   	          	        	Humidity:     	     	         	__ %
Wind Direction:         	      	                        	___ °                   	     	                       	          	Wind Speed:  	     	            	_ m/s     	          	        	Cloud group:  	     	         	_////
Position:
Longitude:              	      	                        	_____ °               	     	                       	          	Latitude:    	     	            	_____ ° 	          	        	Altitude:     	     	         	_ m
Staff:
Company:                	      	                        	
Operator:               	      	                        	                        	     	                       	          	
Events:
Highest Point:          	      	                        	___ hPa                	     	                       	          	_____ m
Tropopauses:            	      	                        	1.: ___ hPa           	     	                       	          	2.: ___ hPa 	     	            	
Max Winds:              	      	                        	1.: ___ hPa           	     	                       	          	             	     	            	
Remarks:


Profile Data:
Time                    	P     	T                       	Hu                      	Ws   	Wd                     	Long.     	Lat.         	Alt  	Geopot      	MRI       	RI        	Dewp.   	Virt. Temp    	Rs   	Elevation	Azimuth 	Range	D
[sec]                   	[hPa] 	[°C]                    	[%]                     	[m/s]	[°]                    	[°]       	[°]          	[m]  	[m]         	          	          	[°C]    	[°C]          	[m/s]	[°]      	[°]     	[m]  	[kg/m3]
 ___                             ___     __                              _                               ___     _                       _               _               _       _              ___             __               __              __              ___     _               _               _       _____
 ___                             ___     __                              _                               ___     _                       _               _               _       _              ___             __               __              __              ___     _               _               _       _____
 ___                             ___     __                              _                               ___     _                       _               _               _       _              ___             __               __              __              ___     _               _               _       _____
...
```

## Format 2
The default format for format 2 does not contain a header data section and rather only contains the profile data:
```
UTC	Lat	Long	P	T	Hu	Ws	Wd	Alt	D	Rs
___     ___     ____    _       _       __      __      __      ___     _       __
___     ___     ____    _       _       __      __      __      ___     _       __
___     ___     ____    _       _       __      __      __      ___     _       __
...
```

Due to format 2 not containing header data for tropopauses, launch date, latitude, and station name, this format will miss some data for the graph titles and tropopause. Our workaround includes us calculating the tropopause based off of the data and omitting the rest of the data from the graphs.

## Converting format 2 to format 1
Since researchers may want graphs with the extra information format 2 leaves out, a way to convert format 2 to format 1 is possible so researchers may input a tropopause they desire and also get more informative graphs.

To convert, a stripped down section of format 1's header data must be added to format 2 manually by the user:
```
Launch Date:                  ________
Station Name:                 ________
Latitude:                     ________
Tropopauses:                  1.:_____

Profile Data:

UTC	Lat	Long	P	T	Hu	Ws	Wd	Alt	D	Rs
___     ___     ____    _       _       __      __      __      ___     _       __
___     ___     ____    _       _       __      __      __      ___     _       __
___     ___     ____    _       _       __      __      __      ___     _       __
...
``` 
NOTE: It is important to leave the blank line below "Profile Data:" as if no space is present the first line of data will be skipped