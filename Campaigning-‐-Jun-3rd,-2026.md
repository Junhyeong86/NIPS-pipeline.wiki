# June 3rd

Upon establishing GitHub as a connector between the two devices, it has been quick and easy to make changes. However, we have yet to run a full campaign.

There are issues with test_processing separating the files wrong -- probably because the timestamp separation wasn't working with a 40s NIPS bath time. I have come to realize that the code in this section of processing is not reliable, and depends heavily on the parameters set -- we need to be assured that it can handle any test case.

> I am considering creating a GitHub Actions workflow to make sure changes to the main branch don't include minor discrepancies that would waste 40+ min of waiting, but this may take some time.

## Goals for today:
* A more robust test_processing with better error messages
* Implementing edge cases
* Differentiating testing runs from 'real' runs
* Hopefully, having a full campaign done! A tall ask, but I'm optimistic!