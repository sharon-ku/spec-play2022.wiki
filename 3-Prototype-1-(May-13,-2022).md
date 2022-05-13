# First Prototype Goals (May 13, 2022)

I wanted to create a simple emoji keyboard interface using HTML, CSS, JS, jQuery.

When clicking on an emoji, it would appear in a bubble. The appearance will look a lot like the texting keyboards we are accustomed to.

# Coding Troubles (May 13, 2022)

Ugh, you would think that using ".split" would nicely handle splitting up a string of emojis for you. 

But I stumbled across a very annoying issue where some emojis like this one 👩‍👧‍👦 decide instead to split into 3 characters.

What was supposed to be a 40 min quick prototype ended up being 55 minutes of figuring out how to split an emoji string into separate characters.

The solution turned out being that I need a library called Grapheme Splitter that handles this exact problem for me: https://github.com/orling/grapheme-splitter


Here were all the other sources I've consulted as well:
* https://stackoverflow.com/questions/54369513/how-to-count-the-correct-length-of-a-string-with-emojis-in-javascript

* https://stackoverflow.com/questions/24531751/how-can-i-split-a-string-containing-emoji-into-an-array

* https://thekevinscott.com/emojis-in-javascript/

# Progress (May 13, 2022)

After finally getting the emoji splitting to work, I ended up with this non-functional keyboard (it's just a static grid with the emojis I placed inside it):

![image](https://user-images.githubusercontent.com/71299609/168385523-ec318f84-f21a-4aeb-95a1-5d14a703a6ce.png)

Added input field that stores the clicked emojis. Once player clicks on emoji, the emoji is removed from the keyboard:

![image](https://user-images.githubusercontent.com/71299609/168388888-f9043fd2-8a0f-41b2-873b-94de971425d9.png)





