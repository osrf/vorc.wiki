# Download log files

The [VORC automated evaluation tool](https://github.com/osrf/vrx-docker/tree/vorc) runs and scores team submissions for a given event. This tool also generates multiple log files, including Gazebo log files that can be used to playback the simulations.

## Install `aws` tool

All logs are uploaded to the AWS S3 `vorc-events` bucket. You'll need a command line tool to interact with AWS S3 and download your log files:

```
sudo apt-get update
sudo apt install awscli
```

## Download your log files

Create a directory to store your log files:

```
mkdir ~/vorc_logs
cd ~/vorc_logs
```

Now, sync your recently created local folder with a remote directory in the S3 bucket:

```
aws s3 sync s3://vorc-events/<year>/<event> . --no-sign-request --exclude "*" --include "*<teamname>*"
```

**Note:** Substitute `<year>`, `<event>`, and `<teamname>` with the year, event, and team name that you are interested. E.g.:

```
aws s3 sync s3://vorc-events/2020/phase2 . --no-sign-request --exclude "*" --include "*team_osrf*"
```

**Note:** Be patient as these log files might take a while to download.