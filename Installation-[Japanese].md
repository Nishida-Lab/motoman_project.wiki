0. `catkin_ws`を作成してください。  
   尚、ROSのディストリビューションはIndigoです。  
   やり方は、[ROSの公式サイト](http://wiki.ros.org/indigo/Installation)をご覧ください。  

1. `clone`してください。  
   尚、'<catkin_ws>'はご自身で設定したcatkin_workspaceのパスに読み替えてください。  
   ```bash
   cd <catkin_ws>/src
   git clone https://github.com/RyodoTanaka/motoman.git
   ```

2. `wstool`してください。  
   ```bash
   cd <catkin_ws>
   wstool init src src/motoman_project/.rosinstall
   ```

3. `rosdep`してください。  
   ```bash
   cd <catkin_ws>
   rosdep install -i --from-paths src
   ```

4. `catkin_make`してください。  
   ```bash
   cd <catkin_ws>
   catkin_make
   ```