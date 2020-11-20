# Submission process

Submissions will be made though the [vorc-events](https://github.com/osrf/vorc-events) repository. All registered teams must:

### Fork the `vorc-events` repository

1 . Click on [this link](https://github.com/osrf/vorc-events/fork).

2 . You can choose a custom name for the repository, but here we will leave the default value `vorc-events`.

3 . After you finish the fork process, you should have a copy of `vorc-events` on ht<span>tps://</span>github.com/`<yourname>`/vorc-events.

**Note:** Throughout these tutorials, substitute `<yourname>` with your GitHub account username.

### Clone the forked repository
Now that you've created a fork of the repository, use `git` to clone it to your local computer:
```
git clone https://github.com/<yourname>/vorc-events
cd ~/vorc-events
```

### Add your submission files

1 . Navigate to the phase where you would like to make a submission (e.g.: `2020/phase1`)

```
cd <year>/<phase>
```

**Note:** Substitute `<year>` and `<phase>` with the year and phase that you plan to participate.

2 . Create a directory with your team name under the current event:

```
mkdir <teamname>
cd <teamname>
```

**Note:** Substitute `<teamname>` with your team name.

3 . Copy all files required for the evaluation. Refer to the appropriate instructions for the phase for a complete list of files to be submitted.
* [Phase 1 Instructions](https://github.com/osrf/vorc/wiki/events-20-phase1)
* Phase 2 Instructions (coming soon)

### Submit your pull request

1 . In preparation for your pull request, create a branch, e.g.:

```
git checkout -b 2020_phase1_team_or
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
git commit -m "Team OR submission for VORC 2020/phase1."
```
Push the local changes to the remote (online) repository.
```
git push --set-upstream origin 2020_phase1_team_or
```

5 . Open a pull request for `vorc-events` with this link:

ht<span>tps://</span>github.com/`<yourname>`/vorc-events/pulls/new

**Note:** Substitute `<yourname>` with your GitHub account username.

* Click **New pull request**
* Select the `osrf/vorc-events` as the base repository in the left dropdown list and choose the `main` branch as the base.
* Select your fork, `<yourname>/vorc-events`, as the head repository in the right dropdown list and choose your branch as the head ref (e.g. `compare: 2020_phase1_team_or`).
* Click the **Create pull request** button to bring up the title and comments section for the new request.

Be sure to include the year, name of the event and your team name in the title of the request.
* E.g.: 2020/phase1/team_or

Click on the new **Create pull request** button and wait for your pull request to be approved and merged.

![github_vorc_create_pr.png](images/github_vorc_create_pr.png)
