# Launch Files

## sample.launch

In the sample program the HSR grasps the space on the right regardless of the task.  
Therefore, the attempt on that task immediately ends if the robot enters the wrong room.  
The task fails of course because the robot cannot grasp the object correctly.


```
$ roslaunch handyman sample.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- handyman_sample

You can change topic names and port numbers by modifying the launch file.

	
## teleop_key.launch

Participants can control and move the robot with a keyboard by starting this tool instead of the robot controller.

```
$ roslaunch handyman teleop_key.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- teleop_key_handyman

You can change topic names and port numbers by modifying the launch file.

### How to Operate

The operational controls for this program are as follows:

<table>
<tr><th></th>                  <th> Key </th><th> Description </th></tr>
<tr><td rowspan=2>Move</td>    <td> Arrow Keys </td><td> Move HSR </td></tr>
<tr>                           <td> s </td><td> Stop HSR </td></tr>
<tr><td rowspan=7>Move Arm</td><td> u </td><td> Move Arm Up </td></tr>
<tr>                           <td> j </td><td> Move Arm </td></tr>
<tr>                           <td> m </td><td> Stop Arm Down </td></tr>
<tr>                           <td> b </td><td> Make Arm - Vertical </td></tr>
<tr>                           <td> c </td><td> Make Arm - Horizontal </td></tr>
<tr>                           <td> g </td><td> Make Arm - Low position </td></tr>
<tr>                           <td> g </td><td> Grasp/Open hand </td></tr>
<tr><td rowspan=3>Message</td> <td> 1 </td><td> Send Message "Room_reached" </td></tr>
<tr>                           <td> 2 </td><td> Send Message "Object_grasped" </td></tr>
<tr>                           <td> 3 </td><td> Send Message "Task_finished" </td></tr>
<tr><td>Help</td>              <td> h </td><td> Show help </td></tr>
</table>


## teleop_key_with_rviz.launch

Start teleop_key_with_rviz.launch to boot other programs such as rviz simultaneously.

```
$ roslaunch handyman teleop_key_with_rviz.launch
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- teleop_key_handyman
- rviz

You can change topic names and port numbers by modifying the launch file.

