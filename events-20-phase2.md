# Phase 2 (Final)

For the VORC 2020 Phase 2, teams will submit a single system designed to solve each of the four VORC 2020 tasks. Please refer to the [Competition Rules and Technical Details](https://github.com/osrf/vorc/wiki#competition-rules-and-technical-details) for a detailed breakdown of each task, the environmental envelope, scoring, etc.

## Submission process

We expect to receive from each team a single file: 

* The file should be named `dockerhub_image.txt`
* It should contain the name of a Docker image to be pulled from DockerHub.
* For example, if the Dockerhub repository is `teamdockerhubrepo`, the image name is `phase2solution` and the tag is `final` the contents of `dockerhub_image.txt` would simply be `teamdockerhubrepo/phase2solution:final`.

### Note about private repositories

**If you are using a private DockerHub repository, please grant access to the `virtualrobotx` DockerHub user, which will be used by the organization to access your solution.** 

Follow [this tutorial](https://github.com/osrf/vrx/wiki/tutorials-Creating%20a%20Dockerhub%20image%20for%20submission) for instructions about how to create your own Docker image.

See the [submission process section](https://github.com//osrf/vrx/wiki-submission_process) in the wiki for instructions about how to submit these files.

Once you submit the pull request, the VRX technical team will do two things before merging (accepting) the submission:

1. Check that the WAM-V thruster and sensor configuration complies with the configuration constraints described in the [VRX Technical Guide](https://github.com//osrf/vrx/wiki/documentation)
2. Check that the DockerHub image is accessible by the `virtualrobotx` DockerHub user.

Once those two requirements are met, the pull request will be merged and evaluation of the solutions will begin.  

## Important dates

| Date                          | Description                            |
|-------------------------------|----------------------------------------|
| 2019, October   21, 23:59 PST | Deadline for submitting your solution  |
| 2019, October   22, 23:59 PST | Deadline for submitting a correction   |
| 2019, October   28            | Results published                      |

Note: We'll allocate an extra day in the schedule (October 22) for fixing any problems related with the content of the submission files (e.g.: A noncompliant sensor or thruster configuration, a typo pointing to the DockerHub image, a problem with DockerHub permissions not letting Open Robotics to download your solution image). Teams are not allowed to modify the DockerHub image after the deadline on October 21.


## Scoring and Results

From the VRX Competition and Task Descriptions, “To be eligible for Phase 3, teams must submit their solution for automatic evaluation as described in the VRX Technical Guide”. So as long as a team provides the three files, they will move on to Phase 3.

The submissions will be scored by the technical team and the scores will be made available to the teams, but the dress rehearsal score is not counted toward the final score - it is only for helping the teams get ready for the final.