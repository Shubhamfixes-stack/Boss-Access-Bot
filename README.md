🎙️ Boss Access Voice Bot & Calculator

An interactive, voice-enabled Python security bot that checks for "Boss" access using a custom password, and doubles as a voice-guided calculator for other numbers!

Built using Python's Text-to-Speech library (pyttsx3), this terminal-based application responds with audio feedback for every action.

🚀 Features

🔐 Boss Password Verification: Securely checks for the admin password (shubham11) to grant "Boss Access".

🗣️ Dynamic Voice Feedback: Uses pyttsx3 to speak directly to the user (welcoming the boss or roasting wrong attempts!).

🧮 Interactive Accumulator: If a non-password number is entered, the bot verbally acknowledges and adds it to a running total.

🛡️ Error Handling: Gracefully handles non-numeric inputs and prompts again after roasting.

🛠️ Tech Stack & Libraries

Language: Python 3.x

Libraries Used:

pyttsx3 (Offline Text-to-Speech synthesis)

time (For managing cool-down delays during wrong attempts)

💻 Setup and Installation

1. Clone the repository

git clone [https://github.com/Shubhamfixes-stack/boss-access-voice-bot.git](https://github.com/Shubhamfixes-stack/boss-access-voice-bot.git)
cd boss-access-voice-bot


2. Install Dependencies

You need to install the pyttsx3 library before running the script:

pip install pyttsx3


(Note: If you are on Linux, you might also need to install espeak using sudo apt-get install espeak)

3. Run the Bot!

python main.py


🎮 How It Works (Demo Flow)

The bot prompts you to enter either a password or a number.

If you enter shubham11:

Terminal: The password is correct, WELCOME BOSS

Voice: "Gud job welcome boss"

Result: Program exits.

If you enter a number (e.g., 45):

Terminal: Speaking added 45...

Voice: "added 45"

Result: Keeps running and adds 45 to the total.

If you enter anything else:

Terminal: The password is wrong, repeat again

Voice: "lol Wrong password repeat again, WHO ARE YOU???"

💡 Key Coding Concepts Covered

Infinite Loops (while True): To keep the program running until the correct password is provided.

String Handling (isdigit()): Separating passwords and strings from numeric calculation values.

Type Casting: Safely converting string inputs into integers for addition (int(val)).

External API/Library Wrapping: Configuring voices, speed rate (rate), and executing running loops with voice_bot.runAndWait().

✨ Created as part of my Python learning journey! Feel free to fork, star, or suggest improvements.
