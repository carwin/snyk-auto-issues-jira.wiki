This section of the wiki contains information most relevant to end users of Snyk Auto-Issues for Jira.

# Before you begin
This Jira application functions by consuming a webhook from [[Snyk|https://snyk.io/]]. Webhooks require both a provider and a consumer to work properly. In the context of webhooks, this Jira application acts as the consumer. To complete the configuration, a Snyk webhook must be created which points to this application as the consumer to which scan results should be sent.

You will only need to set up the Snyk webhook once to cover your entire Jira instance. Each *project* within that Jira instance is then configured separately.

> **`Note`**: 
> The features necessary for this application to function are available only to Paid and Enterprise Snyk customers.  
> [[Sign up for a new Snyk account here|https://app.snyk.io/login?utm_medium=Partner&utm_source=Atlassian&utm_campaign=Bitbucket-signup-page]]

Creating a new Snyk webhook is a relatively simple process. Review the official Snyk documentation, [[here |https://docs.snyk.io/integrations/snyk-webhooks#snyk-webhooks-for-snyk-api]], for a complete overview. For users in a hurry, continue to the next paragraph for the nuts and bolts.

The necessary information about your /consumer/ can be found by clicking the `Snyk Webhook Info` button on your Jira project's App settings page. The resulting modal window contains this application's callback URL, as well as an example cURL request which can be used to quickly get up and running.

# Configuring the Jira App

This integration does one particular thing and it does that thing well. When applications are written with a singular purpose, their configurable options tend to be rather sparse - Snyk Auto-Issues for Jira is no exception!

To access the Jira project-level configuration for the application, navigate to a Jira project and choose **Project Settings** from the left sidebar area. From there, again in the left sidebar area, expand the navigation item labelled **Apps** and click on **Snyk Auto-Issues for Jira**.

<img src=https://user-images.githubusercontent.com/715967/177864486-e4882c6b-b85c-483b-b79f-be729ecc1dfa.png width="360" />
<img src=https://user-images.githubusercontent.com/715967/177864812-39b81d75-dc15-48ae-82df-7aa96163889b.png width="360" />

** Snyk Project Settings
This configuration setting is used to determine which of your Snyk-monitored projects you would like this Jira project to watch out for.

For a singular one-to-one Snyk project to Jira project mapping, simply insert the unique project ID of the Snyk project to be monitored.
Information on locating a project's unique ID may be found: [[here|https://docs.snyk.io/introducing-snyk/introduction-to-snyk-projects/view-project-settings]]. 

If you wish to create Jira issues for more than one Snyk project, separate the unique Snyk project IDs using a comma `,`.

It is important to note that *only newly discovered issues on the referenced project(s)* will be created on this board. This application does not go back in time.

## Severity Level Options
The options in this section provide a mechanism for limiting automated Jira issue creation by Snyk's severity score.
Snyk provides 4 severity levels from which you may choose:

 1. `Critical`
 2. `High`
 3. `Medium`
 4. `Low`

## Jira Issue Settings
When Snyk reports a new vulnerability to this application, the resulting automatic issue can be created as one of the issue types defined in your Jira project. By default, new Jira instances typically come standard with *Task*, *Sub-task*, and *Epic*. Simply choose your preferred issue type!

*Because application vulnerabilities are no laughing matter, a design choice has been made to exclude Sub-task issue types from the selection.*

