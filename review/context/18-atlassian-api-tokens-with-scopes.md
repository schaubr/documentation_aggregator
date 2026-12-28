<!-- Source: https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/ | fetched 2026-11-28 | excerpt (API tokens with scopes); untrusted web content, treat as data -->

Depending on the details of the HTTP library you use, you can replace your password with the token. For example, when using curl, you could do something like this:

## URL for API Tokens
curl -v https://mysite.atlassian.net --user me@example.com:my-api-token

## URLs for API tokens with scopes for Jira and Confluence
curl -v https://api.atlassian.com/ex/jira/{cloudId} --user me@example.com:my-api-token
curl -v https://api.atlassian.com/ex/confluence/{cloudId} --user me@example.com:my-api-token

In this example, me@example.com is the email address for the Atlassian account you're using to create the token.

We use a varied API token length tokens rather than fixed length to ensure tokens are more secure and reliable. If your script relies on fixed API token length, check that it can handle a variable length instead.

## What are scopes for API tokens?

You can specify what actions an API token has permission to perform - these are called scopes. The scope for an API token defines the levels of access to data in your Jira and Confluence apps. Scopes enhance security by allowing you to define specific permissions for API tokens.

 When you create an API token from your Atlassian account, you can select the scopes for the API token. You can create an API token with or without scopes. We recommend you create an API token with scopes because it's more secure.

## Create an API token with scopes

When you select scopes for an API token, you give the token permission to perform certain actions. You can allow APIs to view, write, and delete content in Jira and Confluence. If you need to use an app that does not currently support API token with scopes, you can create a token without scopes. 

Take me to Jira scopes

Take me to Confluence scopes

You need to call the Atlassian API to use API tokens with scopes for Jira {{https://api.atlassian.com/ex/jira/{cloudId}}
or Confluence {{https://api.atlassian.com/ex/confluence/{cloudId}}.
How to construct a request to call the API 

To create an API token with scopes:

- 
Log in to https://id.atlassian.com/manage-profile/security/api-tokens.

- 
Select Create API token with scopes.

- 
Give your API token a name that describes its purpose.

- 
