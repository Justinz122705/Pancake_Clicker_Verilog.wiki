The game logic is not terribly complex due to its linear nature. You start in the START state until enter is pressed. Once this occurs the game begins where you have 6 minutes to get 10,000 pancakes. The game continues until either condition is met. In the first game state you collect a single pancake when clicking it. You can buy the first upgrade once you have 10 pancakes and it will subtract the cost from your total pancakes. With this upgrade you get 2 pancakes per click. With the second upgrade you still get two pancakes per click but now every second you will automatically get one additional pancake. The second is based off of the internal CLOCK_50 of the FPGA with the module tucker_ticker.v. The upgrades continue according to the upgrade list displayed on the game screen. 

<img width="437" height="433" alt="upgrade_list_image" src="https://github.com/user-attachments/assets/0e6e8028-5d3c-4528-87c8-0108823d36de" />

Once all upgrades are bought there are no more purchases available and you simply go until the 6 minutes is up or you collect 10,000 pancakes. The first linked video shows sample gameplay at the start with clicking the pancake and buying an upgrade. The second video demonstrates that you cannot buy upgrades unless you have enough pancakes.

https://www.youtube.com/shorts/7vhdsqB6ihA

https://www.youtube.com/shorts/BRWldKNuqiU