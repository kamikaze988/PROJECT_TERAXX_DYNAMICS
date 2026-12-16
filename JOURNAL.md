<img width="1600" height="1200" alt="1000006939" src="https://github.com/user-attachments/assets/4775ee7f-b5fd-4e11-95e7-9b3744b90665" />
<img width="1536" height="1152" alt="1000007523" src="https://github.com/user-attachments/assets/3af703dc-6eed-4f0c-8919-4e6f26705504" />
TITLE: PROJECT_TERAXX_DYNAMICS (THE X-CORE VERSION)
AUTHOR: KAMIKAZE
Description: TERAXX X-CORE is a scratch-built  RC car that uses custom ESP32 to process c++ logic and signals. this firmware  bridges the gap between hobbyist vehicle and autonomous robotics.

progress: 70%.  
stil need parts like a 45-50 cm differential drivetrain for the double rear wishbone suspension.25T motor with a 2s battery and a 180 servo then some halo led light. I've been working on it since September first but I'll give you guys the update from October.
created at: 2026-10-16th

October 12th - 4 hours

· Goal: Test the new ESP32 on the PVC chassis.
· The Setback: The ESP32 board fried during testing. I am also currently missing the rear differential drivetrain, the drive motor, and a 2S high-drain LiPo battery to actually put power to the wheels.
· Next Steps: I need to source these components to complete the physical build and test the PID auto-leveling firmware. I am applying for this grant to fund these specific missing parts

October 14th - 3 Hours

· Goal: Upgrade from the flexing plastic chassis to a PVC pipe chassis.
· What I did: Built a new PVC pipe and mounted all the components.
<img width="3048" height="4064" alt="1000881060" src="https://github.com/user-attachments/assets/67928632-523b-405d-8d73-7842ece48f39" />
<img width="3048" height="4064" alt="1000881061" src="https://github.com/user-attachments/assets/4337efbd-d96b-49ec-b187-02451012fab0" />
· Challenges: the steering linkages were binding. 
fix: I recalibrated the steering linkages and the bellcrank system. I also add Ackerman steering for better and smoother conering in turns

October 15th - 4 Hours

· Goal: Integrate Auto-Leveling.
· What I did: Added the accelerometer read to the MPU6050 code. Wrote a PD control loop to nudge the throttle when the car is nose-up.
· Challenges: The manual joystick and the auto-level were fighting each other. I fixed it by snapping the Air adjust to zero when the stick is centered. but it was resolved only on the software part, I'll still need to test it on the ramps with the PS4 gamepad. 
