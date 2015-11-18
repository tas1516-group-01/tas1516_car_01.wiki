SLAM-Algorithmus ist bereits implementiert.

Quelle: [http://wiki.ros.org/hector_mapping](http://wiki.ros.org/hector_mapping)

hector_mapping ist eine Node, welche SLAM ohne Odometry und geringer Rechenleistung realisiert. Die Schätzung erfolgt mittels den Daten aus dem "scan" Topic (Laser Daten).

Diese Node veröffentlich die geschätzte Position:

slam_out_pose (geometry_msgs/PoseStamped)
The estimated robot pose without covariance

poseupdate (geometry_msgs/PoseWithCovarianceStamped)
The estimated robot pose with an gaussian estimate of uncertainty

Für das Erlernen einer Karte kann auf hector_mapping aufbauend hector_slam verwendet werden.

[http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot](http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot)