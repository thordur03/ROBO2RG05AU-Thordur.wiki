# Hluti 1
```cpp
#pragma config(Sensor, in5,    armPot,         sensorPotentiometer)
#pragma config(Sensor, dgtl1,  stopButton,     sensorTouch)
#pragma config(Sensor, dgtl3,  rightEncoder,   sensorQuadEncoder)
#pragma config(Sensor, dgtl5,  leftEncoder,    sensorQuadEncoder)
#pragma config(Motor,  port1,           rightMotor,    tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port2,           armMotor,      tmotorVex269_MC29, openLoop)
#pragma config(Motor,  port3,           clawMotor,     tmotorVex269_MC29, openLoop)
#pragma config(Motor,  port10,          leftMotor,     tmotorServoContinuousRotation, openLoop)


task checkStopButton()
{
	while(SensorValue[stopButton] == 0);
	stopAllTasks();
}
task main ()
{
	startTask(checkStopButton);
	while(1 == 1)
	{

		motor[leftMotor]  = vexRT[Ch2];
		motor[rightMotor] = vexRT[Ch3];


		if(vexRT[Btn5U] == 1 && sensorValue[armPot] < 2800)       	
		{
			motor[armMotor] = 60;    	
		}
		else if(vexRT[Btn5D] == 1 )  	
		{
			motor[armMotor] = -60;   	
		}
		else                      		
		{
			motor[armMotor] = 0;      	
		}


		if(vexRT[Btn6U] == 1)       	
		{
			motor[clawMotor] = 127;  		
		}
		else if(vexRT[Btn6D] == 1)  	
		{
			motor[clawMotor] = -127; 		
		}
		else                      		
		{
			motor[clawMotor] = 0;    		
		}
		if(vexRT[Btn7L] == 1)
			{
				motor[leftMotor]  = 127;
			motor[rightMotor] = -127;

		}
	}
}

```
[hluti 1 video](https://youtu.be/DmVrg3LHfSQ)
# Hluti 2
![diagram](https://github.com/thordur03/ROBO2RG05AU-Thordur/blob/main/Verkefni-1/verk2hluti1.drawio.png)
```cpp
#pragma config(Sensor, dgtl3,  rightEncoder,        sensorQuadEncoder)
#pragma config(Sensor, dgtl5,  leftEncoder,         sensorQuadEncoder)
#pragma config(Motor,  port1,           rightMotor,    tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port10,          leftMotor,     tmotorServoContinuousRotation, openLoop)
#pragma config(Sensor, dgtl1,  stopButton,     sensorTouch)
#define BASELENGTH 562
#define BASEDEG 23/10
void drive(int dist,int f_b,float speed=127){
	while(SensorValue[rightEncoder]<dist && SensorValue[rightEncoder]>dist*-1){
		if(abs(SensorValue[rightEncoder]) == abs(SensorValue[leftEncoder]))
		{
			
			motor[rightMotor] = speed*f_b;		    
			motor[leftMotor]  = speed*f_b;		    
		}
		else if(abs(SensorValue[rightEncoder]) > abs(SensorValue[leftEncoder]))	
		{
			motor[rightMotor] = speed*0.9*f_b;		   
			motor[leftMotor]  = speed*f_b;		    
		}
		else	
		{
			
			motor[rightMotor] = speed*f_b;		    
			motor[leftMotor]  = speed*0.9*f_b;		    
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
task checkStopButton()
{
	while(SensorValue[stopButton] == 0){};
	stopAllTasks();
}
task main()
{
	startTask(checkStopButton);
	for(int i=0;i<14;i++){

		resetEncoder();
		drive(300,1);
		stopAllMotor();
		resetEncoder();
		turn(90*turnArray[i]);

	}
	stopAllTasks();

}

```
[Verkefni 2 Hluti 2 video](https://www.youtube.com/watch?v=MLdehN4svSU&feature=youtu.be)