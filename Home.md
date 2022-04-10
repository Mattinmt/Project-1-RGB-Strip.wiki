Welcome to the Project-1-RGB-Strip wiki!
I acquired my LED strip from Pololu and their code from GitHub.
I was unable to get the led_strip.c file to work on my LED Strip. Once I had acquired my .hex version of the code, I was successfully able to upload it to my Arduino. This is where my problems began as only a couple of the LED's on the strip turned on.  

However, I was easily able to upload the Arduino IDE code to my LED Strip. Within the Arduino code were three different examples for the LED Strip; Rainbow, Gradient, and Christmas.

YouTube Demo:   [https://youtu.be/5t5cW-K8bMQ](https://youtu.be/5t5cW-K8bMQ)

The LED Strip I acquired consisted of 30 LEDs each with an integrated driver. It is because of these Integrated Drivers that you are able to set the color and the brightness of each LED separately. 
![image](https://user-images.githubusercontent.com/98491651/162642845-d797da8b-f9e7-470a-8bfc-c2956574fe43.png)
These strips run off of 5 V. Because of this, you could technically run this strip right off of the Arduino itself. Since I was not sure if I was going to be Daisy-chaining the strips, I opted to purchase a 5 v wall adaptor for my system.
![image](https://user-images.githubusercontent.com/98491651/162643043-73d37540-3013-4928-97ac-d003f828a05e.png)

In order for the LED strip to determine what color it will be, the Arduino will send out a burst of signals to the strip in a Morse Code type pattern. Once the desired Color and Brightness have have been selected and sent to the LED strip, and reset period of 50 micro seconds will take place before the Arduino can set the color and brightness for the next LED on the strip.  
![image](https://user-images.githubusercontent.com/98491651/162643025-ad1cd3d6-6352-4c6d-9e08-d1ceb2a71be6.png)

