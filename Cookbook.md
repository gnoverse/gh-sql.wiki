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

# Who has done the most reviews, month-per-month?

```sql
SELECT substr(te.created_at, 0, 8) as created_month, users.login, COUNT(*) AS n_reviewed
FROM timeline_events AS te
LEFT JOIN users ON te.timeline_event_actor = users.id
WHERE te.event = 'reviewed'
GROUP BY created_month, users.login
ORDER BY created_month DESC, n_reviewed DESC;
```