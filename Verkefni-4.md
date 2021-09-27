
sudo kóði 
```
lastTrun = "";
task main(){
  while(true){
      if(svart Ã¡ miÃ°ju sensor){
          leftmotor = 80
          rightmotor = 80
          lastTrun = "C";
      }
      else if(svart Ã¡ hÃ¦gri sensor){
          leftmotor = 80
          rightmotor = 0
          lastTrun = "R";
      }
     else if(svart Ã¡ vinstri sensor){
          leftmotor = 0
          rightmotor = 80
          lastTrun = "L";
      }
    if(svart finnst ekki){

    }
  }

}

```

Kóði
```cpp
#pragma config(Sensor, in4,    lineFollowerRIGHT,   sensorLineFollower)
#pragma config(Sensor, in2,    lineFollowerCENTER,  sensorLineFollower)
#pragma config(Sensor, in3,    lineFollowerLEFT,    sensorLineFollower)
#pragma config(Motor,  port1,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port10,           leftMotor,     tmotorNormal, openLoop)
#pragma config(Sensor, dgtl1,  stopButton,     sensorTouch)
#define threshold 505
// 1 = L
// 2 = C
// 3 = R
float turnPrecent = 0.0;
float turnspeed = 60;
float speed = 60;
int LastTurn;
void search();
void lineFollow()
{
	if(SensorValue(lineFollowerRIGHT) > threshold)
	{
		LastTurn = 3;
		motor[leftMotor]  = turnspeed*turnPrecent;
		motor[rightMotor] = turnspeed;

	}

	if(SensorValue(lineFollowerCENTER) > threshold)
	{
		LastTurn = 2;
		motor[leftMotor]  = speed;
		motor[rightMotor] = speed;

	}

	if(SensorValue(lineFollowerLEFT) > threshold)
	{
		LastTurn = 1;
		motor[leftMotor]  = turnspeed;
		motor[rightMotor] = turnspeed*turnPrecent;

	}
	else if(SensorValue(lineFollowerLEFT) < 170 && SensorValue(lineFollowerCENTER) < 170 && SensorValue(lineFollowerRIGHT) < 170  )
	{
		search();
	}
}
void search()
{
	if(LastTurn == 2)
	{
		motor[leftMotor]  = -63;
		motor[rightMotor] = -63;
	}
	if(LastTurn == 3)
	{
		motor[leftMotor]  = -40;
		motor[rightMotor] = -63;
	}
	if(LastTurn == 1)
	{
		motor[leftMotor]  = -63;
		motor[rightMotor] = -40;
	}
}

task checkStopButton()
{
	while(true)
	{
		if(SensorValue[stopButton] == 1 || vexRT[Btn7U] == 1)
		{
			stopAllTasks();
		}
	}

}
task main()
{
	startTask(checkStopButton);
	wait1Msec(2000);
	while(true)
		{
			lineFollow();
		}



}
```
[Video](https://www.youtube.com/watch?v=y2LrZ0N-z6I)