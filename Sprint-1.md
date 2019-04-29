### Building Phase
This phase includes building of a bot which is operated by 4 dc motors which connect 4 wheels . A chasis is built which will hold the wheels and all the components .
The sprint 1 assembly is complete.

### Subsystem Name - Movement

### Fabrication Plan
PART|DIMENSION|FABRICATION PLAN
-|-|-
Foam sheet|12*9| Cutting and joining
nuts and bolts|2M*20|joining motors and other components

###   INTERACTION ASPECT DETAILS
### 1. 4 motor clamps motors are fixed at the 4 corners of the bot to provide support for the dc motor.
### 2. 4 dc motors are put at 4 clamp and wheels are put in the dc motors to make the bot movable.
 
 


### Program
void setup()
{
  
  Serial.begin(9600);

  pinMode(13,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(10,OUTPUT);
 
  pinMode(9,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(6,OUTPUT);

}

void loop() {

  char data;

  data=Serial.read();
  
if((data=='0') )

  {
    digitalWrite(13,HIGH);

    digitalWrite(12,LOW);

    digitalWrite(11,LOW);

    digitalWrite(10,HIGH);

    digitalWrite(9,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(7,LOW);

    digitalWrite(6,HIGH);
    
  }
  if((data=='1') )

  {

    digitalWrite(13,LOW);

    digitalWrite(12,HIGH);

    digitalWrite(11,HIGH);

    digitalWrite(10,LOW);

    digitalWrite(9,HIGH);

    digitalWrite(8,LOW);

    digitalWrite(7,HIGH);

    digitalWrite(6,LOW);

  }
  
   if((data=='2') )

  {

    digitalWrite(13,LOW);

    digitalWrite(12,LOW);

    digitalWrite(11,LOW);

    digitalWrite(10,HIGH);

    digitalWrite(9,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(7,LOW);

    digitalWrite(6,LOW);

  }

   if((data=='3') )

  {

    digitalWrite(13,HIGH);

    digitalWrite(12,LOW);

    digitalWrite(11,LOW);

    digitalWrite(10,LOW);

    digitalWrite(9,LOW);

    digitalWrite(8,LOW);

    digitalWrite(7,LOW);

    digitalWrite(6,HIGH);

  }

   if((data=='4') )

  {

    digitalWrite(13,LOW);

    digitalWrite(12,HIGH); 
  
    digitalWrite(11,HIGH);

    digitalWrite(10,LOW);

    digitalWrite(9,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(6,LOW);

  }

   if((data=='5') )

  {

    digitalWrite(13,LOW);

    digitalWrite(12,HIGH);

    digitalWrite(11,LOW);

    digitalWrite(10,LOW);

    digitalWrite(9,LOW);

    digitalWrite(8,LOW);

    digitalWrite(7,LOW);

    digitalWrite(6,LOW);

  }

   if((data=='6') )

  {

    digitalWrite(13,LOW);

    digitalWrite(12,LOW);

    digitalWrite(11,LOW);

    digitalWrite(10,LOW);

    digitalWrite(9,LOW);

    digitalWrite(8,LOW);

    digitalWrite(7,LOW);

    digitalWrite(6,LOW);

  }

}

  

###  Built sub system photo

###  IMG 1

![Screenshot (14)](https://user-images.githubusercontent.com/46211619/56601924-f6107500-6619-11e9-8535-6e56f5f1e8a3.png)

###  IMG 2

![Screenshot (15)](https://user-images.githubusercontent.com/46211619/56601927-f6a90b80-6619-11e9-8740-fdb4343cdadd.png)

###  Circuit diagram of bot 
![circuit25](https://user-images.githubusercontent.com/46972111/56877455-db039200-6a6b-11e9-9f02-d5bb20506219.PNG)
