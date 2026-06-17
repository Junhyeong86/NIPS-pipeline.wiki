The SD card being replaced and the hardware code not being completely up to date required almost a full day to restore the data, libraries, installs, and functions, even though the OpenTrons was working. With that in mind, I would like to have a sort of backup system so that in an event like this we don't lose our data.

With all the fixes and the improvement to the CI pipeline (including a more layered approach to prerequisites for `run-tests` to save time and a separate `csv-tests` job), let's see if we can campaign today! (june 12th)

## Fixing OpenTrons Freeze
There was something wrong with the heater not being connected, but after a few fails on minor hardware incidents we were able to get things working on the second run as of June 16th. So maybe I'd better change the title of this page.
The second run won't finish, however, because of a connection issue on the compression tester's end (however, we were still able to make a membrane!) We were able to do this consistently, about three times.
The first time it failed because of a typo in the hardware code, and the other two times it failed because of the network issue mentioned earlier.

## June 17th - Arm Connection Failure
We're currently unable to run `protocol-multithreaded.py` and have narrowed down the issue to the OpenTrons failing to connect to the xArm (though it connects fine to the computer). I really can't help but remember Jae insinuating that the robot arm would be the next thing to break more than a week ago when we were dealing with the OpenTrons issue...