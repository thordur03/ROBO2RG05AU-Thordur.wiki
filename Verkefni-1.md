# Hluti 1

<img src="https://github.com/thordur03/ROBO2RG05AU-Thordur/blob/main/Verkefni-1/Verkefni-1a.png" alt="Diagram" width="50%"/>  

## sudo kóði
```
for(i<6){
drive(forward)
drive(bacward)
}
```
```cpp
#pragma config(Motor,  port1,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port10,           leftMotor,     tmotorNormal, openLoop)
#define BASETIME 865 // BaseTime sem fer ca 50cm
void drive(int time,int f_b){ // drive fall sem fer fullan kraft áfram eða til baka
	motor[rightMotor] = 127 * f_b;		  
	motor[leftMotor]  = 127 * f_b;		  
	wait1Msec(time);
}
void stopMotor(int stopTime){
	motor[rightMotor] = 0;
	motor[leftMotor]  = 0;
	wait1Msec(stopTime);
}
task main()
{
	wait1Msec(2000);						
	for(int i =1;i<6;i++){
		drive(BASETIME*i,1);// keyri Áfram í Basetime
		stopMotor(500); 
		drive(BASETIME*i,-1);// keyri Afturábak í Basetime
		stopMotor(500);
		}
		stopAllTasks();
}

```
[Hluti 1 video (fjarstýring aftengist)](https://www.youtube.com/watch?v=A8cI_k5jmso)
# Hluti 2

<img src="https://github.com/thordur03/ROBO2RG05AU-Thordur/blob/main/Verkefni-1/Verkefni-1b.png" alt="Diagram" width="50%"/>  

## Sudo Kóði
```
for(i<6){
while(rencoder<basedist){
drive(forward)
}
while(rencoder<basedist){
drive(bacward)
}
}
```
```cpp
#pragma config(Sensor, dgtl3,  rightEncoder,        sensorQuadEncoder)
#pragma config(Sensor, dgtl5,  leftEncoder,         sensorQuadEncoder)
#pragma config(Motor,  port1,           rightMotor,    tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port10,          leftMotor,     tmotorServoContinuousRotation, openLoop)

#define BASELENGTH 562 // Base length sem er ca 50cm
void drive(int dist,int f_b,float speed=127){ // drive fall sem notar Encoder til að keyra beint
	while(SensorValue[rightEncoder]<dist && SensorValue[rightEncoder]>dist*-1){
		if(abs(SensorValue[rightEncoder]) == abs(SensorValue[leftEncoder]))
		{
			// Move Forward
			motor[rightMotor] = speed*f_b;		    // Right Motor is run at power level 80
			motor[leftMotor]  = speed*f_b;		    // Left Motor is run at power level 80
		}
		else if(abs(SensorValue[rightEncoder]) > abs(SensorValue[leftEncoder]))	// If rightEncoder has counted more encoder counts
		{
			// Turn slightly right
			motor[rightMotor] = speed*0.9*f_b;		    // Right Motor is run at power level 60
			motor[leftMotor]  = speed*f_b;		    // Left Motor is run at power level 80
		}
		else	// Only runs if leftEncoder has counted more encoder counts
		{
			// Turn slightly left
			motor[rightMotor] = speed*f_b;		    // Right Motor is run at power level 80
			motor[leftMotor]  = speed*0.9

			*f_b;		    // Left Motor is run at power level 60
		}
	}
}

void stopMotor(int stopTime){// stopMotor fall sem stoppar motorana í ákveðinn tíma
	motor[rightMotor] = 0;
	motor[leftMotor]  = 0;
	wait1Msec(stopTime);
}
void resetEncoder(){// fall sem setur value á encoder í 0
	SensorValue[rightEncoder] = 0;
	SensorValue[leftEncoder]  = 0;
}
task main()
{
	wait1Msec(2000);						
	for(int i =1;i<6;i++){
		drive(BASELENGTH*i,1);// keyri Áfram í Baselength
		stopMotor(500); 
		drive(BASELENGTH*i,-1);// keyri Afturábak í Baselength
		stopMotor(500);
		}
		stopAllTasks();


}

```
[Hluti 2 video](https://www.youtube.com/watch?v=HtBeOwotEMo)

# Hluti 3

<img src="https://github.com/thordur03/ROBO2RG05AU-Thordur/blob/main/Verkefni-1/hluti3.drawio.png" alt="Diagram" width="50%"/>  


```cpp
#pragma config(Sensor, dgtl3,  rightEncoder,        sensorQuadEncoder)
#pragma config(Sensor, dgtl5,  leftEncoder,         sensorQuadEncoder)
#pragma config(Motor,  port1,           rightMotor,    tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port10,          leftMotor,     tmotorServoContinuousRotation, openLoop)

#define BASELENGTH 562
#define BASEDEG 23/10
void drive(int dist,int f_b,float speed=127){
	while(SensorValue[rightEncoder]<dist && SensorValue[rightEncoder]>dist*-1){
		if(abs(SensorValue[rightEncoder]) == abs(SensorValue[leftEncoder]))
		{
			// Move Forward
			motor[rightMotor] = speed*f_b;		    // Right Motor is run at power level 80
			motor[leftMotor]  = speed*f_b;		    // Left Motor is run at power level 80
		}
		else if(abs(SensorValue[rightEncoder]) > abs(SensorValue[leftEncoder]))	// If rightEncoder has counted more encoder counts
		{
			// Turn slightly right
			motor[rightMotor] = speed*0.9*f_b;		    // Right Motor is run at power level 60
			motor[leftMotor]  = speed*f_b;		    // Left Motor is run at power level 80
		}
		else	// Only runs if leftEncoder has counted more encoder counts
		{
			// Turn slightly left
			motor[rightMotor] = speed*f_b;		    // Right Motor is run at power level 80
			motor[leftMotor]  = speed*0.9*f_b;		    // Left Motor is run at power level 60
		}
	}
}
void turn(int deg){
	if(0<deg){
		while(SensorValue[rightEncoder]<deg*BASEDEG){
			motor[rightMotor] = 80;
			motor[leftMotor]  = -80;
		}
	}
	else{
		while(SensorValue[leftEncoder]<abs(deg)*BASEDEG){
			motor[rightMotor] = -80;
			motor[leftMotor]  = 80;
		}
	}
}
void stopAllMotor(int stopTime=1000){
	motor[rightMotor] = 0;
	motor[leftMotor]  = 0;
	wait1Msec(stopTime);
}
void resetEncoder(){
	SensorValue[rightEncoder] = 0;
	SensorValue[leftEncoder]  = 0;
}
int turnArray[14]={1,-1,-1,1,1,-1,1,1,-1,1,1,-1,-1,1};
task main()
{
	for(int i=0;i<14;i++){
		stopAllMotor();
		resetEncoder();
		drive(300,1);
		stopAllMotor();
		resetEncoder();
		turn(90*turnArray[i]);

	}
	stopAllTasks();

}

```
[Hluti 3 Video](https://www.youtube.com/watch?v=K4N81cvqtrg)