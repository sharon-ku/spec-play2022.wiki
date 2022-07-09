# Many Braincells Lost Later

FIGURED OUT DEPTH SORTING USING PIXI! 

The process was so complicated. I had to put the NPCs into a Pixi Container. Then I had to put the containers into the app stage. From there, I used the sorting function to sort which child inside the app stage has the lowest/highest y position. Once the app stage content is reordered, I set the z-index of each NPC based on the order in the array.

![image](https://user-images.githubusercontent.com/71299609/178118007-66462b9d-3b40-4de0-bea1-5ccc315cd8af.png)
