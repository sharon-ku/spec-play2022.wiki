
I had a dream last night of the game in a near-finished state:

A 3D world where the user from a first-person perspective approaches people in a room and talk to them in emoji. The people are bubble-headed emoji-faced characters. There was no conversation history on the side, though these characters are very animated with their movement and "facial" (emoji) expressions. The first-person POV is from within the helmet, so maybe we get a fish-eye perspective too (if not too complicated---probably too complicated to do). 

![CCF_000202](https://user-images.githubusercontent.com/71299609/172938949-4f1f474a-88e9-4a28-a42b-341151ba4aa3.jpg)


So... what does this mean for my game? 
Should I turn it into a Unity game? 
I will ditch the conversation history section, to extend the ability to talk to numerous people.
People will be walking around, or taking their turn to talk to the character (maybe the character is a teacher?).


I also couldn't get [Tangled's song](https://www.youtube.com/watch?v=zi5Z6rNU9Hw&ab_channel=DisneyMusicVEVO
) out of my head, thus the title of this post.


# Coding Priorities

- Add a "Send" button
- Clear message once sent the message
- Generate random response message

# 1hr Later, How It's Looking
![image](https://user-images.githubusercontent.com/71299609/172932928-1bf61e54-6bad-41ec-bdbc-16532657c8df.png)

What I've done:
- Added the Send button
- Displayed random NPC emoji reaction after each sent message

What's next:
- Add a speech bubble to accompany the NPC reaction
- Add a body to the person

Thoughts:
- Maybe I should use a canvas to display the people? But then... I don't feel like it because it's more troublesome to adapt it to mobile devices, ugh. p5 is especially slow on mobile devices and I haven't found an ingenious way to make it easily scalable.

5 Minutes of Goooogling Later:
- Consider using this?
- https://pixijs.com/

Hmm, can use this for sounds?
- https://github.com/goldfire/howler.js

---

# I'm Getting Carried Away.

---

# What I Should Really Be Focusing On

Generating NPC emoji-responses

For the NPC facial expressions, I have currently divided them into 2 arrays: positive-emojis and negative-emojis. Since these only contain facial expressions, should I have a bigger array called "other-emojis," home to all the non-facial-expression emojis? Hmm, that sounds like a good plan. Then the response can contain a mix of facial expressions pertaining to the positive or negative categories, mixed in with some "other-emoji"s here and there for added randomness.

How long should the responses be? 1-5 emojis seem like a good length. Any longer than that, and it might be an overwhelming concoction of emojis.

Alrighty, so the plan is:
- Create "other-emojis" array
- After each message sent, randomly pick whether the NPC will respond positively or negatively.
- If positive: generate positive facial expression + positive response (combination of emojis from "positive-emojis" and "other-emojis" arrays --> total of 1-5 emojis).
- If negative: get the negative counterpart.

# Done Coding for Today (5:24 PM)
![image](https://user-images.githubusercontent.com/71299609/172948196-ae50d710-e8d4-406c-b66e-c69dc7c2d24a.png)

Hoho! The NPC knows how to speak now. I've decreased the message string length to 4 emojis max because even 5 led to some weird messages that required too much brainpower to piece together. 

# What's Next

I feel good stopping here for today because it finally feels like I've reached the midpoint of this project. I've reached the point where I can test the keyboard, see how people feel about the NPC's responses, and see how they feel about the affordances.

- Test how people feel about this prototype
- Add style and flair
- Add more characters
- Bring life to the characters (body, animation)
- Add a background image so there's more context
- Mobile friendliness?
