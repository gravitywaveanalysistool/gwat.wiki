# Data Formats

GWAT supports two formats for data\
NOTE: Data should be quality controlled before using the GWAT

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
```

## Format 2
UTC   LAT   Long   P   T   Hu   Ws   Wd   Alt   D   Rs\
17:04:41	29.620410	-99.530108	964.2	25.3	80	2.4	301	417	1.125677	0.0\
...