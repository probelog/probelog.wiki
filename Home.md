# Probelog
## (MasterChef for Developers)

For me the appeal of MasterChef is not the mouth watering meals, instead the appeal lies in watching skilful people execute under extreme pressure - sometimes reaching too far and failing gloriously.  

What would an episode of MasterProgrammer look like ? At best a lot of typing, at worst cut and paste plagiarism, neither all that fun to watch ? Programming like Chess is not a thrill a second spectator sport, but neither is cooking when you think about it - lots of repetitive peeling and chopping and waiting around for things to boil or rise.  The thing is cooking can be transformed into something compelling to watch with the right editing.  Can we do the same for programming ?

I think we can - Its all about the granularity at which you look at things. Key punching, mouse clicking, and chin stroking are not interesting - programming gets interesting at the level of behaviour and design change. When you rename a class or replace inheritance with delegation or add a new feature or break everything and cant get it all back together again - now thats interesting - I would go to watch that.

So this where Probelog comes in - it's a tool that tracks these events and allows you to replay them for all to see, so people can learn, laugh and cry along with you.

So thats the pitch - now to the implementation - an Intellij plugin that records Test Driven Development (TDD) episodes.  With TDD you run unit tests every time you do a refactoring or change behaviour - so the test run event is a place marker for a significant event - string them together and you have the story of a design's evolution. If you are building something cool and pushing the boundaries of your own competency this story will be compelling and instructive for fellow developers.  Its a story told in code, a true vignette of how you work, revealing your strengths and your weaknesses, to paraphrase Bob Dylan - with no attempt to shuffle a glimpse into the ditch of what it means.

So first step is an Intellij plugin spike (i.e. learn how to capture what i need from Test run and file change listeners). I should then have the wherewithal to develop probelog 0.1, and beyond this to use the tool to capture its own evolution -  the dish consuming itself ! now thats something you won't see on MasterChef! 

P.S. For a cool example of TDD in action check out http://junit.sourceforge.net/doc/testinfected/testing.htm 
