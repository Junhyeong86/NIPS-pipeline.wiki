Upon establishing GitHub as a connector between the two devices, it has been quick and easy to make changes. However, we have yet to run a full campaign.

There are issues with test_processing separating the files wrong -- probably because the timestamp separation wasn't working with a 40s NIPS bath time. I have come to realize that the code in this section of processing is not reliable, and depends heavily on the parameters set -- we need to be assured that it can handle any test case.

> I am considering creating a GitHub Actions workflow to make sure changes to the main branch don't include minor discrepancies that would waste 40+ min of waiting, but this may take some time.

## Goals for today:
* A more robust test_processing with better error messages
* Implementing edge cases
* Differentiating testing runs from 'real' runs
* Hopefully, having a full campaign done! A tall ask, but I'm optimistic


***

## Update - CI Workflow Established
I successfully made the workflow! Since someone needed the knife (for two hours!) I've been sitting around here with nothing to do so I implemented some fake data sets and set up a CI in which it just checks that all the naming is right, everything is called, then requirements to do a smoke test which is just for processing_29, and then to run full tests GIVEN processing_29 changed (something I may need to change because run_tests takes on average 7-10 minutes to complete and sometimes may not even be needed. For now, though, this works!

### Development of CI workflow
The major tests involved:
* **check-changes**: so that `run_tests` (a 10+ min procedure!!) only runs when the actually processing logic changes
> This does need to be changed though, somethind as simple as adding a comment to `processing_29.py` will trigger it
* **secret-scan**: making sure I don't accidentally push an API key and cause some commotion
* **syntax-check**: self-explanatory
* **validate-params**: making sure the `params.json` from every condition in `compression-test-data/` is valid
* **validate-fake-data**: this makes sure `run_tests` actually has the created data in `compression-test-data/fake_data`, where there are multiple test cases (short NIPS bath wait time, nine locations, two runs in the same condition folder, unexpected wait between zero/compression tests)
* **validate-run-loop**: since `run_loop.py` calls an HTTP server, it can't reliably be checked from any location. However, minor issues such as a forgotten/renamed function call, importing from a renamed, now non-existent file (yes, we *have* waited 50 minutes just for it to fail because it called upon an outdated name before). This checks the structure and makes sure any name changes and structural differences in the file don't go unnoticed as this codebase grows and develops.
* **run-test**: checks `processing.py`, CSV saves/outputs, response to a fabricated LLM call, extracting json, and essentially everything from the robot finishing the compression test to the json file with new parameters being written, but for multiple batches of edge-case fake data. This understandably takes a *long* time, but it would be even longer to not run all this and figure out that something was wrong after two hours of setting up and waiting for the robot. 


***

It turned out to really help! At first, there were some issues with the CI workflow itself, but it was related to compiling outdated files, missing dependencies in the virtual environment, and issues with unused cache. 

**Then**, a relatively minor issue of datetime made me wait TEN MINUTES for run-tests to fail on a minor change I made. Adding a smoke-test makes sure processing.py in ITSELF works, on a small run.

11 workflow pushes and an hour later, all tests cleared, and the campaign... worked! The LLM ran, it suggested the next experiment, and url.run_test() was called again!

<img width="655" height="329" alt="image" src="https://github.com/user-attachments/assets/ef5fd392-9086-4de7-8fd9-9bddfb488d95" />


***

What I took away from all this is that having a CI workflow really cut down time and effort in making sure hours wouldn't be wasted on fixing minor issues.

We have been privy to many a case of minor issues breaking the whole code -- from the json parsing to the pairing function not working with <1 min NIPS bath wait time to just having an outdated import, and the fact that we were able to do a successful campaign after all of this just proved that the process can be more seamless with CI in place.

I think as I get more accustomed to the hardware code portion, that could also be implemented as a separate job -- GitHub actions has a lot of potential and I know this workflow has just scratched the surface -- it does all it needs to do for now but it's something to look into in the future and think about.
