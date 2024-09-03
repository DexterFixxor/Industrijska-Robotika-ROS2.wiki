Ovde možete pronaći uputstvo za pokretanje svih potrebnih nodova.

**NAPOMENA:** Ne preporučujem da se išta modifikuje u paketu koji ste dobili iz razloga što može doći do neočekivanih i nedefinisanih ponašanja.

Pre prve upotrebe proverite da imate instaliran:
* Webots 2023
* ROS Humble MoveIt 2, za instaliranje ovoga koristiti `sudo apt install ros-humble-moveit*`. Zvezdica označava da će svi dodatni paketi za moveit biti instalirani

Podešavanje putanja za mesh u PROTO fajlovima: otvoriti Panda.proto fajl u paketu webots_ros2_panda/protos i na svakom mestu gde piše home/Dexter/... potrebno je promeniti na putanju u vašem računaru kako bi webots mogao da učita fajl.

Nakon što ste instalirali sve potrebne dodatke, potrebno je da se bilduje okruženje. U terminalu otići do foldera _ros2_ws_ i tamo pozvati `colcon_build`, nakon čega ćete sourcovati sa `source install/setup.bash` takođe iz terminala dok ste u folderu ros2_ws, i zatim pokrenuti odgovarajuće nodove:
* ros2 launch webots_ros2_panda world_launch.py
* ros2 launch webots_ros2_panda moveit_nodes.py

**Moveit_nodes.py** ce pokrenuti odgovarajući kontroler za Panda robota unutar simulacije i nakon toga odgovarajuće moveit nodove. U pitanju su movegroup kontroleri koje sam unapred podesio i ne smete ih modifikovati. 

Nakon što je sve pokrenuti, otvoriće se webots i Rviz. U rvizu je moguće preko GUI-a zadavati komande robotu, pa se preporučuje da se malo sa time poigra inicijalno. 
Nakon toga, pogledati propratni [video snimak](https://www.youtube.com/watch?v=ggOROufX0tE&ab_channel=AleksandarHaber) za detalje koriscenja movegroup alata u C++ kodu. Ovaj kod možete pozivati gde god želite, unutar neke klase i slično, na vama je da se odlučite kakvu ćete arhitekturu da napravite. Spomenuta klasa može biti i klasa koja nasleđuje od Node klase iz ROS2 kako biste lakše sve organizovali po metodama i kreirali servise i akcije po potrebi. Svakako, ovo nije nužno i sve može biti implementirano bez korišćenja klasa.
