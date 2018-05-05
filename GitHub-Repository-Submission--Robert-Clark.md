##### Robert Clark  
##### ICEN 150  
##### Professor Cortesi  
##### GitHub Repository Submission  

The goal of this project was to create a circuit and a code that mimicked the popular childhood game, Simon Says. This goal was accomplished by the end of this project through the construction of a circuit and code that work together to produce a Simon Says game. The final design of the circuit, which is shown in the first three photos below, utilizes: an Arduino micro-controller circuit board, three one-thousand Ohm resistors, three ten-thousand Ohm resistors, three push buttons, a piezo buzzer and three different color LEDs. Throughout the design process of the circuit and the code, I modeled the circuit and code using the simulation tools found on Tinkercad.com until the desired output was reached. I then modeled the circuit using the schematic tools on Fritzing.org. After modeling the circuit in Fritzing.org, I was then able to obtain the list of parts needed for the circuit to be constructed, which is displayed in the fourth picture below. 

In order to build the circuit, I connected one of the terminals of each push button to the five Volt port on the Arduino and then connected a ten-thousand Ohm resistor to one of the terminals on the other side of each push button. Next I connected each ten-thousand Ohm resistor to one of the ground ports on the Arduino. After that I connected the other terminal on the side of the ten-thousand Ohm resistor of the push buttons, to the 13th-11th digital input ports on the Arduino circuit board, for each push button respectively. These steps allow for the push buttons to be powered, grounded and for their inputs to be read by the Arduino. After setting up the push buttons, I then set up the LEDs by connecting all of the cathodes of the LEDs to the Arduino's ground port. I then connected each anode of the LEDs to a one-thousand Ohm resistor. Next, I connected each one-thousand Ohm resistor to 10th-8th digital input ports on the Arduino circuit board, respectively. These steps allow for each LED to be grounded, powered and controlled by the Arduino board. Finally, I set up the buzzer by connecting the cathode of the buzzer to one of the Arduino's ground ports. I then connected the anode of the buzzer to the 7th digital input port on the Arduino. This step allows for the buzzer to be grounded and controlled by the Arduino. 

The circuit works by receiving power and electric signals from the Arduino circuit board. When the circuit is powered and the code is uploaded to the Arduino board, the Simon Says game will immediately begin. The code and the circuit work together by generating a series of light sequences and sounds that indicate certain aspects about the game to the user. At the start of the game and each level, the code tells the Arduino board to power each LED for one second and then shut off the LEDs for one second, three times. The code will then generate a random number from one to three which will light up one of the three LEDs and play an unique sound. The three LEDs are assigned the numbers one, two and three respectively from left to right. When the number is generated the Arduino will power the corresponding LED and power the buzzer to play a unique sound that corresponds with the LED. This process produces the light sequence for the user to repeat.  


There are 20 levels in Simon Says and the user has three lives. If the user inputs the correct light sequence, the program increments the level by one and the next level begins. However, if the program detects that the user inputted an incorrect element, the program will immediately stop the user and display a series of LEDs indicating to the user that they inputted the wrong sequence. At the same time, the amount of lives the user has is decremented by one. If the user expends all three lives before the end of the game, the program will display a district series of LEDs indicating to the user that they have no more lives and that the game is over. The game will then reset to level one and restore the user's three lives by resetting the value of lives to three. The game becomes increasingly more difficult as the game progresses since the number of elements in the sequence corresponds with the level the user is on. In addition, the time in which the LEDs are blinked for is reduced by 25 milliseconds per level. If the user beats all 20 levels the user is then rewarded. Upon reaching level 21 the program will then tell the Arduino board to power the buzzer to play the Star Wars theme song, five times. After playing the song fives times, the program then resets the game by setting the level to one and the user lives to three.


Overall, the the goal of this project was to design a circuit and a code that work together to create a Simon Says game. This goal was eventually met at the end of the project through the construction of a code and a circuit that when implemented together, will output a Simon Says game. Throughout the design process of this project, numerous simulation tools such as Tinkercad.com and Fritzing.org were used to model the circuit and code to see how they worked together. Tinkercad.com was used to create and simulate the circuit and code in a live environment, where Fritzing.org was used to create the parts list and schematic of the circuit. Until the desired output was produced, the simulation tools were used to design and model the circuit. Finally, once a Simon Says game was created a physical design of the circuit was created using the schematic and model created throughout the design process. Therefore, by the end of this project I was successfully able to construct a circuit and code that mimicked the popular childhood game, Simon Says. 

***

![final tinker cad circuit model](https://user-images.githubusercontent.com/37048093/39664074-dc303ee8-504b-11e8-89e0-0bad743b3aa1.PNG)


                      (Final design of circuit modeled using Tinkercad.com)
                                 

![circuit schematic](https://user-images.githubusercontent.com/37048093/39664114-74ee3752-504c-11e8-91fc-5f7343ee37af.PNG)


                      (Final schematic of circuit modeled using Fritzing.org)


![fritzing circuit model](https://user-images.githubusercontent.com/37048093/39664125-b0b6b980-504c-11e8-8069-a1c212ad83ca.PNG)


                      (Final design of circuit modeled using Fritzing.org)


![parts list](https://user-images.githubusercontent.com/37048093/39664121-90362d12-504c-11e8-86c0-a534a8306e02.PNG)


                      (Parts list generated by Fritzing.org and Aisler.net)

   