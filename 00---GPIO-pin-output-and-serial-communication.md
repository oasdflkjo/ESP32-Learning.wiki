1. Install USB driver

    [https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

    ![Untitled](images/00/1.png)

2. Install Arduino IDE

    [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

1. Go to preferences and add this line to "Additional Boards Manager URLs".
[https://dl.espressif.com/dl/package_esp32_index.json](https://dl.espressif.com/dl/package_esp32_index.json)

1. Then select ESP32 Dev Module as a Board.    
    
    
 

    ![Untitled](images/00/3.png)



    

1. Wiring and coding

    ![Untitled](images/00/4.png)

```c
/*
    Creator: oasdflkjo
    Date: 27.11.2021
*/

const int ledPin = 2;

void setup()
{
    pinMode(ledPin, OUTPUT);
    Serial.begin(115200);
}

void loop()
{
    digitalWrite(ledPin, HIGH);
    Serial.print("Hello ");
    delay(1000);
    digitalWrite(ledPin, LOW);
    Serial.print("world!\n");
    delay(1000);
}
```

- Led from G2 to GND trough 200Ω resistor. 

- *Resistor size calculation how?*


6. Writing sketch to the ESP32

    Writing a program to the chip is tedious with the method that is described in a few guides. They say that you must press the boot button as long as the writing process takes.

    I found an alternative solution for this.

    [https://randomnerdtutorials.com/solved-failed-to-connect-to-esp32-timed-out-waiting-for-packet-header/](https://randomnerdtutorials.com/solved-failed-to-connect-to-esp32-timed-out-waiting-for-packet-header/)

    ![Untitled](images/00/5.png)

    Add a 10μF electrolytic capacitor between EN and ground. This will "automate" button pressing while writing sketches to the board.

1. Write the program

    ![Untitled](images/00/write.png)
    

1. Open serial monitor
    ![Untitled](images/00/7.png)
    
- Baud rate needs to be changed to whatever we chose in the code. 

- 115200 in this case

    ![Untitled](images/00/8.png)