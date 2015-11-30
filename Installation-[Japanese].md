0. `catkin_ws`を作成してください。  
   尚、ROSのディストリビューションはIndigoです。  
   やり方は、[ROSの公式サイト](http://wiki.ros.org/indigo/Installation)をご覧ください。  

1. `clone`してください。  
   尚、`<catkin_ws>`はご自身で設定したcatkin_workspaceのパスに読み替えてください。  
   ```bash
   cd <catkin_ws>/src
   git clone https://github.com/Nishida-Lab/motoman_project.git
   git clone https://github.com/RyodoTanaka/motoman.git
   ```

2. `wstool`してください。  
   ```bash
   cd <catkin_ws>
   wstool init src src/motoman_project/.rosinstall
   ```

3. 以下のパッケージを`apt-get`してください。
   ```bash
   sudo apt-get install ros-indigo-industrial-msgs 
   sudo apt-get install ros-indigo-industrial-robot-simulator
   sudo apt-get install ros-indigo-industrial-robot-client
   sudo apt-get install ros-indigo-ros-controllers
   ```

4. `rosdep`してください。  
   ```bash
   cd <catkin_ws>
   rosdep install -i --from-paths src
   ```

5. `catkin_make`してください。  
   ```bash
   cd <catkin_ws>
   catkin_make
   ```
