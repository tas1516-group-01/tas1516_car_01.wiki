# ackermann_vehicle

Ackermann vehicle ist grundsätzlich das Fahrzeugmodell des Roboters. Es modelliert einen Roboter mit vier Rädern. Die vielen Topics zum ackermann_vehicle kommen hauptsächlich aus der Node ackermann_vehicle/ackermann_controller. Diese Topics werden vom Simulator gelesen und steuern die einzelnen Räder des Robotermodells. Folgendes Bild zeigt alle Steuer-Topics.
![Topics von Fahrzeugmodell](http://abload.de/img/topicsforwheelcontrolm5u3a.png)
Was die Topics machen kann man einigermaßen aus den Namen ablesen. Es gibt für jede Seite jeweils ein Lenk-,Stoßdämpfer(?)- und Achsenkommando. Stoßdämpfer und Achse gibt es jeweils für Vorne und Hinten. Wie das genau funktioniert müssen wir nicht wissen, weil das alles schon implementiert ist. Die Topics werden von ackermann_vehicle/gazebo gelesen und im Simulator entsprechend umgesetzt. Das folgende Bild zeigt die Anbindung von unserem Teil zum Ackermann Modell.

![Topics](http://abload.de/img/connectiontovecwduwg.png)

Wichtiger ist aber, dass die Kommandos von cmd_vel_ackermann_bridge_node kommen. Im manuellen Modus kommen die Kommandos von hier. Wenn man den Roboter autonom fahren lässt, muss man die Kommandos offenbar(?) von tas_autonomous_control_node kommen. Alles was man der Node sagen muss, ist dass es ackermann_vehicle/ackermann_cmd topics veröffentlichen muss. Die entsprechenden Nodes werden im folgenden Bild gezeigt.

![Steuerung des Modells](http://abload.de/img/controlling_ackermann9rkaj.png)

Beide Nodes lesen das cmd_vel Topic, was z.B. vom turtlebot_teleop_keyboard node veröffentlicht wird, aber auch vom Fahrzeug im Simulator. Warum das Fahrzeug dieses Topic veröffentlicht weiß ich noch nicht aber ich vermute mal das zeigt einfach an, wie das Fahrzeug sich tatsächlich bewegt hat(?)