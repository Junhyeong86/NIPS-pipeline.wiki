We have successfully run a campaign, and the arm, compression tests, and second campaign all worked -- except for the fact that there was no membrane on the coupon throughout the whole process. 
Now that we know that the code works well, we need to find out what exactly is wrong with the OpenTrons, specifically `run_test()` in `multithreaded.py`. I've added print statements and we should be able to figure out what went wrong in an hour or so.


## Update - everything broke
The Ethernet went down and we're getting a tech support person coming in who knows how long, so we won't be getting to look at those print statements anytime soon. On the bright side, I can spend the time enhancing the repo and learning the hardware code since I backed everything up to GitHub when I made it, two days before the crash because I thought that the files from the Jupyter server were a localhost rather than from the OpenTrons itself. What's done is done, and we're just going to have to make the best out of what we have, and for me that means taking a good hard look at structure, testing, and edge case handling in this pipeline...

## Jun 5th
This is more of a quick update than anything so I didn't want to put it in a page, but the folder structure was SO MESSY, and the tests versus the actual code versus the plots were all too annoying. So on top of working on [Issue #7](https://github.com/Risho11/NIPS-pipeline/issues/7), I made everything into subfolders and created a new CI test that actually checks if the paths point to something non-existent or whether an import requires the file to be in the same folder! To find all of these imports/file/path related lines in the code, use the find tool and type in `<<<` as all of these (at least all that I've been able to flag so far) have a comment marker `# <<< PATH >>>` or `# <<< IMPORT >>>`, etc.

**Quick Updates:**
* I made sure `processing.py` doesn't crash whenever the data is just really bad 
> Note: I do still need to implement a data checker function AND somehow have it still show on the CV plot but not actually be calculated alongside the CV, though that is another hurdle that I've just barely patched up for now
* Added column for LLM suggestion output in the llm csv
* Placed all testing files into a separate folder, `TESTING`
* Cleaned up `pipeline-plots` so that all data is in one place
* Moved all the json outputs to a separate folder, though have not looked for bugs in that area

When the Opentrons is back in commission, I want it to output to different CSV files -- right now I am considering a naming convention of the "Master" CSV and the "LLM" CSV.

## Jun 8th
I'm splitting up pipeline plots so that I can differentiate actual runs from the pipeline versus fabricated runs from testing files and not confuse myself.

<img width="192" height="138" alt="image" src="https://github.com/user-attachments/assets/54f33252-f830-40f9-99cf-351058faaafd" />

Also figuring out [Issue #8](https://github.com/Risho11/NIPS-pipeline/issues/8) because some of the non-existent sample tests produce graphs that distort the CV (and also because I actually physically recoil when seeing them..) through `goodData_eval()`.
So far:
* Thickness is a major differentiator, it ends up being 20µm or less (sometimes negative), so I put 50 as the cutoff
  * Though there may be edge cases where the thickness might ACTUALLY be less than 50 and still be valid, but unlikely
* If it's not good data, it will skip over it while processing and still output the `Segmentation_rep{n}.png` file but would just have the raw data and 'no membrane detected', just so that in case it flags good data as non-existent we can see it and make changes
<img width="625" height="456" alt="image" src="https://github.com/user-attachments/assets/0db6dedb-68ef-4367-bf9e-a9dacefa9efd" />


## Update - It might be the SD card?
I'm not completely part of this since I've been grinding on [processing](https://github.com/Risho11/NIPS-pipeline/wiki/Throwback-to-Processing-%E2%80%90-Jun-9th), but we're trying to replace the SD card on the OpenTrons, the data within which I have thankfully backed up through GitHub sooo not much SHOULD be lost... however as Jae often says, every piece of equipment is a ticking time bomb, so I'm not getting my hopes up too much.

## Update - ITS WORKING (as of June 10th)
Let's test the opentrons and hope for the best!! I made a LOT of [data evaluation changes](https://github.com/Risho11/NIPS-pipeline/pull/9) but the workflow seems promising