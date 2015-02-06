# WiFi APs treated similar to features in SLAM

This page covers the idea to estimate the position of APs similar to the features in a SLAM system. The idea is based on representing the knowledge in graph-based way using the g2o optimization software. The user is asked to walk inside the building and stepometer estimates his motion with additional combination of orientation sensor. Simultaneously, the WiFi scanning is performed.

After a part/whole sequence the following steps are performed:
1. Gather all measurements with information about: pose (x,y,angle), ID of pose, WiFi distance measurement, ID of WiFi network

2. Sort the whole database by ID of WiFi network and then process each network independently

3. For the set of measurements of the same WiFi network, find two measurements with the greatest angle distance. Then find the third measurement with with the greatest angle distance with respect to the previously two chosen poses.

4. Using 3 poses, transform coordinates systems, and representing the measurement constrains as: (http://jwilson.coe.uga.edu/EMAT6680Fa05/Schultz/6690/Barn_GPS/Barn_GPS.html)

![Triliteration equations 1](http://jwilson.coe.uga.edu/EMAT6680Fa05/Schultz/6690/Barn_GPS/barn_eq1.jpg)

Then using triliteration, we can estimate the AP position:

![Triliteration equations 1](http://jwilson.coe.uga.edu/EMAT6680Fa05/Schultz/6690/Barn_GPS/barn_eq2.jpg)

5. Transform found initial position of AP from local coordinate system to global coordinate system

6. Add all WiFi measurements of given network to the graph and initialize WiFi position as previously computed


### RESULTS
1. The stepometer trajectory (red) on the sequence starting and ending in the same point in PUT building. The black 'X' indicate the 3 chosen poses used to find the initial positon of AP:
![WIFI1](https://dl.dropboxusercontent.com/u/2559505/OpenAIL/WiFis_APasFeatures/WIFISLAM_1.png)

2. The estimated position of AP (blue star):
![WIFI2](https://dl.dropboxusercontent.com/u/2559505/OpenAIL/WiFis_APasFeatures/WIFISLAM_2.png)

3. Optimized graphs with different covariances representing how much we believe WiFi compared to stepometer:
![WIFI3](https://dl.dropboxusercontent.com/u/2559505/OpenAIL/WiFis_APasFeatures/WIFISLAM_3.png)
![WIFI4](https://dl.dropboxusercontent.com/u/2559505/OpenAIL/WiFis_APasFeatures/WIFISLAM_4.png)

4. The believed issues stem from the WiFi measurement inaccuracies. In the figure below, it is obvious where WiFi measurements were observed (green circles). It is evident, that those links strech the trajectory estimate once closer and once further from the APs and therefore destroy the good initial estimate of motion
![WIFI5](https://dl.dropboxusercontent.com/u/2559505/OpenAIL/WiFis_APasFeatures/WIFISLAM_5.png)

The proposed solutions seem to use the better model to convert dBm to meters or at least perform additional calibration steps. As for now, the idea's development is suspended :(
