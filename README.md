# booklumo-blog-queue

Article queue for [booklumo.com/blog](https://booklumo.com/blog).

- Every Sunday, a scheduled Claude task writes the next week's five articles
  (Monday–Friday, 12:30 PM IST) into `posts/` and lists them in `posts/index.json`.
- Every hour, a cron job on the Booklumo server imports new files from the list.
- Each article stays hidden on the site until its `publish_at` time.

To stop an article: delete it in the Booklumo dashboard (Blog), before or after it goes live.
It will not be imported again. See `WRITING-GUIDE.md` for the format and rules.
