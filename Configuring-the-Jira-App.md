This integration does one particular thing and it does that thing well. When applications are written with a singular purpose, their configurable options tend to be rather sparse - Snyk Auto-Issues for Jira is no exception!

## Snyk Project Settings
This configuration setting is used to determine which of your Snyk-monitored projects you would like this Jira project to watch out for.

For a singular one-to-one Snyk project to Jira project mapping, simply insert the unique project ID of the Snyk project to be monitored.
Information on locating a project's unique ID may be found: [here](https://docs.snyk.io/introducing-snyk/introduction-to-snyk-projects/view-project-settings). 

If you wish to create Jira issues for more than one Snyk project, separate the unique Snyk project IDs using a comma ,.
Snyk Project ID(s)*

It is important to note that **only newly discovered issues on the referenced project(s)** will be created on this board. This application does not go back in time.

## Severity Level Options
The options in this section provide a mechanism for limiting automated Jira issue creation by Snyk's severity score.
Snyk provides 4 severity levels from which you may choose:

 1. Critical
 2. High
 3. Medium
 4. Low

## Jira Issue Settings
When Snyk reports a new vulnerability to this application, the resulting automatic issue can be created as one of the issue types defined in your Jira project. By default, new Jira instances typically come standard with *Task*, *Sub-task*, and *Epic*. Simply choose your preferred issue type!

*Because application vulnerabilities are no laughing matter, a design choice has been made to exclude Sub-task issue types from the selection.*

