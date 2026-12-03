# 🇩🇰 DK Personal Tax Advisor

**Your Danish tax, explained in plain English. Free.**

Hand it last year's årsopgørelse and this year's forskudsopgørelse. It tells you what changed, which field to fix, and why.

<p align="center">
  <a href="https://x.ai/bot/3cVe6tFvCRP3HbhhNio9o">
    <img src="https://img.shields.io/badge/▶_Open_in_Grok_Bot-000000?style=for-the-badge&logo=x&logoColor=white" alt="Open in Grok Bot" height="48">
  </a>
</p>

<p align="center"><b>One click. No install. Just start chatting.</b></p>

---

## What it does

- 🔍 **Compares** last year with this year, field by field
- 🏠 **Recalculates** loan interest when your mortgage resets
- 🚲 **Updates** commuting, freelance and board income
- 🗣️ **Translates** every Danish term into plain English
- ✋ **Stops and asks** before anything that moves your tax by more than 5%

The Grok Bot can also open TastSelv for you after you log in with MitID yourself. It asks permission first, and it never saves without your "yes".

## Prefer Claude or ChatGPT?

| | |
|---|---|
| **Claude** | Grab the zip from [Releases](https://github.com/tuhulab/dk-personal-tax-advisor/releases) and upload it in Settings → Skills. In Claude Code, run `cp -R claude-skill/dk-personal-tax-advisor ~/.claude/skills/` |
| **ChatGPT** | Create a Custom GPT and paste in the files from [`custom-gpt/`](custom-gpt/) |

These versions work from documents you upload. They don't log in anywhere.

## Privacy

Black out your CPR number; it isn't needed. Your files go to the AI service you choose, never to me.

## ⚠️ The fine print

It's an AI. This is guidance, not tax advice, and it comes with **no guarantee**. It isn't affiliated with SKAT, and you're responsible for what you file. See the [full disclaimer](LICENSE-and-DISCLAIMER.md) (MIT license).

---

Built by [@tuhulab](https://github.com/tuhulab) in Copenhagen as a side project. Did a number look off? [Open an issue](https://github.com/tuhulab/dk-personal-tax-advisor/issues), and leave out personal data.
