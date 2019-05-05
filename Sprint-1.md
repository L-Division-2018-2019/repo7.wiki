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
 1. 4 motor clamps are fixed at the 4 corners of the bot to provide support for the dc motor.
 2. 4 dc motors are attached to 4 clamps and wheels are put in the dc motors to make the bot movable.
 
 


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

  

###  Built Model:

![7b35eb7b-0781-49d0-8a72-49f8e4880c35](https://user-images.githubusercontent.com/46972111/57195547-9e56ff80-6f71-11e9-8757-4744c1e54e18.jpg)

                            Subsysytem 1:Movement