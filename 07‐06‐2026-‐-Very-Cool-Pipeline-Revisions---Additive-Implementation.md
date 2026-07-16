Hongchen and I finished reviewing the webpage and all of the data points with minor fixes in evaluation (also i gotta figure out that tail region thing...) but a lot of new ideas came up and they are all SO COOL!

Fitting the average curve(s) is great for actively getting more information, and SENDING THE MEMBRANE PHOTOS. I ACTUALLY FORGOT ABOUT THOSE. So we can describe what the image *should* look like, route that back to the respective fits (that could/should? also be sent to the LLM) and add some context.

I need to look at a way to track humidity, Hongchen described a web API or something on the internet which, again, more information the better, but right now I'm focusing on the average cure fitting as it's just a matter of connecting two puzzle pieces together with the fitting function and the CV function, and maybe *slightly* modifying said pieces to make them fit together. Add some clay.

## Jul 14th - Triangle Boundary

So first, I made activeLearning a lot more flexible, because changing the parameters being sent to the OpenTrons is an absolute PAIN if we're hard-coding the bounds and everything into it. That part's still in progress.
Basically, in our campaign the additive didn't exactly mix properly, and it was because too much additive was being used or it just can't mix under the conditions and the stock provided. Hongchen made a calculation program as an Excel sheet that we could try different combinations and see what problems arise, but we needed to find a way to actually communicate this complex bounds to the LLM; then Hongchen found the bounds were a triangle!

So now I send metadata with the stock bc OpenTrons needs it for volume, and it was surprising for me how little it actually took to getting the changes in place -- the real hurdle is *making* the system flexible, not utilizing said flexibility!