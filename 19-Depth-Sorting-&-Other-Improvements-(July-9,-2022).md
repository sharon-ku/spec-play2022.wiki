# Many Braincells Lost Later

FIGURED OUT DEPTH SORTING USING PIXI! 

The process was so complicated. I had to put the NPCs into a Pixi Container. Then I had to put the containers into the app stage. From there, I used the sorting function to sort which child inside the app stage has the lowest/highest y position. Once the app stage content is reordered, I set the z-index of each NPC based on the order in the array.

![image](https://user-images.githubusercontent.com/71299609/178118007-66462b9d-3b40-4de0-bea1-5ccc315cd8af.png)

---

# 5:32 PM

Same day, advancing ahead!

I FINALLY figured out how to round the speech bubbles. Lots of figuring-out is getting done today. One would assume that rounding a rectangle would be easy to do in Pixi, but the shape drawing functions don't have a way to dynamically update the corner radius after defining a rectangle. So I had to do some backwards tricks where I set a default width, height, and corner radius, then later adjust the width and height without touching the radius. Basically... the radius is stuck at its initial state and cannot be changed late.

Here's how it looks:

![image](https://user-images.githubusercontent.com/71299609/178123437-36541718-a524-4718-add8-0e8c4b358071.png)


I'll make it look more like a speech bubble later.

---

# SFX to the Rescue

I also brought in some SFX that enhances the clicking experience tenfold. I feel hyper satisfied after pressing the buttons.