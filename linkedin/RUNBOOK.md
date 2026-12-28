# LinkedIn automation runbook

This is the procedure a scheduled run follows. The plan is in `STRATEGY.md` and the
posts are in `queue.md`.

## Schedule (Eastern time)

| Run | When | What it does |
| --- | --- | --- |
| Page post | Mon to Fri, 8:30 AM | Publishes the next `queued` post in the PAGE QUEUE |
| Founder post | Tue, Thu, Sat, 11:30 AM | Publishes the next `queued` post in the FOUNDER QUEUE |
| Weekly refill | Sun, 6:00 PM | Reviews the week, writes next week's posts into both queues |

## Publishing a post

1. Read `queue.md`. Take the first post in the right queue with `status: queued`.
   If there is none, publish nothing and write the next week's posts first (see Refill).
2. Confirm the LinkedIn connection is active. If it is not, publish nothing, leave the
   status alone, and report that the connection needs to be renewed.
3. Publish the text inside the code fence exactly as written, visibility public.
   - Page queue: author is the organization, The Business Funders.
   - Founder queue: author is the member, Josh Earl.
   Never publish a page post from the personal profile or the reverse. If the page
   post is refused for missing permissions, mark it `failed` and report it. Do not
   fall back to the other author.
4. Change the status line to `posted <date> <post id>` and commit the file.
5. On an error, mark `failed <date> <reason>`, do not retry more than once, and do
   not skip ahead to the next post in the same run.

One post per queue per run. Never publish two posts to the same account on one day.

## Refill, every Sunday

1. Count the `queued` posts. Keep at least 5 page posts and 3 founder posts ahead.
2. Look at how last week's posts did, where the numbers are available, and note
   which pillar earned the most comments.
3. Write the next posts in the same format and append them to the right queue,
   following the weekly rhythm and every rule in `STRATEGY.md`.
4. Source every fact from Josh's own material in Notion (READY TO RECORD, Short-Form
   Scripts, the worksheets and playbooks). If a fact is not there, leave it out.

## Hard rules

- No promise of approval, amount, or timeline. No invented results, clients,
  testimonials, numbers, or personal stories.
- Do not delete or edit a post that is already live unless Josh asks.
- Do not reply to comments, send messages, or send connection requests.
