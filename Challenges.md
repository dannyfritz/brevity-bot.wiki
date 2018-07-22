## Getting a webhook for build finished
Finding out which webhook was required to detect a CI build failure took me a while. I was looking at `check` and `deployment` for a while before I realized it was `status`.

It was also unclear which permissions I needed. I was looking at `check`, `pull request`, and `deployment` for a while before I figured out it was `commit-statuses`.

## Adding a GitHub App

Installing an application to a repo actually installs it to your user and gives it permission to the repo. Took me a bit to get comfortable with the idea of installing apps to users instead of to repos. Before understanding GitHub Apps are installed to uesrs, it was confusing to configure an installed App for my repo in my profile settings.

## configuring a GitHub App

Knowing where to go to configure a GitHub app or a repo installed GitHub app was a bit confusing. I miss-clicked `profile settings > Applications` a bunch when trying to configure my GitHub App. In order to configure a GitHub Application you own, you have to go to `profile settings > developer > GitHub Apps`. Additionally, there is `local repo > settings > Integrations/Services` that takes you to your `profile settings > Applications > an app` page.

## Travis App vs Service migration

Travis CI is going through a migration from GitHub Service to GitHub Application. During this time, your repo either lives on the old server, travis-ci.org, or the new server, travis-ci.com. If it lives on the old server, you can't yet use the GitHub App for that repo as it has to be migrated. I had to delete and recreate my repo with a new name `brevity-bot-test` to `brevitybot-test` in order to use the Travis CI App.

## Creating Pull Request comments

## `status` event and PR number

## Incomplete Travis logs