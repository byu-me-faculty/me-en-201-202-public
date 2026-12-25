---
name: edison-scientific
description: Running Edison Scientific (FutureHouse) literature or analysis tasks with edison_client - endpoint, API key handling, file uploads, and how to wait for and fetch results inside a GitHub Actions run. Use for any Edison task.
---

# Edison Scientific

When waiting on an Edison task in GitHub Actions, NEVER run the polling script in the background (run_in_background, nohup, &) — the runner is destroyed the moment you post your final comment, killing background processes. Poll in the FOREGROUND: either run the blocking fetch script as a single Bash call with an explicit long timeout, or loop on short calls (sleep 240 + fetch --once, each under the Bash timeout). If you loop on short calls, you can take care of intermediate tasks while you wait. Do not post your final comment until results are fetched and committed, or ~45 minutes of wall-clock have elapsed — in which case commit the task-id file and state that a follow-up @claude comment is needed to fetch. If you need to upload files, use analysis query type. See the docs: https://edisonscientific.gitbook.io/edison-cookbook/edison-client. Here is the endpoint you should use: https://api.platform.edisonscientific.com. The API key is `EDISON_PLATFORM_API_KEY`. Don't expose this secret, e.g., by echoing or grepping it. Pass the API key in explicitly:

```
from edison_client import EdisonClient, JobNames
client = EdisonClient(api_key=EDISON_PLATFORM_API_KEY)
```

Whenever you retrieve results (either during the current agent session or during the next session), make sure to fetch and commit all artifacts associated with a trajectory.

If using Edison Analysis, refer to https://docs.edisonscientific.com/edison-client/file-management#upload for instructions on how to upload files. If able to use Context7, to better inform use of EdisonClient, see https://context7.com/future-house/edison-client-docs/llms.txt?tokens=10000
