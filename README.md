# DK Personal Tax Advisor

A free, English-first helper for **Danish personal income tax**: checking your *forskudsopgørelse* (preliminary assessment for the coming year) against last year's *årsopgørelse* (annual assessment), recalculating loan interest, updating commuting deductions, and helping you **find the right TastSelv field** — with the Danish term and felt or rubrik number beside the English explanation.

## Ways to use it

- **Grok Bot (ready to use):** [DK Personal Tax Advisor on Grok Bot](https://x.ai/bot/3cVe6tFvCRP3HbhhNio9o). If you choose, it can open TastSelv on skat.dk after you sign in with MitID yourself on its browser screen. It asks for your permission first: no access, read only, or read and change.
- **Claude skill or ChatGPT Custom GPT (uploads only):** the files in this repository. These never log into skat.dk; you upload your own documents. The skill zip is on the [releases page](https://github.com/tuhulab/dk-personal-tax-advisor/releases).

**You're talking to an AI. This is guidance, not tax advice, and it comes with no guarantee. It is not affiliated with Skattestyrelsen (SKAT). You are responsible for what you file.** See [LICENSE-and-DISCLAIMER.md](LICENSE-and-DISCLAIMER.md). Never upload your CPR number; black out CPR, account, and MitID details on documents first.

## What it does

1. Opens with one short message: it is an AI, the disclaimer, whether you just moved to Denmark or already have tax history here, what you can upload, and the key dates.
2. Runs a short life-events check (job, loan, commute, freelance, spouse, children, pension, barsel, rent, and similar) and only walks through what changed, most money-relevant first.
3. Compares last year with this year's draft, including interest from an uploaded loan document. It shows assumptions and a range, and leaves a field unchanged if a document contradicts it.
4. Stops and asks once if the total tax change would move the estimated tax outcome by more than 5% (or by 5,000 kr if the current tax is near zero).
5. For moving to/from Denmark, residency or first-year tax, share options or RSUs, foreign income, ApS dividends, inheritance, or a dispute with SKAT, it tells you that talking to a professional tax advisor is recommended.
6. Ends with: "Did this match what you ended up filing?" Corrections can go to https://github.com/tuhulab/dk-personal-tax-advisor/issues (do not include personal data).

2027 rates and deadlines are in `claude-skill/dk-personal-tax-advisor/reference/rates-2027.md`, each with an official source link. Figures that could not be verified are marked UNVERIFIED. Re-check [skat.dk satser](https://skat.dk/hjaelp/satser) every December and January.

## Install for Claude (skill)

The skill folder is `claude-skill/dk-personal-tax-advisor/`. A ready-made zip, `dk-personal-tax-advisor-skill.zip`, is on the [releases page](https://github.com/tuhulab/dk-personal-tax-advisor/releases). The zip must unpack to `dk-personal-tax-advisor/SKILL.md` (folder + file), not a pile of loose files.

### claude.ai (Skills upload)

1. Sign in at [claude.ai](https://claude.ai). Custom skill upload needs a plan that allows Skills / code execution (see Anthropic's current [skill docs](https://claude.com/docs/skills/how-to)).
2. Open **Settings → Skills** (wording may be "Customize" or similar).
3. Upload `dk-personal-tax-advisor-skill.zip`.
4. Make sure the skill is enabled.
5. Start a chat and ask something like "Help me check my forskudsopgørelse for 2027." You can also attach redacted PDFs of your assessments or loan offer.

To rebuild the zip after you edit files:

```bash
cd claude-skill
zip -r ../dk-personal-tax-advisor-skill.zip dk-personal-tax-advisor
```

### Claude Code (`~/.claude/skills`)

Copy the skill folder into your personal skills directory (create it if needed):

```bash
mkdir -p ~/.claude/skills
cp -R claude-skill/dk-personal-tax-advisor ~/.claude/skills/
```

You should have `~/.claude/skills/dk-personal-tax-advisor/SKILL.md`. Restart Claude Code or start a new session. Claude should pick the skill up when you ask about Danish personal tax; you can also invoke it with `/dk-personal-tax-advisor` if your build lists skills that way.

For a project-only install, you can instead copy the folder to `.claude/skills/dk-personal-tax-advisor/` inside the repo.

## Install for ChatGPT (Custom GPT)

1. Go to [ChatGPT](https://chatgpt.com) and open **Explore GPTs → Create** (a ChatGPT Plus, Team, or Enterprise plan is typically required to create a GPT).
2. Open the **Configure** tab (you can skip the conversation-based Create flow).
3. Set the **Name** and **Description** from `custom-gpt/name-and-description.txt`.
4. Paste `custom-gpt/instructions.txt` into **Instructions**. Stay within the builder's instructions limit (these instructions are written to fit 8,000 characters).
5. Add the four lines from `custom-gpt/conversation-starters.txt` as conversation starters.
6. Under **Knowledge**, upload:
   - `custom-gpt/knowledge/rates-2027.md`
   - `custom-gpt/knowledge/glossary.md`
   See `custom-gpt/KNOWLEDGE-UPLOADS.md`.
7. Optional: leave **Web browsing** on so the GPT can re-check public skat.dk pages. Do not ask it to log into TastSelv.
8. Save and, if you want others to use it, set the sharing link (anyone with the link, or public in the GPT Store). Put the disclaimer in the description, as already drafted.

## Privacy

Do not paste CPR numbers into the chat. Redact personal identifiers on PDFs and screenshots before you upload them. Your documents are processed by the AI service you use (Claude or ChatGPT, or Grok Bot if you use that variant) under its own terms. The author of this tool does not receive, see or store them. In Grok Bot, files and notes stay in your own account and box until you delete them. Treat tax documents as sensitive.

## Licence

MIT, plus the no-guarantee disclaimer in [LICENSE-and-DISCLAIMER.md](LICENSE-and-DISCLAIMER.md), including the "to the extent permitted by law" liability wording.

## Maintainer

Created by Tu Hu (Copenhagen) as a personal, not-for-profit project. Corrections are welcome at https://github.com/tuhulab/dk-personal-tax-advisor/issues, especially when SKAT publishes new rates each December and January. Please do not include personal data in an issue.
