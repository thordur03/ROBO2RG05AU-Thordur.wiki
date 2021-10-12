
# Lýsing
![Mynd_Af_Robot](mynd.url)  
Robotinn á að fylgja línu svo er glas á línuni og robotinn á að taka upp glasið þegar hann sér það,  
og hann fer með það á einhvað svæði.   
Þegar hann er búinn að skila glasinu á hann snúa við og finna línuna aftur.

```cpp
#pragma config(Sensor, in2,    lineFollowerCENTER, sensorLineFollower)
#pragma config(Sensor, in3,    lineFollowerLEFT, sensorLineFollower)
#pragma config(Sensor, in4,    lineFollowerRIGHT, sensorLineFollower)
#pragma config(Sensor, in1,    lightSensor,    sensorReflection)
#pragma config(Sensor, in5,    armPot,         sensorPotentiometer)
#pragma config(Sensor, dgtl1,  stopButton,     sensorTouch)
#pragma config(Sensor, dgtl11, sonarSensor,    sensorSONAR_cm)
#pragma config(Motor,  port10,           rightMotor,    tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port2,           armMotor,      tmotorVex269_MC29, openLoop)
#pragma config(Motor,  port3,           clawMotor,     tmotorVex269_MC29, openLoop)
#pragma config(Motor,  port1,          leftMotor,     tmotorServoContinuousRotation, openLoop, reversed)


#define threshold 505
bool onLine = true;
bool glassLoaded = false;
bool obsicleAhead = false;
bool light = true;
bool armUp = true;
bool pickGlass = false;
int lastTurn;

void openclaw(bool closeOpen){ // fall sem opnar og lokar klónni
	if(closeOpen){
		motor[clawMotor] = 100;
		wait1Msec(1000);
		motor[clawMotor] = 0;
	}
	else{
		motor[clawMotor] = -100;
		wait1Msec(1000);
		motor[clawMotor] = 0;
	}
}
void gyroTurn(int degrees10,int right,int left) // fall sem notar gyro til að beygja eftir gráðum
{
 
  SensorType[in6] = sensorNone;
  wait1Msec(1000);
  
  SensorType[in6] = sensorGyro;
  wait1Msec(2000);


  int error = 5;

 
  while(abs(SensorValue[in6]) < degrees10 - 100)
  {
    motor[rightMotor] = 60 * left;
    motor[leftMotor] = 60 * right;
  }
  
  motor[rightMotor] = 5* left;
  motor[leftMotor] = 5 * right;
  wait1Msec(100);

 if(right == -1){
  while(abs(SensorValue[in6]) > degrees10 + error || abs(SensorValue[in6]) < degrees10 - error)
  {
    if(abs(SensorValue[in6]) > degrees10)
    {
      motor[rightMotor] = 40*right;
      motor[leftMotor] = 40*left;
    }
    else
    {
      motor[rightMotor] = 40*left;
      motor[leftMotor] = 40*right;
    }
  }
  
  motor[rightMotor] = 0;
  motor[leftMotor] = 0;
  wait1Msec(250);
}
else  if(left == 1){
  while(abs(SensorValue[in6]) > degrees10 + error || abs(SensorValue[in6]) < degrees10 - error)
  {
    if(abs(SensorValue[in6]) > degrees10)
    {
      motor[rightMotor] = 40*left;
      motor[leftMotor] = 40*right;
    }
    else
    {
      motor[rightMotor] = 40*right;
      motor[leftMotor] = 40*left;
    }
  }
  
  motor[rightMotor] = 0;
  motor[leftMotor] = 0;
  wait1Msec(250);
}
}
void operateArm(float setArmPotition){ // fall sem setur arminn í einhverja stoðu og notar potentio meter til að finna stöðuna
	if(setArmPotition<SensorValue[armPot]){
		while(setArmPotition<SensorValue[armPot]){
			motor[armMotor] = -30;
		}
		motor[armMotor] = 0;
	}
	else if(setArmPotition>SensorValue[armPot]){
				while(setArmPotition>SensorValue[armPot]){
			motor[armMotor] = 50;
		}
		motor[armMotor] = 0;
	}
}
void search() // Search fall til að finna línuna ef róbotinn tínir henni 
{
	if(lastTurn == 2)
	{
		motor[leftMotor]  = -63;
		motor[rightMotor] = -63;
	}
	if(lastTurn == 3)
	{
		motor[leftMotor]  = -40;
		motor[rightMotor] = -63;
	}
	if(lastTurn == 1)
	{
		motor[leftMotor]  = -63;
		motor[rightMotor] = -40;
	}
}

void lineFollow() // Fall til að elta línuna
{
	if(SensorValue(lineFollowerRIGHT) > threshold)
	{
		onLine = true;
		lastTurn = 3;
		motor[leftMotor]  = 60;
		motor[rightMotor] = 40;

	}

	if(SensorValue(lineFollowerCENTER) > threshold)
	{
		onLine = true;
		lastTurn = 2;
		motor[leftMotor]  = 60;
		motor[rightMotor] = 60;

	}

	if(SensorValue(lineFollowerLEFT) > threshold)
	{
		onLine = true;
		lastTurn = 1;
		motor[leftMotor]  = 40;
		motor[rightMotor] = 60;

	}
	if(SensorValue(lineFollowerLEFT) < 170 && SensorValue(lineFollowerCENTER) < 170 && SensorValue(lineFollowerRIGHT) < 170  )
	{
		onLine = false;
		search();
	}
}


void pickUpGlass(){ // fell sem tekur upp glasið
	openclaw(true);
	operateArm(1700);
	armUp = false;
	motor[rightMotor] = 40;
	motor[leftMotor]= 40;
	wait1Msec(1000);
	motor[rightMotor] = 0;
	motor[leftMotor]= 0;
	motor[clawMotor] = -80;
	wait1Msec(2000);
	pickGlass = false;
	glassLoaded = true;
}

task checkStopButton() // taks sem checkar hvort stop takkanir hafa verið ýtt á og stoppar allt 
{
	while(true)
	{
		if(SensorValue[stopButton] == 1 || vexRT[Btn7U] == 1)
		{
			stopAllTasks();
		}
	}

}
task showBattery() // sýnir batterí level
{
	bLCDBacklight = true;									
	string mainBattery, backupBattery;

	while(true)														
	{
		clearLCDLine(0);											
		clearLCDLine(1);											

		
		displayLCDString(0, 0, "Primary: ");
		sprintf(mainBattery, "%1.2f%c", nImmediateBatteryLevel/1000.0,'V'); 
		displayNextLCDString(mainBattery);

	
		displayLCDString(1, 0, "Backup: ");
		sprintf(backupBattery, "%1.2f%c", BackupBatteryLevel/1000.0, 'V');	//Build the value to be displayed
		displayNextLCDString(backupBattery);

		
		wait1Msec(100);
	}
}
task checkSensors(){ // task sem skoðar  light og sonar sensorinn 
	while(true){
		if(SensorValue[lightSensor]>390){
			light = false;
		}
		else{
			light = true;
		}
		if(SensorValue[sonarSensor]<=37 && armUp == true){
			obsicleAhead = true;
		}
		else{
			obsicleAhead = false;
		}
	}
}
void drive(int time){ // drive fall sem keyrir beint í áhveðinn tíma
			motor[leftMotor] = 100;
			motor[rightMotor] = 100;
			wait1Msec(time);
			motor[leftMotor] = 0;
			motor[rightMotor] = 0;	
}
task main() // 
{
	startTask(checkStopButton);
	startTask(checkSensors);
	startTask(showBattery);
	operateArm(2300);
	armUp = true;
	while(true){
	while(light){
		if(glassLoaded == true){
			motor[leftMotor] = 0;
			motor[rightMotor] = 0;
			operateArm(2000);
			drive(2000);
			gyroTurn(900,-1,1);
			drive(2000);
			operateArm(1600);			
			wait1Msec(500);
			openclaw(true);
			glassLoaded = false;
			operateArm(2100);		
			gyroTurn(1400,-1,1);
			drive(3000);
		}

		else if(obsicleAhead == false && pickGlass == false )
		{
			lineFollow();
		}
		else if(obsicleAhead && onLine){
			motor[leftMotor] = 0;
			motor[rightMotor] = 0;
			wait1Msec(2000);
			if(obsicleAhead){
				pickGlass = true;
			}

		}
		if (pickGlass) {
			pickUpGlass();
		}
	}
}


}
```
sudo kóði
```cpp
lineFollow()
if(finnurglas){
armur niður opna claw og keyra smá áfram og loka claw og armur upp
}
drive()
gyroturn(90)
drive()
skila glasi
upp með arm
gyroturn(120)
drive()
linefollow()
```

