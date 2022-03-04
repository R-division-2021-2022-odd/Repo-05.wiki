Welcome to the Repo-05 wiki!
##SERVO CODE

#include <Servo.h>
Servo s1;
void setup()
{
s1.attach(7);
}

void loop() 
{char data;
data = Serial.read();
if (data=='0')
{
s1.write(0);
}
else if (data=='30');
{
  s1.write(30);
}
else if (data=='45')
{
  s1.write(45);
}
else if (data=='90')
{
  s1.write(90);
}
else if (data=='135')
{
  s1.write(135);
}
else (data=='180')
{
  s1.write(180);
}
}