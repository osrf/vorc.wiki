# Submission process

Submissions will be made though the [vorc-events](https://github.com/osrf/vorc-events) repository. All registered teams must:

### Fork the `vorc-events` repository

1 . Click on [this link](https://github.com/osrf/vorc-events/fork).

2 . You can choose a custom name for the repository, but here we will leave the default value `vorc-events`.

3 . After you finish the fork process, you should have a copy of `vorc-events` on https://github.com/<yourname>/vorc-events.

**Note:** Throughout these tutorials, substitute <yourname> with your GitHub account username.

### Clone the forked repository
Now that you've created a fork of the repository, use `git` to clone it to your local computer:
```
git clone https://github.com/<yourname>/vorc-events
cd ~/vorc-events
```

### Add your submission files

1 . Navigate to the phase where you plan to participate (e.g.: `2029/phase1`)

```
cd <year>/<event>
```

**Note:** Substitute <year> and <event> with the year and event that you plan to participate.

2 . Create a directory with your team name under the current event:

```
mkdir <teamname>
cd <teamname>
```

**Note:** Substitute <teamname> with your team name.

3 . Copy all files required for the evaluation. Follow the instructions detailed in the event page for the complete list of files to be submitted.

### Test your submission

Before submitted your pull request we recommend that you test your submission to verify that it works as expected. Instructions for testing are available [here](https://github.com/osrf/vrx/wiki/Testing%20your%20submission).


### Submit your pull request

1 . In preparation for your pull request, create a branch, e.g.:

```
git checkout -b 2019_rehearsal_team_osrf
```

2 . Add your files on the next commit, e.g.:

```
git add *
```

3 . Verify the changed files:

```
git status
```

4 . Commit and push your changes to your fork:

Commit your changes locally:
```
git commit -m "Team OSRF submission for 2019/rehearsal event."
```
* The `-m TEXT` argument provides a commit message/comment.

The push the local changes to the remote (online) repository.
```
git push -u origin 2019_rehearsal_team_osrf
```

5 . Open a pull request for `vrx-events` on this link:

https://github.com/<yourname>/vrx-events/pulls/new

**Note:** Substitute <yourname> with your GitHub account username.

Make sure to select your branch on the left box and target your pull request against the `osrf/vrx-events` repository to the `master` branch.


Be sure to include the year, name of the event and your team name in the title. E.g.: 2019/rehearsal/team_osrf

Click on the `Create pull request` button and wait for your pull request to be approved and merged.

![vrx-events_pr_example.png](images/297094918-vrx-events_pr_example.png)