# Workshop 6
## Problem Solution
The objective given in this workshop was the implementation of a 2-layer controller in a master-slave configuration that uses the I2C communication protocol. Where the slave periodically sends temperature data, to the master, who triggers a led actuator if the temperate is above a specific value.

The diagram that represents the gereal process of the system is exposed as follow:
### Activity diagram
<img src="https://user-images.githubusercontent.com/32415893/236652968-c9c5a171-e3cd-4348-a8cd-b2dd820e0c96.svg">

To begin the solution, the temperature sensor (TMP36) needs to be connected to the slave microcontroller, and the programming should be done to enable the sensor to read the temperature periodically. Then, the temperature data will be sent to the master microcontroller using the I2C communication protocol. The process that takes place is shown:

### Slave code:
```c
#include <Wire.h>

int sensorPin = A0;  // Input pin for the sensor
int digitalValue = 0;// Variable to store sensor value

void setup() {
  Serial.begin(9600);
  Wire.begin(2);
}

void loop() {
  digitalValue = analogRead(sensorPin);// Read sensor value
  Serial.print("digital value = ");
  Serial.println(digitalValue);
  Wire.beginTransmission(1);// Transmit to Master
  Wire.write(digitalValue); // Tramsmits value
  Wire.endTransmission();    // Stop transmitting
  delay(1000);
}
```

We start the code by including the library necessary to make the I2C connection known as `wire`, then we create two variables, one stores the pin that the sensor is connected to and the other is a variable to save the value sent by the sensor.

We start the serial connection to check the values are being received by the Arduino and begin the I2C connection by assigning the channel 2 for this Arduino.

The first line in the loop reads the value from the given pin, in this case the one connected to the sensor, and it's saved on the variable we created earlier, next the value is displayed on the console to verify it is being received.

Then the write transmission is started pointed to channel 1 which in this case refers to the master, the value is written and the transmission is stopped. This is done every second.
___

Next, we need to program the master microcontroller to receive the temperature data from the slave and activate an LED actuator if the temperature is above an specific value. The process is shown next:

### Master Code:
```c
#include <Wire.h> 

int LED = 13;
int ReceivedDgitalValue = 0;
void setup() {
  Serial.begin(9600);
  pinMode (LED, OUTPUT);
  Wire.begin(1);//Sets device as master and starts the I2C Bus
  Wire.onReceive(receiveEvent);
}

void receiveEvent(int bytes) {
  ReceivedDgitalValue = Wire.read(); // read one character from the I2C
}

void loop() {
  Serial.print("digital value = ");
  Serial.println(ReceivedDgitalValue);
  if (ReceivedDgitalValue >= 166) {
    digitalWrite(LED, HIGH);
  }else{
    digitalWrite(LED, LOW);
  }
}
```

We start the code by including the library necessary to make the I2C connection known as `wire`, then we create two variables one for the LED we will use if the temperature is above the given threshold and the other to receive the sensor value given by the slave.

First we begin the serial connection to make sure the value we get from the slave it's the same it has saved by printing it, we set the pin where the LED is as an output since that's what is going to be used for, give the master the channel 1 and set it to run `receiveEvent` whenever a transmission is sent on that channel.

The `receiveEvent` function simply reads and saves the value that the slave sends into the variable we created earlier.

In the loop we start by printing the value we have saved in the `ReceivedDgitalValue` variable and after doing so we check if it is greater or equal than 166 which is the value equivalent to 31°c, if this is true the LED lights on, otherwise it is set to off

## Arduino test and real hardware setup

Finally, to carry out the physical assembly, a simulation was designed using the Tinkercad tool to ensure that everything would function correctly before making any physical connections. Once this task was completed, the physical connection of both Arduinos was performed. Two laptops equipped with the "Arduino IDE" software were used, along with the provided code. It was ensured that the temperature sensor (TMP36) operated properly, followed by the configuration of the Wi-Fi module (ESP8266). Finally, the connection to the Thingspeak platform was established, which would display the corresponding alerts based on the specified temperature threshold. The entire process is documented in the following video.

[![Video Workship 6](https://img.youtube.com/vi/XWXzCgKC-dE/0.jpg)](https://www.youtube.com/watch?v=XWXzCgKC-dE)

## References

Arduino with ThinkSpeak | Monitoring IoT data over ThingSpeak | ThingSpeak with esp8266 | 2022. (n.d.). Www.youtube.com. Retrieved May 7, 2023, from https://www.youtube.com/watch?v=764bRMvGZR4

Instructables. (2009, November 15). I2C Between Arduinos. Instructables; Instructables. https://www.instructables.com/I2C-between-Arduinos/

Arduino. (2019). Arduino Reference. Arduino.cc. https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/