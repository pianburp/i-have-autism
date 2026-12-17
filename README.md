# i-have-autism

An agent skill for literal, unambiguous communication in engineering work. It asks assistants to lead with the answer, state assumptions, use concrete values, and give actionable verification steps.

No autism diagnosis is needed to use this skill.

## Before and after

**Before:**

> It might be a good idea to check your configuration. Let me know if you'd like me to help investigate further.

**After:**

> The server cannot start because `PORT` is missing. Set `PORT=3000` in `.env`, then run `npm start`; the server should listen on port 3000.

## Use

Install or copy [`SKILL.md`](SKILL.md) into your agent's skills directory, then invoke `i-have-autism` when working on engineering decisions, debugging, code reviews, or technical planning. Follow your agent's instructions for installing and invoking skills.

## License

[MIT](LICENSE)
