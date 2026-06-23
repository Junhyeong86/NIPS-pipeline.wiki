# JUNE 10TH REVAMP
I've been meaning to touch on the weird goodFit eval for a while now, and have wanted to make it dependent on a score rather than a binary and then DETERMINE the binary from a score!

I also wanted to actually have this heuristic rooted in the actual graph and least squared error (again, something I've been meaning to look at since Week 1) so that bad fits are actually flagged AS bad fits.

By the way, in the code these are individually weighted using `w`, because some aspects of the fit are generally more important than others -- for example, the elastic modulus and yield strength, which at some point WAS the major goal of the LLM to optimize, meaning the rest of the data is sitting there doing pretty much nothing with regards to the whole pipeline. Right now [it's not](https://github.com/Risho11/NIPS-pipeline/issues/7), but for now I've completed the major goal i had in mind: to set a _foundation_ for a possible system that can stay dormant until needed, but _at least it's there_. That's sort of the philosophy I have with this GitHub repo, with sustainability of the project in mind (which is all you really *can* do sometimes when the [OpenTrons breaks down in the middle of testing the _last bottleneck_ of integration](https://github.com/Risho11/NIPS-pipeline/wiki/Fixing-the-OpenTrons-%E2%80%90-Jun-4th,-2026)) but it just comes down to building something that can sustain operations larger than what we originally had in mind.

> Like right now we don't *need* a good fit heuristic to be perfect because, at least in terms of what's being sent to the LLM, _curve segmentation isn't even a variable_. Everything sent to the LLM comes straight from the GAM. But as we make the prompt more intricate and the outputs of data processing more nuanced and more reflective of the true issue at hand, it'll be a lot less chaotic than trying to build off of a system built specifically for today's needs. I didn't *need* to separate the huge glob that was `interpretData` into separate functions and almost break the code, but I did and it helped now, weeks later, where I'm experimenting with new methods and graph differences. I didn't *need* to create this wiki, but maybe some undergrad like me working on something similar years in the future stumbles across my daily rants and finds some value in it, whether as an onboarding tool or just to feel less alone and lost building off of work they'd never touched. Having some foundation, something iterable, something that can grow and evolve rather than be scrapped and replaced, something that can adapt to major overhauls, a framework that can provide immense value in multiple contexts; despite it taking longer to make, it will not only make things easier to follow but also turn the project into an intricately woven system that fosters a sense of being in this together.

Oh yeah, that's another thing -- I get really philosophical about my work sometimes... (also my writing style genuinely sounds like AI but it's just my inner Spoken Word geek surfacing I swear) 

Okay, back to the glow-up!

The actual scoring criteria is meant to *reflect* the dynamic nature of project needs and different parameters that we deem important to send to the LLM. Right now most of this focuses on the **elastic region** based off of my conversations with Hongchen. 

Scoring Criteria
* **elastic_r2 (/30))**: Tests least squared error on the elastic fit against the GAM spline. Important to determine quality of rest of fit and is most likely to become vital information to the LLM at some point in the future.
* **plateau_r2_start (/15))**: Tests least squared error for the first 40% of the plateau fit against the GAM spline. This is so that the linear region just after elastic peak is preserved, which is more important than a true least squared error fit.
* **densification_r2 (/15))**: Tests least squared error on the densification fit agains the GAM spline.
* **yield_accuracy (/25))**: Evaluates the accuracy of the *elastic peak* -- a good R^2 doesn't guarantee that the supposed yield strength extends far beyond the true linear region with the fit.
* **junction_continuity (/15)**: The spacing between lines. Should be improved as processing pipeline is developed, but often a big gap indicates bad data or a bad estimation of elastic peak on the fit.

The above is directly related to the fit. Below this may be a data issue to be flagged later, but for now this is all grouped into one function and hopefully a failure big enough in the data is enough to trigger the appropriate penalty and disqualify it.

Penalties
* **plateau_r2_full_penalty**:
* **elastic_modulus_penalty**:

Catastophic (points more to a data issue than fit)
* **slope_vs_modulus**: If plateau slope is 


## June 11 - This turned out to be more important than I thought
Today I needed to make a whole thing where bad data (good fit score under 70) removed it from the CV and average but also kept it so that we have two separate CV plots, with two separate rows in the LLM CSV:

<img width="674" height="369" alt="Screenshot 2026-06-11 at 2 43 40 PM" src="https://github.com/user-attachments/assets/16e8ea28-4776-4d06-883f-7c6bbd29e9fc" />

However, it turns out we didn't want to have two separate data points fed to the LLM, so now there are THREE CSV files being appended to. One with the reps, one with aggregated data from before and after discard, and one for the LLM (even though the last two are the same save for having only *one* of the condition rows be promoted in the event that any error occurs.




