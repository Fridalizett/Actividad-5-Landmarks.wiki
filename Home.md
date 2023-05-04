# **Actividad-5-Landmarks**

### Implementar el código requerido para generar el seguimiento de los siguientes waypoints (puntos de referencia), ajustando el tiempo de muestreo: “sampleTime”, vector de tiempo: “tVec”, pose inicial: “initPose”, y los waypoints: “waypoints”

Trayectoria 1

![image](https://user-images.githubusercontent.com/100945720/236064396-1b91ae45-c572-44e2-9625-0f83954684c0.png)

```MATLAB
%% Simulation parameters
sampleTime = 0.1;               % Sample time [s]
tVec = 0:sampleTime:134;         % Time array

initPose = [2;2;pi];             % Initial pose (x y theta)
pose = zeros(3,numel(tVec));    % Pose matrix
pose(:,1) = initPose;

% Define waypoints
waypoints = [2,2; -5,4; 4,-0.5; -3.5,-3; 0,2.5; -1.5,0; 1,-2.5; 0,0];
```

![image](https://user-images.githubusercontent.com/100945720/236065229-1707a0a3-e681-4ce5-98da-372a97b7cba0.png)


Trayectoria 2

![image](https://user-images.githubusercontent.com/100945720/236064537-3f769d00-f243-4705-be3f-03d1891980f3.png)

```Matlab
%% Simulation parameters
sampleTime = 0.1;               % Sample time [s]
tVec = 0:sampleTime:165;         % Time array

initPose = [2;5;2*pi/4];             % Initial pose (x y theta)
pose = zeros(3,numel(tVec));    % Pose matrix
pose(:,1) = initPose;

% Define waypoints
waypoints = [2,5; -5,3; -5,-2; 2,-5; 5,2; -3,2; -4,-4; 4,-3];
```
![image](https://user-images.githubusercontent.com/100945720/236070766-161c365a-0bab-4c1d-bba0-144131f451dc.png)


Trayectoria 3

![image](https://user-images.githubusercontent.com/100945720/236064650-4b5088d8-ad60-42b7-8796-393145b8dc25.png)

```Matlab
%% Simulation parameters
sampleTime = 0.1;               % Sample time [s]
tVec = 0:sampleTime:115;         % Time array

initPose = [-3;4;-pi/4];             % Initial pose (x y theta)
pose = zeros(3,numel(tVec));    % Pose matrix
pose(:,1) = initPose;

% Define waypoints
waypoints = [-3,4; 3,3; 1,-3; -1,-1; 1,4; -3,-4; 2,-1];
```

![image](https://user-images.githubusercontent.com/100945720/236073407-7d4c1767-3cb0-4f27-ab26-6de839cd80d5.png)


### Generar los waypoints (puntos de referencia) necesarios para obtener las siguientes trayectorias, ajustando el tiempo de muestreo: “sampleTime”, vector de tiempo: “tVec”, pose inicial: “initPose”, y los waypoints: “waypoints”

Figura 1 (perro)

![image](https://user-images.githubusercontent.com/100945720/236064997-376d371d-a63d-4a1b-985e-1f55debfdc63.png)

```Matlab
```

Figura 2 (flor)

![image](https://user-images.githubusercontent.com/100945720/236065053-27ad7c27-010a-4854-aa07-822600d2a3dd.png)

```Matlab
%% Simulation parameters
sampleTime = 0.01;               % Sample time [s]
tVec = 0:sampleTime:230;         % Time array

initPose = [4;1;pi];             % Initial pose (x y theta)
pose = zeros(3,numel(tVec));    % Pose matrix
pose(:,1) = initPose;

% Define waypoints
%flor
waypoints = [4,1; 2,1; 0,3; 2,3; 4,1; 6,1; 8,3; 6,3; 4,1; 4,5; 2,3; 2,5; 0,5; 2,7; 0,9; 2,9; 2,11; 4,9; 6,11; 6,9; 8,9; 6,7; 8,5; 6,5; 6,3; 3,6; 3,8; 5,8; 5,6; 3,6];
```
![image](https://user-images.githubusercontent.com/100945720/236122490-18ae0fda-808f-4f4a-b51f-311a0ca0d7c4.png)


Figura 3 (cereza)

![image](https://user-images.githubusercontent.com/100945720/236065104-fc5357ca-8196-48a2-adc9-8d34c9a07717.png)

```Matlab
```
