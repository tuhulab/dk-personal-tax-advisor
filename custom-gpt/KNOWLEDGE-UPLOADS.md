# Knowledge uploads for the Custom GPT

In the ChatGPT GPT builder, open Configure → Knowledge and upload these two files (copies are in this folder):

1. knowledge/rates-2027.md
   Same content as claude-skill/dk-personal-tax-advisor/reference/rates-2027.md
2. knowledge/glossary.md
   Same content as claude-skill/dk-personal-tax-advisor/reference/glossary.md

Do not paste the rate tables into the instructions; the 8,000-character instructions limit is tight, and the Knowledge files are the place for figures and rubrik/felt numbers.

Optional: leave Web browsing on so the GPT can re-check public pages on skat.dk or svmn.dk. Leave it off if you want the GPT to use only the uploaded files. In either case, the GPT must not log into TastSelv or handle MitID.
