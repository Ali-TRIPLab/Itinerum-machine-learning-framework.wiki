In order to detect the mode of transport, a Random Forest (RF) model has been generated based on 10,518 validated trips
from MTL Trajet Survey [1]. The attributes used in the RF model have been shown in TABLE1 at the end of this page. 




Such attributes can be gathered 
The process for generating such attributes has been shown in the following flowchart:

<p align="center">
<img src = "https://github.com/Ali-TRIPLab/Itinerum-machine-learning-framework/blob/master/mode_detection_functions.png?raw=true" width = "500">
</p>



***
<table class="tg">
  <tr>
    <th class="tg-9hbo">Attributes</th>
    <th class="tg-9hbo">Definition</th>
  </tr>
  <tr>
    <td class="tg-jogk" colspan="2"><i><b>GPS tracks characteristics</td>
  </tr>
  <tr>
    <td class="tg-yw4l">cumulative_distance</td>
    <td class="tg-yw4l">Cumulative distance (m) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">direct_distance</td>
    <td class="tg-yw4l">Direct distance (m) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">travel_time</td>
    <td class="tg-yw4l">Travel Time (min.) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">avg_speed</td>
    <td class="tg-yw4l">Average speed (km/h) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">speed85</td>
    <td class="tg-yw4l">85th percentile speed (km=h2) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">max_accelarate</td>
    <td class="tg-yw4l">Maximum Acceleration (km=h2) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">min_accelarate</td>
    <td class="tg-yw4l">Minimum Acceleration (km=h2) between O-D</td>
  </tr>
  <tr>
    <td class="tg-yw4l">diff_max_min_accel</td>
    <td class="tg-yw4l">Difference between Min. and Max. Acceleration (km=h2) between O-D</td>
  </tr>
  <tr>
    <td class="tg-jogk" colspan="2"><i><b>Time and Day characteristics</td>
  </tr>
  <tr>
    <td class="tg-yw4l">hour_end</td>
    <td class="tg-yw4l">Time of day from 0 to 24</td>
  </tr>
  <tr>
    <td class="tg-yw4l">day</td>
    <td class="tg-yw4l">1: Monday, 2: Tuesday, 3:Wednesday. 4:Thursday, 5:Friday. 6:Saturday, 7:Sunday</td>
  </tr>
  <tr>
    <td class="tg-yw4l" colspan="2"><i><b>Socio-demographics characteristics</td>
  </tr>
  <tr>
    <td class="tg-yw4l">age</td>
    <td class="tg-yw4l">0: age between 16-24 ,1: 25-34 , 2: 35-44, 3: 45-54, 4: 55-65, 5: 65+</td>
  </tr>
  <tr>
    <td class="tg-yw4l">sex</td>
    <td class="tg-yw4l">0:male, 1: female, 2: other/neither</td>
  </tr>
  <tr>
    <td class="tg-yw4l">occupation</td>
    <td class="tg-yw4l">0:full-time worker, 1: part-time worker, 2: Student,<br>3: Student and worker, 4: Retired 5: At home</td>
  </tr>
  <tr>
    <td class="tg-yw4l">avg_neibor_price</td>
    <td class="tg-yw4l">The average value of residential buildings around each individual’s home</td>
  </tr>
  <tr>
    <td class="tg-jogk" colspan="2"><i><b>Geographical and closeness characteristics</td>
  </tr>
  <tr>
    <td class="tg-yw4l">distance_stop_start</td>
    <td class="tg-yw4l">Direct Distance between origin and nearest public transit stop</td>
  </tr>
  <tr>
    <td class="tg-yw4l">distance_stop_end</td>
    <td class="tg-yw4l">Direct Distance between destination and nearest public transit stop</td>
  </tr>
  <tr>
    <td class="tg-yw4l">orig_in_cbd</td>
    <td class="tg-yw4l">1: if the origin is located in Montreal’s CBD, 0: otherwise</td>
  </tr>
  <tr>
    <td class="tg-yw4l">dest_in_cbd</td>
    <td class="tg-yw4l">1: if the destination is located in Montreal’s CBD, 0: otherwise</td>
  </tr>
  <tr>
    <td class="tg-yw4l">orig_in_mtl_island</td>
    <td class="tg-yw4l">1: if the origin is located in Montreal Island, 0: otherwise</td>
  </tr>
  <tr>
    <td class="tg-yw4l">dest_in_mtl_island</td>
    <td class="tg-yw4l">1: if the destination is located in Montreal Island, 0: otherwise</td>
  </tr>
</table>
***



### References:
[1] Patterson, Z. and K. Fitzsimmons (2017) MTL Trajet, Working Paper, 2017-2, Concordia
15 University, TRIP Lab, Montreal, Canada.