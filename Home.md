Welcome to the Robotic_page wiki!

Permisos para leer y escribir en el dispositivo
ls /Dev/ttyUSB0
sudo adduser redsef dialout

# Segun book_ros2
Un publicador publica tipos de mensajes, el loger 
create wall timer, indicamos un temporizador para publicar en unos hercios, despues un bind para que haga algo cuando se acaba el tiempo 

  auto node = std::make_shared<PublisherNode>(); instanciamos un nodo, se ejecuta el constructor ycada 500 segungos publica en un topic

* En el subscriptor

* El directorio seria:
bumpstop
 Cmake
 package xml hay que poner las dependencias del paquete, los includes los msg de geometria  los del bumper del kobuki como "#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/int32.hpp""
 include para el final
  bumpstop
   bumpstopnodelipp
 launch para lanzar simultaneos nodos
  bumpstop.launch.py para el final
 src
  bumpstop
   bumpstopnode.cpp, va a tener un subscriptor y publicador, cada vez que reciba un msg en el bumper comprueba el estado y si no esta presionado da velocidad de 0 y si si pues la que sea
  bumpstopmain.cpp
  