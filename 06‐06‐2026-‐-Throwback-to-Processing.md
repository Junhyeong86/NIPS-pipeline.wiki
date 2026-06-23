During the biweekly meeting yesterday, it was mentioned that out of the possible paths forward, improving processing and diagnosing lower-quality data was the main priority. Given this 'task hierarchy', processing needed two major fixes:
* Removing toe regions
* A better elastic breakpoint calculation (it's close but not quite there)

## Multiple Elastic Breakpoint (bp1) Metrics
During the first week of my position, I focused heavily on a single metric -- the minimum of the second derivative, an indicator flagged during a previous summer student's work. 
I updated the process around it and made sure the data was properly poised to reflect the intention carefully (removing data, determining when to choose the actual minimum versus to shift). It worked quite well, at least on the data I had at the time:

<img width="511" height="375" alt="image" src="https://github.com/user-attachments/assets/bb3d3ea2-6ee3-4204-85c5-de70802d9e8d" />


But running this with new tests caused a few complications (you know, the ones with extremely short NIPS bath times, though the resulting data ended up being a valid stress-strain response). Not major, but enough for it to be noticeable to me, and *definitely* enough for it to skew the quality of the data:

<img width="511" height="375" alt="image" src="https://github.com/user-attachments/assets/260f4302-797b-4a96-aa5d-9debdba3180e" /> <img width="511" height="375" alt="image" src="https://github.com/user-attachments/assets/5de9ecfa-5cbd-4082-a064-a82eead71216" />


A different approach was in order, and I wanted to utilize my initial idea of utilizing multiple methods utilizing multiple metrics and then 'meeting in the middle', so to say.

> WARNING: This is going to get really rambly and technical. If whoever's reading this doesn't work in/care about curve segmentation, this entire page here may not be worth the read.

### Piecewise Regression (Mini)
PW was an integral part of determining plateau/densification regions and their slopes, and as a tried-and-true method to make linear models I realized it was probably just an error in the parameters it was being given, but instead it may have just been scrapped entirely for the manual method. Now, I'm not undermining the manual method (after all, I spent a good portion of two weeks adding layers of complexity to it), but it is very ultra-specific and may break with outliers in the 2nd derivative or just a little bit of noise that throws it off.

Because I made functions for each step of the process earlier, scrapping a month's worth of work and replacing it with the absolute simplest thing I could think of was a lot easier to implement.

Turns out when you use piecewise regression up until a specific strain (that may need to be dynamic instead of a fixed number, but nonetheless a strain that represents two clear-ish linear regions) with one breakpoint, the algorithm points it out pretty well. There are some cases where it doesn't do the best job compared to the manual method, so that's where the meeting in the middle portion of this comes up. Definitely inspired by Improved Euler's Method in the philosophy of this approach, that sometimes playing it safe and going in the middle, despite not being as accurate as choosing one method SOME of the time, will end up being right more consistently. Though I definitely want to try with more methods to find bp1 rather than the convoluted `net_height_drop` calculation (which I really don't think I could explain here, it was purely from observations and random trial and error in shifting bp1 slightly to the right in hyper-specific conditions) and just letting an algorithm do it and assume its always correct.

## Jun 10th - Double PW
Although this may end up being a time-waster, instead of going through the hassle of figuring out the PERFECT region in which you can reliably generate two lines using piecewise regression on the first try, you could just constrain the regression to operate based on the point initially chosen. Because usually it gets close, but other parts of the graph could mess it up, and just refines the checkpoint.

I printed out all of the double pw results and they turn out to be more accurate than sometimes BOTH the single pw and drop methods (yes I'm officially calling it the drop method I don't like typing manual method because it's not manual that's very misleading)

ALSO, [Good Fit Eval](https://github.com/Risho11/NIPS-pipeline/wiki/Good-Fit-Evaluation-Glowup/)! Check it out!