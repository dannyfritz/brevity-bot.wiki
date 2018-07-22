## Getting a webhook for build finished
Finding out which webhook was required to detect a CI build failure took me a while. I was looking at `check` and `deployment` for a while before I realized it was `status`.

It was also unclear which permissions I needed. I was looking at `check`, `pull request`, and `deployment` for a while before I figured out it was `commit-statuses`.

## Adding a GitHub App

Installing an application to a repo actually installs it to your user and gives it permission to the repo. Took me a bit to get comfortable with the idea of installing apps to users instead of to repos. Before understanding GitHub Apps are installed to uesrs, it was confusing to configure an installed App for my repo in my profile settings.

## configuring a GitHub App

Knowing where to go to configure a GitHub app or a repo installed GitHub app was a bit confusing. I miss-clicked `profile settings > Applications` a bunch when trying to configure my GitHub App. In order to configure a GitHub Application you own, you have to go to `profile settings > developer > GitHub Apps`. Additionally, there is `local repo > settings > Integrations/Services` that takes you to your `profile settings > Applications > an app` page.

## Travis App vs Service migration

Travis CI is going through a migration from GitHub Service to GitHub Application. During this time, your repo either lives on the old server, travis-ci.org, or the new server, travis-ci.com. If it lives on the old server, you can't yet use the GitHub App for that repo as it has to be migrated. I had added the Travis CS Service which moved my repo to Travis's old server. I had to delete and recreate my repo with a new name `brevity-bot-test` to `brevitybot-test` in order to use the Travis CI App.

## Creating Pull Request Comments

I spent some time looking at and trying to use [POST /repos/:owner/:repo/pulls/:number/comments](https://developer.github.com/v3/pulls/comments/#create-a-comment) to create a comment on a Pull Request. I knew something was wrong when it kept asking for a specific line and column on a diff. The answer to creating a comment on a Pull Request under the normal conversations tab is to use [POST /repos/:owner/:repo/issues/:number/comments](https://developer.github.com/v3/issues/comments/#create-a-comment). Pull requests are basically issues with commits attached. I found an [article on Stack Overflow](https://stackoverflow.com/questions/16744069/create-comment-on-pull-request) explaining to use the issue endpoint to achieve what I was doing.

## `status` event and PR number

The `status` webhook doesn't appear to come with PR metadata. The status is tied to a commit, so it comes with that instead. However, I needed to create a comment on a PR based on a status generated from that PR, not the commit. I was able to find the information from the Travis CI build metadata. I parsed it out of there and used that to create a comment on the PR.

## Incomplete Travis logs

Sometimes, Travis CI doesn't capture all of the `stdout` of the build into the log. This makes parsing the output of the log impossible. I found [an issue](https://github.com/travis-ci/travis-ci/issues/8189) discussing the problem, but no bullet-proof solutions. [Adding a sleep to the travis build](https://github.com/dannyfritz/brevitybot-test/blob/failing-branch/.travis.yml#L4) helped a ton, but the job still sometimes just stops logging the output. Re-running the Travis build would usually solve it, but it was somewhat disconcerting still. I do frequently see people re-running Travis builds without changing any code in the wild, so at least the behavior to fix it is commonplace already.