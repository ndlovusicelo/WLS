Water Level Detection System (WLDS)
Overview
This project models a water-level monitoring system for a tank. It detects three water states — Full, Half, and Empty — and combines this with a load-shedding input to produce visual and audio alerts.
The project is based on an engineering prototype designed to give clear warnings using LEDs and a buzzer.
Operating Logic
Water Level	Load Shedding	LED Output	Buzzer Output
Full	No	Green LED	Off
Full	Yes	Red LED	Off
Half	No	Green LED	Single beep
Half	Yes	Red LED	Single beep
Empty	No	Green LED	Continuous buzzer
Empty	Yes	Red LED	Continuous beeping
Technologies Used
Embedded C logic
Circuit/system design
Sensor integration concept
LTspice simulation concept
Repository Structure
```text
src/
  wlds.c          Main WLDS logic simulation in C
  wlds.h          Header file for WLDS states and functions
  main.c          Example program that tests all six scenarios
```
How to Compile
Using GCC:
```bash
gcc src/main.c src/wlds.c -o wlds_demo
./wlds_demo
```
What I Learned
How to convert real-world conditions into system states
How to design control logic for LEDs and buzzer alerts
How to test multiple operating cases systematically
How embedded systems combine hardware inputs with software decisions
