This is a wiki page to collect some examples of queries that can be made from the resulting database of `gh-sql`.

# Who merged the most PRs in the previous month?

```sql
SELECT users.login, COUNT(*) AS n_merged FROM timeline_events AS te
LEFT JOIN issues ON issues.id = te.issue_timeline
LEFT JOIN users ON issues.user_issues_closed = users.id
WHERE te.event= "merged" AND issues.closed_at > date('now', '-1 month')
GROUP BY users.login
ORDER BY n_merged DESC;
```

# How much time does it take to merge a PR?

TODO

# List each pair of User-PR reviewed

Useful as a WITH table, as used below.

```sql
SELECT issue_timeline, timeline_event_actor, MAX(created_at) AS max_created_at
FROM timeline_events
WHERE event = 'reviewed'
GROUP BY issue_timeline, timeline_event_actor
ORDER BY max_created_at DESC;
```

# Who has done the most reviews, month-per-month?

```sql
WITH reviews AS (
	SELECT issue_timeline, timeline_event_actor, MAX(created_at) AS max_created_at
	FROM timeline_events
	WHERE event = 'reviewed'
	GROUP BY issue_timeline, timeline_event_actor
	ORDER BY max_created_at DESC
)
SELECT substr(reviews.max_created_at, 0, 8) as reviewed_month, users.login, COUNT(*) AS n_reviewed
FROM reviews
LEFT JOIN users ON reviews.timeline_event_actor = users.id
GROUP BY reviewed_month, users.login
ORDER BY reviewed_month DESC, n_reviewed DESC;
```

# Who merged the most PRs, month-per-month?

```sql
WITH reviews AS (
	SELECT issue_timeline, timeline_event_actor, created_at
	FROM timeline_events
	WHERE event = 'merged'
	ORDER BY created_at DESC
)
SELECT substr(reviews.created_at, 0, 8) as merged_month, users.login, COUNT(*) AS n_merged
FROM reviews
LEFT JOIN users ON reviews.timeline_event_actor = users.id
GROUP BY merged_month, users.login
ORDER BY merged_month DESC, n_merged DESC;
```

# Who has created more PRs, month-per-month?

```sql
WITH prs AS (
	SELECT id, user_prs_created as author_id, created_at
	FROM pull_requests
	ORDER BY created_at DESC
)
SELECT substr(prs.created_at, 0, 8) as created_month, users.login, COUNT(*) AS n_created
FROM prs
LEFT JOIN users ON prs.author_id = users.id
GROUP BY created_month, users.login
ORDER BY created_month DESC, n_created DESC;
```