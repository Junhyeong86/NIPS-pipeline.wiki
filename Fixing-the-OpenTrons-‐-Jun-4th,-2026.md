We have successfully run a campaign, and the arm, compression tests, and second campaign all worked -- except for the fact that there was no membrane on the coupon throughout the whole process. 
Now that we know that the code works well, we need to find out what exactly is wrong with the OpenTrons, specifically `run_test()` in `multithreaded.py`. I've added print statements and we should be able to figure out what went wrong in an hour or so.


## Update - everything broke

## Jun 5th
This is more of a quick update than anything so I didn't want to put it in a page, but the folder structure was SO MESSY, and the tests versus the actual code versus the plots were all too annoying. So on top of working on Issue #7, I made everything into subfolders and created a new CI test that actually checks if the paths point to something non-existent or whether an import requires the file to be in the same folder! To find all of these imports/file/path related lines in the code, use the find tool and type in `<<<` as all of these (at least all that I've been able to flag so far) have a comment marker `# <<< PATH >>>` or `# <<< IMPORT >>>`, etc.