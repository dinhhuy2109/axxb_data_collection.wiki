```bash
# Left robot
NAMESPACE=left; ROBOT_IP=192.168.0.11;
# Right robot
NAMESPACE=right; ROBOT_IP=192.168.0.21;

# Denso driver
roslaunch denso_control rc8_ros_driver.launch namespace:=$NAMESPACE ip:=$ROBOT_IP

# Ensenso driver
roslaunch ikea_perception ensenso_driver.launch serial:=150534

# Calibration pipeline

roslaunch ikea_calibration camera_robot_calibration.launch            \
namespace:=$NAMESPACE grid_spacing:=15.94 samples:=25 pausetime:=2.0  \
mindist:=0.7 maxdist:=1.0 maxtilt:=15
```