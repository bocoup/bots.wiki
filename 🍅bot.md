## Abstract
🍅bot (a.k.a Pombot) will help you to facilitate Pomodoro sessions in Slack.

## About
[Jess Klein](https://twitter.com/iamjessklein) gave a [presentation](https://docs.google.com/presentation/d/1Pm6NMn7t5EFXehhvCnx92VdU32erw_8igGhn61mbZO4/edit?usp=sharing) at Grunch about open pair designing practices - including Pomodoro ("pom" for short). [The Pomodoro technique](http://pomodorotechnique.com/) is a time management practice where you do short, time-boxed sprints of work with small breaks in between. Jess and the design team hacked the practice to collaboratively time themselves, aka "do a pom" and then use a follow up pom for critique in combination with Screenhero. After describing how the Bocoup design team uses pom with Slack, [Jenn Schiffer](https://twitter.com/jennschiffer)thought that a lot of the manual tasks that they were doing could be streamlined and automated with a bot. And so, 🍅bot was born.

## Use Case
Jess, Pam, Isaac and Bmac are working on a project together. They want to get design a handful of quick sketches and brainstorms independently and give each other feedback. This method helps them to work iteratively. 

## User Flow
* Jess, Pam, Isaac and Bmac join the #poms channel on Slack.
* Jess types "/iwill wireframe the navigation flow" and clicks Enter
* Isaac types "/iwill mockup the visual language studies"and clicks Enter
* Pam types "/iwill brainstorm the info architecture" and clicks Enter
* Bmac does nothing (for this round... he just wants to hang in the channel)
* Jess types "/start" 
* 🍅bot messages the channel "Pom started! 🍅 You have 25 minutes, happy pomming!" 
* Jess, Pam and Isaac go back to their work. 
* At 20 minutes in 🍅bot messages the channel "⏰ you have 5 minutes left in the pom." 


## Commands

## Classes