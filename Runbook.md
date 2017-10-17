# Routing
To split traffic between the different apps that we have at the moment (Wellcome Collection Drupal, wellcomeimages.org, and the new NodeJS app) we have an Nginx router in front of it all.

[This is what it looks like](https://docs.google.com/drawings/d/1v1wvGg2BKqyCsK1GpN_dvK7CNbufs9KXHKltAp0KPcU/edit?usp=sharing).

# 500 Errors

## Gotchas

### CloudFront caches 30x responses.
If you are doing work around Nginx, especially the redirection of traffic from v1 => v2, this has stung us a couple of times, so be sure to invalidate the cache after deploying your potential fix.

## Alerting

### CloudWatch alarm
500 errors: we have a [CloudWatch alarm setup](https://wellcome.slack.com/apps/A0F81496D-email) to send an email to a [Slack Email app](https://wellcome.slack.com/apps/A0F81496D-email), which then sends an alert to #dotorg-explosions channel.

### [Sentry](sentry.io)
Sentry is logging RUM on client errors from the client and server, both in separate projects within the service.

### Uptime robot
[We have a public dashboard with uptime robot](https://stats.uptimerobot.com/x6RyoIGYR). The alert is sent to the #dotorg Slack channel and the other email addresses.

## Debugging
The email sent to the channel is not massively informative, but at least let's us know to go digging.
There are multiple places to look, here are the main ones, in order of simplicity to debug.

* __Locally__: Run the app locally, look for any errors appearing in the server app console.
* __[PM2](http://pm2.keymetrics.io/) logs__:
  * Make sure you have the PEM file for the instances (if you don't have it, ask a friendly developer on the project near you) and set the permissions of the file so only you can read it: `$ chmod 400 my-key-pair.pem`.
  * ssh onto 1 of the container instances for the wellcomecollection cluster.
    ```BASH
    ssh -i /path/to/pem/wellcomecollectionorg.pem ec2-user@{Public DNS (IPv4)}

    ```
    You can get the instance's Public DNS name from the AWS console (EC2 => Instances)
  * run `docker ps` to list the containers.
  * search for the `wellcome/wellcomecollection` and/or `wellcome/wellcomecollection-nginx-proxy` containers, copy the container ID
  * run `docker logs ${CONTAINER_ID} | grep "500"`

* __ALB logs__
  * there is an S3 bucket called `wellcomecollection-logs`. You can download these and scour through them for 500 errors. A pro-tip here is to look at the time the error was triggered from the email, and search for the corresponding logs. This isn't as easy as it should be, but it's a last resort for now.