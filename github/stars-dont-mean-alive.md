# Stars don't mean a repo is alive

Checking popular repos for a list, I hit one with 64k stars that was archived months ago. The star count never goes down to tell you.

```
gh api repos/OWNER/REPO --jq '"\(.archived) \(.pushed_at) \(.license.spdx_id)"'
```

Archived, last push, licence. Ten seconds before you build on something.
