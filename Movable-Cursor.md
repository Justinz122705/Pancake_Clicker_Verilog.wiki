The cursor is the small white square that can be moved around the screen with the arrow keys and can interact with the pancake and upgrade squares. The below video shows us using the cursor to play the game.

https://www.youtube.com/shorts/7vhdsqB6ihA

The cursor was achieved by modifying the vga_driver_memory.v file given by Dr. Jamieson. With the help of Anthropic's Claude AI (https://claude.ai) we modified the code with logic such that the keyboard key would correspond to changing the pixels that the cursor was in. We use a signal called in_cursor to tell the VGA where the cursor is on the screen. There is collision logic to tell if the cursor is over the upgrade and pancake squares. If the cursor is over one of these squares if you hit the enter key the action will be performed. 



