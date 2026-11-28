# 4-motor-direction-and-RPM-control_
code:

void setup() {
  pinMode(2,OUTPUT);
  pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(7,OUTPUT);

}

void loop() {
  analogWrite(3,255);
  analogWrite(5,255);
  digitalWrite(2,HIGH);
  digitalWrite(7,HIGH);
  digitalWrite(4,LOW);
  digitalWrite(6,LOW);

  delay(1000);

  analogWrite(3,255);
  analogWrite(5,255);
  digitalWrite(2,LOW);
  digitalWrite(7,LOW);
  digitalWrite(4,HIGH);
  digitalWrite(6,HIGH);

}
  delay(1000);

}
