The counter and timer simply put is the seven segment display implemented on the VGA and on the DE1-SOC board. This is why in the pictures below they appear in the block number format instead of a font. 

<img width="313" height="88" alt="counter_image" src="https://github.com/user-attachments/assets/aa334cc2-46e4-4c27-b049-7deeb283ea78" />

<img width="177" height="78" alt="timer_image" src="https://github.com/user-attachments/assets/67f66f2d-1c79-4ad8-b854-1d8f61fa16df" />

To achieve this we passed the internal count signal and timer signal through a seven segment decoder to separate them into their respective digits. With each number we could then tell the VGA to color in the pixels accordingly. The modules vga_seven_segment.v and vga_timer.v achieve this. These modules were developed with the help of Claude (https://claude.ai). Below are videos demonstrating the timer counting down and the counter on the DE1-SOC and VGA.

https://www.youtube.com/shorts/jvTZPHPM9r8

https://www.youtube.com/shorts/dfOBAaZsoMs