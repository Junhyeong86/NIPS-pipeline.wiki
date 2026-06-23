There's a local page for all the runs now! Not a WEB page but on the github, so I'm sure anyone from this repo can open the html file in a new tab. It's called `fit_evaluation_log.html`.

### Key Features:
* Updates whenever test-processing is run and after campaigns, there's a generation file to run to process those updates
* Recently added evaluation/date filtering and collapsible condition runs so that it's less cluttered, and also serves as a log for all the data we've had throughout the campaigns! Though the earliest date at the moment is June 12th, meaning I may not have ran test-processing on our earliest runs in the first week of June.

## Major Campaign
On June 22nd, I came into the lab to find *one coupon on the rack*!! The robot had failed, we had a running 62-hour long video taking up 53GB of memory, and half the coupons didn't have a membrane on it, but the fact that it actually ran seven full campaigns is extraordinary -- especially now that we found the root cause of the aforementioned failures. Basically, residual wetness on the coupons from the tester allow the knife to scrape the membrane away, resulting in compression tests on.. nothing. 

Ethan is currently testing a squeegee (I still don't know what that means, but I'm imagining it as a glorified towel) to clean the compression tester after every campaign, and it should be ready by the 24th. Unfortunately for me, this means I won't have too much data to work with and may not be able to test a campaign-related issue with the LLM for some time.

## The LLM is being really short-sighted
<img width="250" height="102" alt="image" src="https://github.com/user-attachments/assets/e4bbfdf0-f516-48fa-a761-c775a911c8b1" />

> *"Sure.. this doesn't seem too bad, adding a few extra minutes to the nitrogen, I'm sure it can tell its time to experiment with another parameter now..."*

<img width="243" height="291" alt="image" src="https://github.com/user-attachments/assets/d64c8abc-dc51-4d6e-bb59-9de546927774" />

> *"Okay WHAT THE HECK-"*


***

So the LLM evidently has some issues in choosing new parameters for the next experiment. (Emphasis on *new*.)
I think it may be something wrong with the prompt or even the context and goal it's given, but keep in mind in that second image *half of those tests didn't produce a membrane*. That means that essentially no data was sent to the LLM in four of these cases, it flagged as no membrane, and active learning decided to take these consistent failures and come up with the bright, revolutionary idea of adding 5 extra seconds to the nitrogen time!

You can tell I'm a bit invested in this.

In all seriousness -- I do believe it's a relatively easy fix, it's just that I genuinely think the situation is funny. But this definitely will hinder the data, populate the LLM context with its own nonsensical rambles, and waste a *lot* of time. Something in the prompt or the iterative process of final reports is making the LLM pigeonhole itself into minute changes, and treats hardware issues as a sign that these minute issues actually relate to the 5 second change in wait time when really the knife scraped the membrane off and ran six zero tests.

I made a few fixes in context; first of all, the result string appended onto `formatted_parameters` has a failsafe in which it puts a flag warning that all replicates produced 'bad fits'. The problem with this was that the term 'bad fit' applied not only when the fit was bad (which is now turning more into 'the data was bad'), but also when there was zero membrane. There's a HUGE difference between the two in how the LLM should receive and interpret the information.

The good thing is, I already had this separated into two functions, but my solution at the moment is a bit more hardcoded than I would like. There's a whole list of conditions that arise -- and the LLM would need to know whether this arises from a hardware issue. I know for a fact that it'll be fixed. For now, however...

### MEMBRANE DETECTION
* **3/3 SAMPLE** - theres a membrane
  * FIT DETECTION
    * **3/3** - take this seriously and actually think deeply about parameter changes
    * 2/3 - take this seriously and actually think deeply about parameter changes but not the CV
    * 1/3 - membrane sucks but use the data you have to make a small inference abt the direction a major parameter change would go
    * 0/3 - these parameters are ass and need to be completely different
* **2/3 SAMPLE** - some tiny hardware offset or lack of solution, keep in mind for CV
  * FIT DETECTION
    * 2/2 - take this seriously and actually think deeply about parameter changes based on STRAIN, NOT CV
    * 1/2 - fit probably sucks, consider doing a major parameter change
    * 0/2 - fit sucks, membrane is probably bad, do a major parameter change
* **1/3 SAMPLE** - the solution definitely ran out or its too humid
  * FIT DETECTION
    * 1/1 - Use the data to generate parameters but the 'averages' and cv and all that is useless because theres only 1 piece of data and probably should not be taken that seriously
    * 0/1 - no one cares about this one
* **0/3 SAMPLE** - the knife had way too much humidity and scraped the whole thing off or the opentrons failed
  * FIT DETECTION, none, flags that theres no membrane, hardware failed

I did **not** hardcode all of these conditions, but something similar to account for any number of samples per condition. The reason I'm putting this here is to portray the general idea of a dynamic context handler that gives the LLM information about our specific system and the possible failures it can go through, how it should process information and how to interpret each signal we send it.

> I personally am considering the impact of a separate context handler agent to handle this interpretation step with the necessary context about our lab, and to send the correct concise information to add at the LLM prompt. This would be a truer 'dynamic' context handler than what I have implemented right now, and is a lot less susceptible to major hardware changes, system fixes, and the inevitable growth of this lab's membrane fabrication and testing procedure. 
This would be a tall ask, but I personally believe we should consult with people in the group who are more familiar with LLM architecture so that we can optimize response before jumping into this -- I do not think that we are using the LLM to its potential at the moment. From my limited knowledge I know that it does better with its ability to 'think', which is to generate text to tell itself in a loop until it thinks the text has the necessary steps to generate other text in the form of commands for whatever task it has to do. Thing is, it often goes around in circles even with a clear prompt, misunderstanding and failing to go over the context it was given, rambling, overcomplicating, and ultimately assumes the right course of action (which is, in 99% of cases, either wrong or a blanket fix).  
The nature of this idea is, what if we fine-tuned the *thinker* to optimize the LLM? Have its purpose clear and uncomplicated, so that it can send out a request that we specifically want, that's in our full control, to send to the main LLM that takes in many variables and of which we have a lot less control over its response. Who knows? I think it's food for thought at the moment.

