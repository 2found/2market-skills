# 2market skills

Free skills for coding agents, from [2market](https://2market.app). There is one so far.

## site-audit

Ask your agent whether search engines and AI assistants can read your website. It runs 23 fixed checks on up to 10 pages, tells you in plain words what is wrong, and fixes what can be fixed in your site's files if you want it to.

You don't need a 2market account.

Try asking:

- "Can Google and ChatGPT read my site? It's https://example.com"
- "Audit my website and fix what you can in this repo."
- "Why does my landing page score low for AI assistants? Explain it simply."

You get two scores out of 100, one for search and one for AI assistants, and a report you can open in a browser. The same site always gets the same scores.

**What a high score doesn't mean.** It means machines can read your site. It doesn't mean Google will rank it or that ChatGPT will name it. 2market.app scores 100 and 100, and the AI assistant we asked still didn't name it.

## Install

1. Install the command line tool that runs the checks. It needs Node 22.12 or later.

   ```bash
   npm install -g @2market/cli
   ```

2. Add the skill to your agent.

   Claude Code:

   ```bash
   claude plugin marketplace add 2found/2market-skills
   claude plugin install 2market@2market
   ```

   Other agents that support skills, such as Codex and Cursor:

   ```bash
   npx skills add 2found/2market-skills
   ```

## What it reads, sends and changes

- **Reads** your website's home page, `robots.txt`, sitemap and `llms.txt`, and up to 9 more pages. It reads public pages only, never `localhost`, and identifies itself as `2market-site-audit/2`.
- **Sends** nothing to 2market. Your agent sees the results, as it sees anything else you ask it to work on.
- **Writes** `audit.json` and `report.html` to a new folder.
- **Changes** your site's files only after you say yes. It doesn't commit, push or deploy, and it leaves build, CI, package and `.env` files alone.

## License

The skill is under the [MIT license](LICENSE). The command line tool is free to use, but it isn't open source.

Questions or a wrong result? Open an issue or write to support@2market.app. Our [privacy policy](https://2market.app/privacy/) covers the rest of 2market.
