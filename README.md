# spreadsheet

CSV inventory of my GitHub repos.

- `repos.csv` — name, description, language, stars, forks, private, fork, archived, created_at, updated_at, pushed_at, url
- Sorted by `pushed_at` descending.

Regenerate:

```sh
gh repo list deveshmittal --limit 1000 --json name,description,url,isPrivate,isFork,isArchived,primaryLanguage,stargazerCount,forkCount,createdAt,updatedAt,pushedAt > repos.json
```
