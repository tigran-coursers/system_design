# Module 11: News Feed

## What you will learn

- Two ways to prepare a news feed.
- Why accounts with many followers need special care.

## Simple explanation

A feed shows the newest posts from the accounts a user follows. You can build it at two different times.

**Prepare on read:** when Ana opens the app, the server finds everyone she follows, gets their latest posts, and sorts them. Writing a post is cheap. Reading the feed is expensive, because it does this work every time.

**Prepare on write:** when Ben posts, a worker adds the post ID to the stored feed of each follower. This is called fan-out. Reading is now fast, because Ana's feed is already ready. Writing is expensive, because one post makes many feed updates.

Now imagine a famous singer with 2 million followers. With prepare on write, one post creates 2 million updates. Some followers see the post later. Many systems mix both ways. They prepare feeds for normal accounts and add posts from very popular accounts when users read.

## Key terms

- **Feed:** a sorted list of posts for one user.
- **Follower:** a user who follows another account.
- **Fan-out:** copying one post to many followers' feeds.
- **Feed store:** fast storage that keeps a ready feed list for each user.
- **Hot account:** an account with a very large number of followers.

## Hints

- Count work per post and work per feed view.
- Store post IDs in feeds, not full posts.

Next: [TASK.md](TASK.md)
