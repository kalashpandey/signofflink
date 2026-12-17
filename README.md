# SignOffLink

Check a saved copy review for inconsistent replies or revisions. Summarize the current approval stage without printing the draft.

[Live demo](https://signofflink.heapedfox32.chatgpt.site/) · [Input format](API.md) · [Agent skill](skills/p25-signofflink/SKILL.md) · [MIT license](LICENSE)

## Try it locally

From this checkout, use Node.js 20 or later. No package installation or API key is needed.

```sh
node cli.mjs signofflink < examples/signofflink.json
node test.mjs
```

The included fictional example returns a waiting first version with one stage and zero replies. For your own data, redirect a JSON object on stdin. The [example](examples/signofflink.json) shows the required fields.

## Browser

This repository includes the review engine, CLI, skill and MCP server. Create and save a review in the linked web demo. A status cannot establish signer identity or legal consent.

## Agent integration

Start `node server.mjs` for a local read-only MCP server offering only `signofflink`. See [setup and limits](API.md). Keep sensitive inputs in your local shell. Remote agent clients can retain arguments.

## Contribute

Use synthetic test cases, describe the expected result and run the tests above. Never include customer exports, access tokens or private links in issues or commits.

Part of [Project 25 Open Tools](https://github.com/kalashpandey/project-25-open-tools). This checkout runs independently. Retain the MIT notice when redistributing.
