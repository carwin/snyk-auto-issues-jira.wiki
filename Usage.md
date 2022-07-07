This section of the wiki contains information most relevant to end users of Snyk Auto-Issues for Jira.

# Before you begin
This Jira application functions by consuming a webhook from [[Snyk|https://snyk.io/]]. Webhooks require both a provider and a consumer to work properly. In the context of webhooks, this Jira application acts as the consumer. To complete the configuration, a Snyk webhook must be created which points to this application as the consumer to which scan results should be sent.

You will only need to set up the Snyk webhook once to cover your entire Jira instance. Each *project* within that Jira instance is then configured separately.

#+begin_quote
*Note*: The features necessary for this application to function are available only to Paid and Enterprise Snyk customers.

[[Sign up for a new Snyk account|https://app.snyk.io/login]]
#+end_quote

Creating a new Snyk webhook is a relatively simple process. Review the official Snyk documentation, [[here |https://docs.snyk.io/integrations/snyk-webhooks#snyk-webhooks-for-snyk-api]], for a complete overview. For users in a hurry, continue to the next paragraph for the nuts and bolts.

The necessary information about your /consumer/ can be found by clicking the ~Snyk Webhook Info~ button on your Jira project's App settings page. The resulting modal window contains this application's callback URL, as well as an example cURL request which can be used to quickly get up and running.