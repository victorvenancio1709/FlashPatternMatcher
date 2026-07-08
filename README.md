# FlashPatternMatcher
This is a verilog project that develops a fast-paced memory and reflex game where players must recall and replicate a series of randomly generated 10-bit LED patterns before a clock runs out.

Overview
The system flashes a pattern on the LEDs for a brief memorization phase, then goes dark. The player uses the 10 slide switches to recreate the pattern and presses a submit button. Correct answers immediately trigger the next pattern, allowing the player to complete as many rounds as possible within the total game time. The game tests short-term memory and precision under the pressure of a global countdown.

Core Features and Requirements Coverage:

Multi-User Authentication The game will support multiple users through a login system using the switches for a User ID and PIN. Each player will have an individualized profile to track their personal high scores.
Player Score Tracking The score is dynamically calculated based on the total number of patterns successfully matched before the global timer expires. The current score and the user's all-time high score will be displayed continuously on the 7-segment HEX displays.
LFSR-Based Random Generation A Linear Feedback Shift Register (LFSR) will generate a new pseudo-random 10-bit pattern at the start of every round. This pattern is displayed on the LEDs and stored in a register as the target answer.
Reconfigurable Timers & Switch Protection Timers will control the flow of the game and protect the hardware from excessive wear:
Global Game Timer: A master countdown timer (e.g., 60 seconds) for the entire session.
Memorization Timer: Controls how long the target LED pattern is visible before going dark.
Input Cooldown/Penalty Timer (Hardware Protection): To prevent frantic, damaging switch flipping, the game features a 2-second logical lockout. If a user submits an incorrect pattern, the board locks all inputs and flashes an error signal for 2 seconds. This penalty eats into their global game time, heavily encouraging deliberate, careful switch inputs rather than blind guessing.
Three Difficulty Levels The difficulty levels are reconfigured by adjusting the Global Game Timer and the Memorization Timer, forcing the player to process information faster:
Level 1 (Easy): 60-second Total Game Timer. 3 seconds to memorize the pattern per round.
Level 2 (Medium): 45-second Total Game Timer. 2 seconds to memorize the pattern per round.
Level 3 (Hard): 30-second Total Game Timer. 1 second to memorize the pattern per round.
Game Logic Summary: Upon login, the global countdown begins. The state machine transitions to the MEMORIZE state, using the LFSR to generate and display a pattern. After the memorization timer triggers, the system enters the INPUT state. The player adjusts the switches and presses submit. If switches == target_pattern, the score increments, and the state machine immediately loops back to MEMORIZE for a new pattern. If incorrect, the system enters a PENALTY state, ignoring inputs for a few seconds before allowing another attempt. The game ends and returns to the menu when the global timer reaches zero.

My Contributions
Implemented the sand accumulation algorithm used for alarm generation.

Verified the application's behavior through functional testing and debugging.

Authored the technical documentation and user manual for the project

Collaborated with a multidisciplinary engineering team on a BP-sponsored senior capstone project.

Technologies

Python Streamlit NumPy Pandas Scikit-Learn Jupyter Notebook
