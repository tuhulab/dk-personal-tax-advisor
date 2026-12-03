# Glossary: Danish personal-tax terms and field numbers

Use the Danish term and the rubrik (årsopgørelse) or felt (forskudsopgørelse) number whenever you tell the user what to change.

Use **felt** numbers on the forskudsopgørelse and **rubrik** numbers on the årsopgørelse; they are not always the same. Rubrik numbers and some felt nr. values below are from Skattestyrelsen's official oplysningsskema, blanket 04.003, January 2026 edition (income year 2025). Forskudsopgørelse felt numbers for salary, dagpenge/barsel and pension/SU are from [skat.dk, når din indkomst ændrer sig](https://skat.dk/borger/forskudsopgoerelse/din-indkomst-aendrer-sig) and [skat.dk lønforhøjelse](https://skat.dk/borger/unge-og-studerende/job/loenforhoejelse). Interest fields: [skat.dk fradrag for renter](https://skat.dk/borger/fradrag/fradrag-for-renter). Commuting fields: [skat.dk kørselsfradrag](https://skat.dk/borger/fradrag/koerselsfradrag/koerselsfradrag-befordringsfradrag). Numbers are usually stable year to year, but the user should confirm on their own form. Source PDF: [04.003 January 2026](https://skat.dk/media/ftiduwhm/04003_januar2026-t.pdf).

## Core assessments

| Danish | English | Notes |
| --- | --- | --- |
| Skattestyrelsen (SKAT) | The Danish Customs and Tax Administration | Not the same as this tool. Official site: [skat.dk](https://skat.dk) |
| TastSelv | SKAT's self-service (MitID login) | This skill never logs in for the user |
| Forskudsopgørelse | Preliminary tax assessment for the coming year | A budget that sets the tax card (skattekort). Opened mid-November; can be corrected all year |
| Årsopgørelse | Annual tax assessment for the year just ended | The "account" of what you actually earned and paid. Usually mid-March |
| Oplysningsskema | Information form (formerly selvangivelse) | Required for some people (e.g. sole proprietors, certain foreign income) before an årsopgørelse is issued. Deadline 1 July |
| Skattekort | Tax card | Main card (hovedkort) and secondary card (bikort). The hovedkort should be used where you earn most, and only in one place |
| Trækprocent | Withholding percentage | How much tax is withheld from each payment |
| Månedsfradrag | Monthly allowance on the tax card | The amount each month that is not taxed at source |
| Restskat | Additional tax due | You paid too little during the year |
| Overskydende skat | Tax refund | You paid too much during the year |
| Rubrik | Box / line on the årsopgørelse | Numbered (e.g. rubrik 11) |
| Felt | Field on the forskudsopgørelse | Numbered (e.g. felt 201). These are not always the same as the felt nr. column on the oplysningsskema |
| Indkomstår | Income year | The calendar year the figures relate to |

## Income and tax types

| Danish | English | Rubrik (årsopgørelse) | Felt (forskudsopgørelse) |
| --- | --- | --- | --- |
| Lønindkomst, bestyrelseshonorar, fri telefon, fri bil mv. | Salary, board fees, free phone, company car, etc. | 11 | **201** (forskudsopgørelse). The oplysningsskema lists felt nr. 202 for the same rubrik — do not use 202 on the forskudsopgørelse. |
| Honorarer, indkomst ved hushjælp og visse personalegoder | Fees / honoraria and certain benefits (often B-income) | 12 | 210 |
| Jubilæumsgratiale og fratrædelsesgodtgørelse | Jubilee bonus and severance | 14 | 243 |
| Anden personlig indkomst | Other personal income (e.g. private childminding) | 15 | 207 |
| Pensioner og SU (not AM-liable) | Pensions and student grant (SU) | 16 | **353** on the forskudsopgørelse. The oplysningsskema groups pensioner, SU and dagpenge as felt nr. 204. |
| Sygedagpenge, arbejdsløshedsdagpenge og barselsdagpenge | Sickness, unemployment and parental-leave benefits | See current form (often with rubrik 16) | **304**. Self-employed parental-leave pay may instead go in felt 363. |
| Overskud af selvstændig virksomhed | Profit from a sole proprietorship, before spouse transfer, AM-bidrag and interest | 111 | 221 |
| Underskud af selvstændig virksomhed | Loss from a sole proprietorship | 112 | 435 |
| A-indkomst / A-skat | Income taxed at source / the tax withheld by the payer | — | — |
| B-indkomst / B-skat | Income not taxed at source (fees, many self-employment profits); tax often paid in instalments | — | — |
| Personlig indkomst | Personal income | — | — |
| Kapitalindkomst | Capital income (interest, some property income, etc.) | — | — |
| Aktieindkomst | Share income (dividends and share gains) | — | — |
| AM-bidrag / arbejdsmarkedsbidrag | Labour-market contribution (8%) | — | — |
| Bundskat | Bottom-bracket state income tax | — | — |
| Mellemskat | Middle-bracket state income tax (from 2026) | — | — |
| Topskat | Top-bracket state income tax | — | — |
| Toptopskat | Additional top tax on very high income (from 2026) | — | — |
| Kommuneskat | Municipal income tax | — | — |
| Kirkeskat | Church tax (only if you are a member of the national church) | — | — |
| Skatteloft | Tax ceiling | — | — |
| Personfradrag | Personal tax-free allowance | — | — |
| Frikort | Tax-exemption card (used until the personal allowance is used up) | — | — |

## Deductions

| Danish | English | Rubrik | Felt |
| --- | --- | --- | --- |
| Beskæftigelsesfradrag | Employment deduction | Calculated automatically | Calculated automatically |
| Jobfradrag | Job deduction | Calculated automatically | Calculated automatically |
| Befordringsfradrag / kørselsfradrag | Commuting / travel-to-work deduction | 51 | 417 |
| Rentefradrag | Interest deduction (the tax effect of negative net capital income) | See interest rows below | See interest rows below |
| Renteudgifter til realkreditinstitutter | Mortgage-credit interest | 41 | 483 |
| Renteudgifter til pengeinstitutter mv. | Bank and other financial-institution interest | 42 | 481 |
| Renteudgifter af studielån | Student-loan interest | 43 | 489 |
| Øvrige renteudgifter | Other interest (private lenders, some arrangement fees, etc.) | 44 | 485 |
| Fagligt kontingent | Trade-union membership fee | 50 | 458 |
| A-kasse, efterløn og fleksydelse | Unemployment-fund and related contributions | 52 | 439 |
| Servicefradrag | Deduction for household services | See current form | See current form |
| Håndværkerfradrag | Deduction for certain home-improvement / craft services | See current form | See current form |
| Øvrige lønmodtagerudgifter | Other employee expenses (above a threshold) | 58 | 449 |
| Indskud til arbejdsgiveradministreret ratepension | Employer-administered instalment pension contributions | See current form (sometimes rubrik 347) | 628. Confirm on the user's form; reporting is often automatic. |
| Aktiesparekonto | Share savings account | Usually reported automatically | Usually automatic; do not invent a field |

## Loan and housing words you will see on documents

| Danish | English |
| --- | --- |
| Realkreditlån | Mortgage-credit loan |
| Bidrag / bidragssats | Mortgage-credit administration margin (not the same as interest) |
| Rente / rentesats | Interest / interest rate |
| Hovedstol | Principal |
| Restgæld | Outstanding balance |
| Rentetilpasning / refinansiering | Rate reset / refinancing (common on 3- or 5-year adjustable loans) |
| Låneomlægning | Remortgage / loan restructuring |
| Nettokapitalindkomst | Net capital income (income minus deductible capital expenses) |
| Negativ nettokapitalindkomst | Negative net capital income (the base for the interest deduction) |
| Ejendomsværdiskat | Property-value tax on owner-occupied housing |
| Grundskyld | Land tax |
| Indefrysningslån | Optional loan that defers increases in property tax |

## People and situations

| Danish | English |
| --- | --- |
| Tilflytning / fraflytning | Moving to / from Denmark — out of this tool's scope; recommend a professional tax advisor |
| Enkeltmandsvirksomhed / PMV | Sole proprietorship / small personal company |
| ApS | Private limited company — dividends and company tax are out of scope |
| Bestyrelseshonorar | Board-member fee (often in rubrik 11 if reported as salary-like income) |
| Enlig forsørger | Single parent (may get an extra employment deduction if they receive extra child benefit) |
| Folkepensionsalder | State pension age (relevant for the senior employment deduction) |
| MitID | Denmark's digital ID. This tool never handles MitID |
| CPR-nummer | Civil registration number. Never request it; redact it on uploads |
