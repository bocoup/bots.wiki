## Abstract
🍅bot (a.k.a Pombot) will help you to facilitate Pomodoro sessions in Slack.

## About
[Jess Klein](https://twitter.com/iamjessklein) gave a [presentation](https://docs.google.com/presentation/d/1Pm6NMn7t5EFXehhvCnx92VdU32erw_8igGhn61mbZO4/edit?usp=sharing) at Grunch about open pair designing practices - including Pomodoro ("pom" for short). [The Pomodoro technique](http://pomodorotechnique.com/) is a time management practice where you do short, time-boxed sprints of work with small breaks in between. Jess and the design team hacked the practice to collaboratively time themselves, aka "do a pom" and then use a follow up pom for critique in combination with Screenhero. After describing how the Bocoup design team uses pom with Slack, [Jenn Schiffer](https://twitter.com/jennschiffer) thought that a lot of the manual tasks that they were doing could be streamlined and automated with a bot. And so, 🍅bot was born.

## Use Case
Jess, Pam, Isaac and Bmac are working on a project together. They want to design a handful of quick sketches and brainstorms independently and give each other feedback. This method helps them to work iteratively. 

## Typical User Flow
* Jess, Pam, Isaac and Bmac join the #poms channel on Slack.
* Jess types "pombot iwill wireframe the navigation flow" and clicks Enter
* 🍅bot messages the channel "Jess will wireframe the navigation flow. We are just waiting for someone to start the pom. If that's you, type "pombot start" to begin" 
* Isaac types "pombot iwill mockup the visual language studies"and clicks Enter
* 🍅bot messages the channel "Isaac will mockup the visual language studies. We are just waiting for someone to start the pom. If that's you, type "pombot start" to begin" 
* Pam types "pombot iwill brainstorm the info architecture" and clicks Enter
* 🍅bot messages the channel "Pam will brainstorm the info architecture. We are just waiting for someone to start the pom. If that's you, type "pombot start" to begin" 
* Bmac does nothing (for this round... he just wants to hang in the channel)
* Jess types "pombot start" 
* 🍅bot messages the channel "Pom started! 🍅 You have 25 minutes, happy pomming!" 
* Jess, Pam and Isaac go back to their work. 
* At 20 minutes in 🍅bot messages @here on the channel "⏰ you have 5 minutes left in the pom." 
* At 25 minutes in 🍅bot messages @here on the channel "🍅⏳ Times up! The pom is over. Take a 5 minute break!⌚️"
* After 5 minutes in 🍅bot messages @here on the channel "Ready for another pom? Type: "i'm ready" if you are pomming."
* Bmac types "i'm ready" and 🍅bot responds to him only saying "So nice of you to join in. What will you be working on?Type 'pombot iwill [and your goal]'" 
* Bmac types "pombot i will prototype the home page" and clicks Enter. 🍅bot messages the channel "Bmac will prototype the homepage. We are just waiting for someone to start the pom. We are just waiting for someone to start the pom. If that's you, type "pombot start" to begin" 
* Jess types "i'm ready" and 🍅bot responds to her only saying "will you continue to "wireframe the navigation flow?" Type "y" or "n"" 
* If "y": 🍅bot responds to her only saying "Your goal has been recorded. We are just waiting for someone to start the pom. We are just waiting for someone to start the pom. If that's you, type "pombot start" to begin" 
* If "n": 🍅bot responds to her only saying "Tell me, what's your goal for this pom? Type 'pombot iwill [and your goal]'"
* Bmac types "pombot start" ... and the flow begins again. 
 
## Commands

## Classes