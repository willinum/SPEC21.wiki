get data from sensor

-add according plugin to your sensor in your .sdf file eg.: for a 'ray' sensor add 'libgazebo_ros_ray_sensor.so' from   		gazebo_ros_pkgs

	<sensor type="ray" name="sensor">
	...
	some sensor realted stuff
	...
	   <plugin name="my_ray_sensor_plugin" filename="libgazebo_ros_ray_sensor.so">
	      <ros>
		<!-- Configure namespace and remap to publish to /ray/range -->
		<namespace>/ray</namespace>
		<remapping>~/out:=range</remapping>
	      </ros>
	      <!-- Output as a Range, see aplugin sepcs for other types -->
	      <output_type>sensor_msgs/Range</output_type>
	      <!-- Clip intensity values so all are above 100, optional -->
	      <min_intensity>100.0</min_intensity>
	      <!-- Frame id for header of output, defaults to sensor's parent link name -->
	       <frame_name>ray_link</frame_name>   <!-- -->
	 </plugin> 
	 </sensor>
	 
 - this publishes the range data from the sensor to the ros2 topic /ray/range (cmd: ros2 topic list)
 - to print data to screen: ros2 topic echo /ray/range
 -visualize in rviz2: 
	run 'ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map <frame_name (eg. ray_link)>' 
	change fixed frame in rviz2 to <frame_name>
	in bottom left corner select 'add' and choose according type eg. Range
	click in column besides topic and select desired topic