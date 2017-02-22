# Introduction

Discourse is a 100% open source discussion platform built for the next decade of the Internet. Our software works as a mailing list, a discussion forum, and a long-form chat room. Read more about our project at: [meta.discourse.org](http://meta.discourse.org/)

**Important Reading for Prospective Student Applicants:**

- Keep reading this page to learn about our project ideas for this year.
- Learn how to start coding for Discourse by reading our comprehensive [contributors guide](https://meta.discourse.org/t/discourse-development-contribution-guidelines/3823).
- **Read the [Discourse Application Guide for GSoC](https://github.com/discourse/discourse/wiki/GSoC-Application-Guide) today, and be ready when it's time to apply.**
- Read [Discourse as your first Rails app](http://blog.discourse.org/2013/04/discourse-as-your-first-rails-app/).
- Try to complete the [Beginner's Guide to Creating Discourse Plugins](https://meta.discourse.org/t/beginners-guide-to-creating-discourse-plugins/30515).
- Ask questions about developing for Discourse on [meta.discourse.org](https://meta.discourse.org/), our project discussion site. Spend time browsing the content there, [especially the "dev" category](https://meta.discourse.org/c/dev).

# Summer of Code Project Ideas

## Integration with OpenCollective

[OpenCollective](https://opencollective.com/) is a service that enables open source projects to receive regular donations from their fans, users or companies that want to sponsor development. Essentially a "Patreon for Open Source". Discourse already has an official plugin for Patreon, so there's already a great example project to learn from.

#### Specs

- Research OpenCollective API and explore its possibilities
- Integrate OpenCollective with Discourse groups, matching emails
- Grant custom Discourse badge/title to OpenCollective supporters
- Display OpenCollective info in profiles

**Stretch goals:**

- Could we continuously sync up OpenCollective accounts against a usergroup? (which could have access to VIP categories and things like that).
- Would it be possible to separate supporters into multiple groups, based on the amount they're contributing every month?


#### Further reading

- https://meta.discourse.org/t/discourse-patreon-login/44366
- https://meta.discourse.org/t/is-there-some-sort-of-plugin-for-patreon-contributors/42389
- https://github.com/OpenCollective/opencollective-api

## Multiple email addresses on one account

Discourse's email integration provides users with the option to post and reply via email. Currently, Discourse only allows one email per user; however, most people these days live with more than one email address. Messages are rejected when users post or reply from an account different from their email on record with Discourse, which can be frustrating and confusing for users. We would like to allow users to optionally add one or more alternate email addresses to their profile. When any message is received from an alternate email address, it would be treated as if it came from the user's primary email address.

#### Specs

1. Add alternate email addresses to user's account.
2. Send email messages from alternate address, generating posts as if they had been received from their primary address.
3. Do not accept an alternate email address if it is already in use as a primary or alternate email address for any user (each email address must be unique across all users).

#### Stretch goals

- Send a reply to an alternate address the first time it is used, informing the user their message will be treated as if it came from their primary email address and any notifications will be directed only to their primary email.

#### Further reading

- https://meta.discourse.org/t/two-emails-for-one-user/16328


## Gitter integration

Announce new Discourse topics on your Gitter channel. Post to Discourse via Gitter.

https://meta.discourse.org/t/the-official-discourse-slack-plugin/51412

## Post Slack transcript to Discourse

Continuation of https://github.com/discourse/discourse-slack-official

### Summary

Take a snapshot of a discussion in Slack and post it as a topic in Discourse. The output should be a cleanly formatted chat transcript. The average snapshot would be between 5-100 messages long. Also see ["Wisemonk - a Slack bot to move discussions from Slack to Discourse"](https://medium.dgraph.io/wisemonk-a-slackbot-to-move-discussions-from-slack-to-discourse-22a53ddce78f).

_Use Discourse as your "long term memory" for Slack conversations worth remembering._

#### Specs

1. Type a command like `/topic last:50 category:staff` in Slack.
2. @system (or other designated user) create a new topic in the #staff category. This topic will contain your 50 last Slack messages (in plaintext or minimal Markdown).

**Stretch goals**

- Set custom timegap for the snapshot: `from:15:35-16:10` (might be tricky due to timezone differences)
- Ignore messages from selected users in snapshot: `ignore:bob,sara`
- Post as the user who issues the command via Slack
- Open pre-filled topic in browser instead of posting directly
- A graphical interface for posting snapshots. Might be possible to do something using [Slack Buttons](https://api.slack.com/docs/message-buttons).


#### Further reading

- https://meta.discourse.org/t/the-official-discourse-slack-plugin/51412
- https://meta.discourse.org/t/configuring-slack-for-discourse-slack-plugin/52990

## Convert GIFs to MP4/WebP

GIFs can be extremely bandwidth intensive. This could be mitigated by building a lightweight service that converts GIFs to the .mp4 or .webp (for supported browsers) format.

#### Specs

- Grab all .gif links and process them.
- Convert GIF to MP4
- Put the MP4 file in front of the GIF in the rendered post.

#### Further Reading

- https://meta.discourse.org/t/plugin-idea-image-optimization-with-webp/36470/2?u=erlend_sh (unofficial feature discussion)
- http://blog.imgur.com/2014/10/09/introducing-gifv/ (prior art)
- http://cloudinary.com/blog/reduce_size_of_animated_gifs_automatically_convert_to_webm_and_mp4 (prior art)

## Manually curated topic summaries

Some topics, like a call-for-bug-reports or a new Howto, will receive a lot of replies that go stale shortly thereafter because the appropriate fixes/edits were applied as a response. When closing or marking as solved doesn't make sense, **the best solution to date is to delete these replies**. Topic summaries offer a less destructive solution.

#### Specs

1. Click moderator wrench
2. Click select posts and select the ones you want to show in the summary
3. Click "Create Summary" 

This forces a summarised view of this topic *by default*. You get pretty much the exact same effect as you get from deleting posts, except the "public record" of helpful replies is maintained.

To view all replies, you simply click the "Show all posts" button.

- Feature is only accessible to Trust Level N and above.
- Enabled per-category

#### Further Reading

- https://meta.discourse.org/t/plugin-manually-curated-topic-summaries/39477 (spec)
- https://meta.discourse.org/t/plugin-idea-thread-updates/7973 (related feature discussion)

## Topic list tabs for user-customizeable saved filters

On some forums with a large variety of content, users will be most interested in topics that fall into a subset of the categories or tags available. When this becomes the rule, rather than the exception, forum admins can configure the home page to be the category listing rather than the /latest page. But then users must choose which door to go down - and they may be interested in seeing a listing from multiple categories at once.

#### Specs

https://meta.discourse.org/t/topic-list-tabs-for-user-customizeable-saved-filters/40953

## Passwordless signing via email link

Our current "forgot password" flow goes:

1. press "forgot password" button on login page
2. press "submit" button
3. get email
4. **create new password**
5. log in

The feature here is essentially about offering an alternative signin method where the **(4) create new password** step is made redundant.

#### Specs

- In the "Forgot password" modal, next to "Reset password" add "Log in with email" button.
<img src="https://discourse-meta.s3-us-west-1.amazonaws.com/original/3X/0/c/0c88c801b18afe2d751bc92c2cdab03b3ec45879.png" width="690" height="234">

 - When "Log in with email" is used, you get an email with a short-lived link that'll log you in directly.

- Optional: Enabling `enable email logins` adds a "Log in with email" button alongside the social logins.
<img src="https://discourse-meta.s3-us-west-1.amazonaws.com/original/3X/d/0/d06b2eb303273650a2e884171cf510ec25000546.png" width="690" height="346">

#### Further Reading

- https://meta.discourse.org/t/passwordless-signin-via-email-link/57569/

## "Make your own" with #pr-welcome

We have 100+ topics marked with the [#pr-welcome](https://meta.discourse.org/tags/pr-welcome) tag. Most of these tasks are not big enough on their own to merit a 3 month project, but with a combination of these tasks you'll have a stacked TODO-list in no time.

- Find tasks that match your interests and skill set. Try look for tasks that are related somehow, e.g. tasks that have to do with [groups](https://meta.discourse.org/search?q=%23pr-welcome%20group).
- Collect a bundle of tasks that you'll have a high chance of completing within 3 months.
- Add a few more tasks as stretch goals.
- Not all pr-welcome tasks are properly specced out. Make sure you use your preparation period to ask questions about your selected tasks until each task is properly specified.


## Common event system for chatrooms

Ideally we'd have a set of plugins for various chatrooms, like discourse-hipchat, discourse-slack, etc, that would all expose the same event system.

Then we could do code like DiscourseEvent.trigger(:notify_chat, "some chatroom text") and have it work regardless of your chat software.