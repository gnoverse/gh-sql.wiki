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

# Who has done the most reviews in the previous month?

TODO