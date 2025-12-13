### Keyboard

The keyboard used in this project was a PS2 keyboard. To use the keyboard, we implemented an FSM in the module called keyboard.v. 

<img width="393" height="465" alt="image" src="https://github.com/user-attachments/assets/1672e6ab-fbf1-4390-939a-b4d57b18b0e3" />

This FSM is explained and implemented in VHDL in a YouTube video by LBEBooks titled "Lesson 110 - Example 75: PS2 Keyboard Interface"(https://www.youtube.com/watch?v=EtJBqvk1ZZw). After a couple of struggles with implementing it successfully, this module works where you press down a key, and it sends its unique code through the PS2 protocol and the module will send a value if the key it is looking for is pressed. The given module looks for the up, down, left, right, and enter key. This module was then instantiated in the top module and was then the output signals were put through the click_confirmer module. This ensured that if the key was pressed down for a while the signal would not stay high. So the module only makes the signal high the moment that the key is released. There is an error that must be mentioned if you hold down a key and then hold the enter key you can bypass the need to release the key. Below is a link showing this flaw.

https://www.youtube.com/shorts/AqVMGYFWfvo
