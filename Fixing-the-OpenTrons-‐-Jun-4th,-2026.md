We have successfully run a campaign, and the arm, compression tests, and second campaign all worked -- except for the fact that there was no membrane on the coupon throughout the whole process. 
Now that we know that the code works well, we need to find out what exactly is wrong with the OpenTrons, specifically `run_test()` in `multithreaded.py`. I've added print statements and we should be able to figure out what went wrong in an hour or so.


## Update - everything broke

## Jun 5th
This is more of a quick update than anything so I didn't want to put it in a page, but the folder structure was SO MESSY, and the tests versus the actual code versus the plots were all too annoying. So on top of working on ([Issue #7](https://github.com/Risho11/NIPS-pipeline/issues/7)), I made everything into subfolders and created a new CI test that actually checks if the paths point to something non-existent or whether an import requires the file to be in the same folder! To find all of these imports/file/path related lines in the code, use the find tool and type in `<<<` as all of these (at least all that I've been able to flag so far) have a comment marker `# <<< PATH >>>` or `# <<< IMPORT >>>`, etc.

**Quick Updates:**
* I made sure `processing.py` doesn't crash whenever the data is just really bad 
> Note: I do still need to implement a data checker function AND somehow have it still show on the CV plot but not actually be calculated alongside the CV, though that is another hurdle that I've just barely patched up for now
* Added column for LLM suggestion output in the llm csv
* Placed all (manual) testing files into a separate folder, `TESTING`
* Cleaned up `pipeline-plots` so that all data is in one place
* Moved all the json outputs to a separate folder, though have not looked for bugs in that area

When the Opentrons is back in commission, I want it to output to different CSV files -- right now I am considering a naming convention of the "Master" CSV and the "LLM" CSV.