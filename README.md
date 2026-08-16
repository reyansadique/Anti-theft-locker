🔐 Anti-Theft Locker using Arduino Uno

An Anti-Theft Locker System built using an Arduino Uno to provide secure access to a locker using a password-based keypad system.

The system uses a 4×4 matrix keypad for password entry, an LCD display for user interaction, and a servo motor to control the locker mechanism. LEDs and a buzzer provide visual and audio indications for authorized and unauthorized access.

📌 Project Overview

The Anti-Theft Locker is designed to provide a simple and low-cost electronic security solution.

The user enters a password through the keypad. The Arduino Uno verifies the entered password and controls the servo motor accordingly.

Correct password → Locker unlocks

Incorrect password → Access is denied and an alert is generated

✨ Features

🔐 Password-based locker security

⌨️ 4×4 matrix keypad

📺 16×2 LCD display

⚙️ Servo motor-controlled locking mechanism

🚨 Buzzer alarm for incorrect access

🟢 Green LED for authorized access

🔴 Red LED for unauthorized access

🤖 Arduino Uno based control system

🛠️ Components Used

Component

Quantity

Arduino Uno

1

4×4 Matrix Keypad

1

16×2 LCD Display

1

Servo Motor

1

Buzzer

1

Green LED

1

Red LED

1

Resistors

2

Jumper Wires

As required

⚙️ Working Principle

             User
               ↓
        4×4 Keypad
               ↓
         Password Input
               ↓
          Arduino Uno
               ↓
       Password Verification
          ↙           ↘
     Correct          Incorrect
        ↓                ↓
   Servo Unlock       Access Denied
        ↓                ↓
   Green LED          Red LED
        ↓                ↓
   Locker Opens      Buzzer Alert
        ↓
   LCD Displays Status

🔹 Step-by-Step Operation

The system starts and initializes the LCD, keypad, servo motor, LEDs, and buzzer.

The LCD prompts the user to enter the password.

The user enters the password using the 4×4 keypad.

The Arduino Uno compares the entered password with the stored password.

If the password is correct:

The green LED turns ON.

The servo motor moves to the unlock position.

The LCD displays an access/unlock message.

If the password is incorrect:

The red LED turns ON.

The buzzer provides an alert.

The locker remains locked.

The LCD displays an access-denied message.

🔌 Main Hardware Connections

The project consists of the following major interfaces:

Module

Connected To

4×4 Keypad

Arduino Uno digital pins

Servo Motor

Arduino Uno digital pin

16×2 LCD

Arduino Uno

Buzzer

Arduino Uno digital pin

Green LED

Arduino Uno digital pin through resistor

Red LED

Arduino Uno digital pin through resistor

Pin numbers can be modified according to the Arduino code and circuit configuration.

💻 Technologies Used

Microcontroller: Arduino Uno

Programming Language: C/C++

Simulation: Wokwi

Development: Arduino IDE / Wokwi

📂 Project Structure

Anti-theft-locker/
│
├── P2 - Embd Syst - s1.png
├── P2 - Embd Syst - s2.png
└── README.md

🧪 Simulation

The project circuit can be simulated using Wokwi.

The simulation contains:

Arduino Uno

4×4 Keypad

Servo Motor

16×2 LCD

Buzzer

Red LED

Green LED
