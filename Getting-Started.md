### Installation Environment

Before you use our system, make sure the environment fits perfectly. This is a list of necessary things.
- **Arduino UNO** `UNO` becomes the main body to connect the sensors.
- **Ultrasonic sensors** You need four ultrasonic sensors. And these must positioned parallel aligned in two pairs. Prepare inexpensive one which like `HC-SR06` we used.
- **Batteries** If you want to connect wirelessly, you need a battery to supply power.
- **Wifi Shield & Server** It is necessary to send data to the application. The server can use what you want.
- **Application** To view the processed data directly.

We prepared a picture of the architecture. It will help you understand the system.

![architecture](./projects/img/architecture.png)

And this picture depicts our actual test environment.<br>
On the right is the arduino case we made. We recommend you using a 3D printer when making your own.

There is one thing you need to know when you make a case. The ultrasonic sensor sends sound waves and measure the time when sound waves bounce against the wall. Then use the time and the speed of ultrasonic waves to calculate the distance. The case should also act as a barrier to reflecting sound waves. Therefore, make sure that you do not only fills arduino, but also acts as a wall.
The following figures were 3D modelling captures of a case with 3D printing.

![environment](./projects/img/environment.png) ![case](./projects/img/case.jpg)

### 3D Chassis Model
<!--우리는 또한 아두이노 chassis 제작을 위한 3D model도 제공한다.
당신이 3D printer를 사용할 수 있다면 이 모델을 이용하면 된다.
아래 사진은 우리가 제공하는 3D model의 일부 snapshot이다.-->
We also provide 3D model file for making arduino chassis.
You can use this model if you have 3D printer.
Below images are some snapshots 3D models that we provide.

![L1-1](./projects/img/model1_1.png)
![L1-2](./projects/img/model1_2.png)<br>
![L2-1](./projects/img/model2_1.png)
![L2-2](./projects/img/model2_2.png)

### Basic Principle
The basic principle what PEOPLE-INSIDE used, is to distinguish between *IN* and *OUT* of the person or people.<br>
Suppose the sensors in the following figures, A and B. If the A sensor detects a person first, it means *IN*. And the reverse, of course it means *OUT*.<br>
The right-hand side is actually a graph of the serial data that the sensor recognizes. *x* axis is time and *y* axis is measured distance. The blue one is the serial data of the A sensor and the yellow one is the B sensor's. You can figure the measured distance of the A sensor decreased first.<br>
So, if you interpret the graph, you can see that the person initially did *IN*. And then he or she did *OUT*.

![principle](./projects/img/principle.png) ![graph](./projects/img/graph.PNG)
