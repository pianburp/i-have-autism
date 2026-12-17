# i-have-autism

An agent skill for literal, unambiguous communication in engineering work. It asks assistants to lead with the answer, state assumptions, use concrete values, and give actionable verification steps.

No autism diagnosis is needed to use this skill.

## Before and after

**Prompt:**

> My Node.js server won't start. The error says `PORT` is missing. What should I do?

**Before:**

> Great question! There are a few possible reasons why your server might not be starting, and the good news is that this is usually straightforward to resolve. I'd recommend taking a look at your environment variables and making sure everything is configured correctly. You might also want to check your logs for more information. Let me know if you'd like me to walk you through the troubleshooting process!

**After:**

> The server reports that `PORT` is missing.
>
> Assumptions: The app reads `PORT` from `.env` and port 3000 is available; neither is confirmed.
>
> Set `PORT=3000` in `.env`, then run `npm start`. Success: The server starts and listens on port 3000. If it still reports `PORT` missing, check whether the app loads `.env`.

## Use

Install or copy [`SKILL.md`](SKILL.md) into your agent's skills directory, then invoke `i-have-autism` when working on engineering decisions, debugging, code reviews, or technical planning. Follow your agent's instructions for installing and invoking skills.

## License

[MIT](LICENSE)
