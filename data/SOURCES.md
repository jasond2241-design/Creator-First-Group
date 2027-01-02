# Watchlist sources

Research notes and citations for `watchlist.csv`, gathered via web search,
company websites, press coverage, and LinkedIn (August 2026). Full detail
lives here so the CSV's `notes` column can stay short; treat this file as
the provenance record for every non-obvious number in the watchlist.

## Methodology

- **Headcount** (agency subsector): pulled from each company's LinkedIn
  company page. LinkedIn shows a size band (e.g. "51-200") and often a more
  precise "Discover all N employees" count; where sources disagreed, the
  CSV uses a documented approximation, noted inline.
- **`net_revenue_per_head` / `fee_rate` / `commission_rate` benchmarks**:
  none of these companies publicly disclose a per-head revenue figure or
  exact fee/commission rate. Where the CSV supplies one, it's a documented
  industry-benchmark assumption applied consistently across the subsector
  (agency: $150k-$220k net revenue/head; performance marketing: 15% fee on
  managed spend; talent management: 15%, the midpoint of johanna b. voss's
  published 10-20% guidance) -- not a company-specific disclosed number.
  Revenue estimates built on these inputs should be read as "the arithmetic
  is right given the assumed rate," not "this is the company's actual
  reported revenue."
- **`customers` / `arpu` (software subsector)**: used only where both a
  customer count AND a revenue figure were independently disclosed by the
  company or credible reporting, so `arpu` is a derived figure from two real
  data points rather than a guess. Where only one side was available (e.g.
  revenue but no customer count), both fields are left blank rather than
  filling in a fabricated number -- see each company's note for the
  known-but-unmodeled revenue figure.
- Companies verified to have raised institutional/VC/PE funding, or that
  were acquired, are excluded from the "bootstrapped" set entirely (list
  below), except for one intentional control case (Patreon) kept in the
  watchlist specifically to validate that the Form D check flags it
  correctly.

## Brand/social agencies

- **Sociallybuzz** (Weston, Florida) — https://sociallybuzz.com —
  social media management/marketing agency founded 2009 by
  Jamaica-born CEO/founder Andre Kay (moved from Kingston to South
  Florida at 16). A Miami Herald profile (syndicated via HeraldNet,
  Jan 2017) directly quotes Kay: "I eventually grew the company from
  $0 to over $5 million with no outside investments" -- an explicit,
  attributable no-funding statement, though the $5M figure reads as a
  cumulative/lifetime sales milestone rather than annual (the same
  piece separately cites "100 percent" revenue growth specifically in
  2016). GetLatka independently reports "$0" outside funding raised,
  consistent with the founder's account, but gives a current annual
  revenue estimate of only ~$798.6K (2024) and ~6 employees (2026) --
  a much smaller current scale than the stale 2017 cumulative figure,
  and below this watchlist's $5M annual-revenue threshold. Added as a
  sub-threshold case on two independent, mutually-consistent
  no-institutional-funding signals (direct founder quote + an
  independent data aggregator); financial-driver fields left blank
  given the stale/ambiguous revenue data. This tool's own SEC EDGAR
  full-text Form D search for "Sociallybuzz"/"Sociallybuzz Inc"/
  "Sociallybuzz LLC" returns zero hits across all variants, consistent
  with no US securities offering on record. CAUTION: distinct from
  "SociaBuzz" (no second "l"), an unrelated Indonesian
  creator-monetization platform that has raised a small funding round
  -- do not conflate the two.

- **Mad Influence** (Noida, India, with Mumbai + Dubai/UAE offices) —
  https://madinfluence.com — influencer marketing/creator agency founded
  2018 by CEO Gautam Madhavan; official TikTok agency partner in India,
  10,000+ campaigns, MENA operations launched from Dubai in 2021.
  Multiple independent outlets (YourStory 2019, YourStory 2023 MENA
  piece, Storyboard18's "Influencer Marketing Mavericks" profile)
  consistently and explicitly call the company bootstrapped/self-funded
  -- "Completely bootstrapped since its inception," Madhavan starting it
  with a Rs 1 lakh loan from friends and family. One later YourStory
  figure (Rs 4.5 crore initial investment) could not be reconciled with
  the Rs 1 lakh accounts and may describe a different entity or scope,
  but no source found contradicts the no-institutional-funding claim.
  No funding round, investor, or Crunchbase/CB Insights profile found
  despite multiple targeted searches (a CB Insights "MAD" hit belongs to
  an unrelated company). Attempted a registry-tier cross-check of the
  reported parent entity, Dutch Vibration Solutions Private Limited, via
  Zauba Corp and Tofler (India MCA-data mirrors), but both blocked
  automated access (403 Forbidden) -- could not independently confirm
  shareholding, so this entry rests on the corroborated-press-statement
  tier rather than a registry tier. Headcount (60 in a 2022 report,
  ~57 combined India+Dubai per a 2023 piece) and revenue (Rs 50-55
  lakh/month in 2019; a 2023 figure of ~$100K/month is average deal
  size, not total revenue) are both too stale/inconsistent to use, so
  left blank rather than guessed at a current value.

- **EYC** (London, UK) — https://eycltd.com — 360-degree creative
  management agency connecting rising-star social media influencers
  with brands (global client base incl. Louis Vuitton, Prada, Dior,
  Bentley, Samsung, Burberry, Warner Music -- the Warner tie-up
  launched an EYC Records music imprint), founded 2018 by CEO Cora
  Delaney. Verified via UK Companies House: legal entity EYC
  MANAGEMENT LIMITED (#11152508, incorporated 16 Jan 2018),
  persons-with-significant-control filing shows exactly three PSCs,
  all individuals -- Cora Delaney (>25-50% shares, 75%+ voting rights,
  right to appoint/remove directors, PSC since incorporation) and
  Michael Pearce/Alan Foot (each >25-50% shares, added as PSCs 1 Jul
  2024, apparently new personal co-owners rather than an institutional
  investor) -- no corporate or institutional controller at any point.
  A Business Insider profile (document-verified by the outlet) reports
  the company "netted more than $1 million in revenue" in 2021 with 13
  full-time employees; no explicit bootstrapped quote found, but no
  funding round, investor, or acquisition was found anywhere searched
  either, including a specific check around the 2024 PSC change.
  CAUTION: a separate, unrelated company is also named "EYC Limited"
  (a retail-analytics firm, merged with Aldata in 2012 to form Symphony
  EYC, since SymphonyAI-backed) -- this entry is specifically Cora
  Delaney's EYC MANAGEMENT LIMITED (eycltd.com/company #11152508); do
  not conflate the two in any future check.
- **Billion Dollar Boy** — https://www.billiondollarboy.com — "grown as an
  independent, cash-generative business without a full institutional
  venture-capital track" — https://everything-pr.com/billion-dollar-boy-the-independent-influencer-agency-category-leader
  — headcount via https://www.linkedin.com/company/billion-dollar-boy
- **The Influencer Marketing Factory** — https://theinfluencermarketingfactory.com
  — self-funded since 2018 per founders — https://www.inc.com/profile/the-influencer-marketing-factory
  — headcount via https://www.linkedin.com/company/the-influencer-marketing-factory
- **Movement Strategy** — https://www.movementstrategy.com — no funding
  rounds on Crunchbase/Tracxn — https://www.crunchbase.com/organization/movement-strategy
  — self-funded acquisition of Newfangled Studios — https://www.adweek.com/agencies/movement-strategy-acquires-newfangled-studios-to-create-a-social-marketing-powerhouse/
- **The Digital Fairy** — https://www.thedigitalfairy.co.uk — founder grew
  agency from a ~£16k personal loan to £3M turnover — https://daniellenewnham.medium.com/from-16-000-to-3-million-the-rise-or-eve-lee-and-the-digital-fairies-4f6716c776f6
- **Socially Powerful** — https://sociallypowerful.com — no funding rounds
  found; lower-confidence bootstrapped read (absence-of-record only, no
  explicit founder statement located)
- **NEI** (Lisbon, Portugal) — https://nei.agency — founded April 2021 by
  Nuna Martins, Erika Barra, and Ines Cunha. Launch coverage headline:
  "Independencia e palavra de ordem da nova agencia de marketing de
  influencia NEI" ("Independence is the watchword of the new influence
  marketing agency NEI") —
  https://marketeer.sapo.pt/independencia-e-palavra-de-ordem-da-nova-agencia-de-marketing-de-influencia-nei
  — no funding rounds found. NOT verified via a Portuguese company
  registry (no accessible free registry found); medium-high confidence
  based on explicit independence framing at launch plus absence-of-record.
  First Portugal entry.
- **The Social Shepherd** (Bath, UK) — https://thesocialshepherd.com —
  founded 2018 by married co-founders Jack Shepherd and Zoe Alexandra
  Margaret Stephenson. Verified via UK Companies House #11573646,
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/11573646/persons-with-significant-control
  — confirms both founders as the only controllers, individuals each
  holding 25-50% of shares, no institutional/corporate entity listed.
- **The Good Influence** (London/Manchester) — https://www.thegoodinfluence.co.uk
  — founded 2021 by Sarah Crawley and Josh Harding. Verified via UK
  Companies House #13444864 (The Good Influence Group Limited),
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/13444864/persons-with-significant-control
  — confirms both founders as the only controllers, individuals each
  holding 25-50% of shares, no institutional/corporate entity listed.
  (Note: a separate, more recently incorporated "Good Influence Holdings
  Limited" turned up in the same search with an unrelated individual as
  sole controller -- no connection to this agency was found, and it was
  not pursued further; flagged here only so a future run doesn't
  mistake the two for the same business.)
- **The Exposure Co.** (Brisbane, Australia) — https://theexposure.co —
  Tracxn: unfunded, no institutional or angel investors —
  https://tracxn.com/d/companies/the-exposure-co/__ySgj-CQaWdRUN8Beaw7oR1YMFF-LY43Yl8HgJEScRWo
  — founded 2015 by Tara Kingi and Victoria Harrison —
  https://www.startupdaily.net/advice/exposure-co-crushfame-want-tap-influencer-marketing-industry/
  — headcount via https://au.linkedin.com/company/the-exposure-co-
- **Pulse Advertising** (Hamburg, Germany) — https://www.pulse-advertising.com
  — "has not raised any funding yet... does not have a single investor" —
  https://tracxn.com/d/companies/pulse-advertising/__FOZFUo1P0evEpnAH8W6RoGyDXgNm7kxq2zrCHvWhr2o
  — founded 2014 by Chris Kastenholz and Lara Daniel, origin story —
  https://www.linkedin.com/pulse/pulse-advertising-founder-lara-daniel-founding-multi-million-tausch
  — 125+ people across 11 global offices — https://influencermarketinghub.com/influencer-marketing-agencies/pulse-advertising/
- **NØRR3** (Helsinki, Finland) — https://norr3.fi — branded "Finland's
  only independent full-service insight and media agency," explicitly
  employee-owned — https://norr3.fi/en/norr3/ — member of the
  "Independent Nordic Network" alongside HowCom (Sweden), Calibrate
  (Denmark), TRY Opt (Norway). Founded 2019; revenue grew 160%+ YoY,
  exceeding EUR10M in 2023, with ~60 employees -- net_revenue_per_head in
  the CSV is derived from that disclosed ratio, not a pure benchmark.
  Note: general digital/media agency, not creator-specific, but fits the
  agency subsector's existing scope (similar to Pulse Advertising's mix).
- **Faulhaber** (Toronto/Montreal/Vancouver, Canada) — https://faulhaber.agency
  — founded 2001 by Christine Faulhaber, self-described as "an
  independent, woman-owned" agency for 25 years —
  https://faulhaber.agency/about-us/ — founder identity corroborated via
  Forbes Agency Council — https://councils.forbes.com/profile/Christine-Faulhaber-Founder-CEO-Faulhaber/dd15b651-b6d2-4735-9130-a4c12847d176
  and Toronto Metropolitan University alumni recognition —
  https://www.torontomu.ca/trsm-alumni/alumni-recognition/alumni-awards/2024-award/christinefaulhaber/
  — no funding rounds found, but NOT verified via a Canadian company
  registry (Corporations Canada's online search tool did not return
  results for a GET-style query, and the entity may be provincially
  rather than federally incorporated) -- medium-high confidence based on
  sustained "independent" branding plus absence-of-record, one tier below
  the UK Companies House registry confirmations elsewhere in this file.
- **Clark Influence** (Montreal, Canada) — https://www.clarkinfluence.com —
  influencer marketing/social content agency with offices in Montreal,
  Toronto, Paris, and Austin, TX; founded 2017 on Clark Street in Montreal
  by Vincent Bronner and Nicolas Bon —
  https://montrealguardian.com/montreal-business-clark-influence/ —
  Great Place to Work Canada certified. No funding rounds found on
  Crunchbase/Tracxn/PitchBook (a targeted search for "Clark Influence
  funding" surfaced only an unrelated German insurtech confusingly also
  named "Clark," not this company). Not verified via a Canadian company
  registry (same limitation as Faulhaber). ~11-50 employees per LinkedIn.
- **AIDEM Agency** (Amsterdam, Netherlands) — https://www.aidem-agency.com —
  full-service TikTok agency, registered as Aidem Agency B.V. (Dutch KVK
  #85557137, incorporated 2022) — https://us.kompass.com/c/aidem-agency-b-v/nlc9820910/
  — grew out of a YouTube content-production venture founded 2016 by Senna
  Kost and Oscar Mooy, formalized as an independent agency in 2021, joined
  by Marwan Guedamsi in 2020 — https://www.aidem-agency.com/about-us —
  second agency in Europe to get a TikTok for Business case study —
  https://ads.tiktok.com/business/en/inspiration/aidem-agency-tiktok-success-story
  — no funding rounds found on Crunchbase/Tracxn (no dedicated profile for
  the Amsterdam entity found at all). NOT verified via a registry-level
  ownership check (Dutch UBO/beneficial-ownership data is paywalled, same
  limitation as other EU jurisdictions) -- medium confidence based on
  consistently named co-founders plus absence-of-funding-record, same
  tier as Movement Strategy/Faulhaber. First Netherlands entry in the
  agency subsector (Scooperz already covers Netherlands under
  talent_management).
- **InHype** (Dubai, UAE) — https://www.inhype.social — creator/influencer
  marketing agency for beauty, retail, and FMCG brands across the UAE and
  Saudi Arabia; founded 2016/2017 by Nour Chaar (Founder & CEO) —
  https://campaignme.com/inhype-a-next-gen-influencer-agency-for-brands/
  — Tracxn: "has not raised any funding yet." Team named specifically as
  an "agency family of 20" (Jad Gosen, Devya Ghosn among named staff),
  though LinkedIn's broader band is 11-50. No UAE company-registry
  ownership check available (no free public equivalent to UK Companies
  House found for the UAE), so confidence rests on the Tracxn signal plus
  a consistently-named founder, same tier as Faulhaber/Movement Strategy.
  Third-party revenue estimates ($1-5M/yr, algorithmic) are not used.
  First Middle East/GCC entry.
- **Block Report** (London, UK) — https://www.blockreport.uk — AI-driven
  social PR/cultural-intelligence agency founded Dec 2024 by Jack
  Colchester (ex-Wonderhood) and Chris Grimwood (ex-Iris, since departed)
  — named one of Campaign's "Eight New Agencies to Watch in 2026" —
  https://www.campaignlive.co.uk/article/eight-media-agencies-watch-2025/1900928
  — verified via UK Companies House #16112510,
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/16112510/persons-with-significant-control
  — confirms Colchester as the sole active controller, an individual
  holding 75%+ of shares and voting rights, no institutional/corporate
  entity listed.
- **IPLIX Media** (Gurugram, India) — https://iplixmedia.com — creator-economy
  company blending talent management, branded content, and creator-led
  ventures for top Indian influencers; founded 2019 by Neel Gogia,
  converted to IPLIX MEDIA LLP in 2020 with UK-based partner Jag Chima
  joining — https://yourstory.com/2022/01/iplix-media-connects-influencers-brands
  — explicit founder quote on funding: "We are in no need to raise capital
  right now, if in the future we need to then, we will enter the market to
  raise capital. We are happy where we are." — same article — corroborated
  by Tracxn: "has not raised any funding yet" —
  https://tracxn.com/d/companies/iplix/__6_VaYiDkv2X6RwllXCdOJgL6BAk1x9Ebs5Cx_YvFyHE
  — real disclosed revenue INR84 crore (~$10.1M) for FY2024-25, +95% YoY,
  163 employees, per trade press (Entrepreneur India profile —
  https://www.entrepreneur.com/en-in/social-media/behind-the-scenes-the-agency-behind-some-of-indias/432290
  ). NOT verified via India's MCA registry (LLP partner/ownership data is
  paywalled), but the explicit founder no-funding quote is the same
  evidentiary tier used for Kit/Nathan Barry and Systeme.io/Aurelien
  Amacker elsewhere in this file. net_revenue_per_head=$62,000 is derived
  from the real FY2024-25 figure divided by headcount, not a benchmark --
  notably lower than other agency entries' per-head figures, consistent
  with a larger-headcount creator-economy platform rather than a boutique
  creative agency. First India entry.
- **One Shot Group** (Milan, Italy) — https://www.oneshotgroup.it — digital
  talent/influencer marketing group (One Shot Agency manages 35+ digital
  creators, plus a streaming and a music-label unit); founded 2017 by
  Eugenio Scotto (CEO), Matteo Maffucci (Creative Director), and Benedetta
  Balestri (Managing Director), named consistently across two separate
  Forbes Italia profiles —
  https://forbes.it/2023/04/21/one-shot-group-agenzia-influencer-marketing
  and https://forbes.it/2023/11/14/benedetta-balestri-agenzia-one-shot-group-talenti-digitali
  — real disclosed revenue over EUR7M in 2022 (+30% YoY), ~40 employees
  plus the three founders, corroborated by trade press —
  https://www.adcgroup.it/adv-express/news/industry/industry/one-shot-group-chiude-il-2022-con-un-fatturato-di-oltre-7-milioni-di-euro-e-una-crescita-del-30-nello-stesso-anno-il-gruppo-si-consolida-in-quattro-unit-e-firma-la-sua-prima-joint-venture.html
  , https://www.engage.it/agenzie/one-shot-group-cresce-del-30-e-si-consolida-in-quattro-unit.aspx
  , https://www.touchpoint.news/2023/01/25/one-shot-chiude-il-2022-in-crescita-del-30-a-quota-7-milioni-di-fatturato/
  — no funding rounds or investors found in any source searched. NOT
  verified via the Italian company registry (Registro Imprese/Camera di
  Commercio ownership/shareholder data is paywalled -- same access issue
  as other Italian/French entities); confidence rests on convergent
  named-founder press coverage, same evidentiary tier as Side (Brazil) and
  NEI (Portugal). net_revenue_per_head=$175,000 in the CSV is derived from
  the real EUR7M/2022 figure divided by headcount, not a pure benchmark.
  First Italian entry.
- **Shameless Media** (Melbourne, Australia) — https://shamelessmedia.com.au
  — youth media/podcast company (lifestyle, pop culture, and
  reality-TV podcasts across five content verticals; also hosts
  third-party talent incl. Laura Henshaw and Steph Claire Smith, and
  recently launched a licensing arm, Shameless Media Studios),
  co-founded 2018 by journalists Zara McDonald and Michelle Andrews,
  who started recording on a bedroom floor. Legal entity SHAMELESS
  MEDIA PTY LTD confirmed active via the free Australian Business
  Register (https://abr.business.gov.au, ABN 22 632 743 536, VIC 3121)
  -- Australia's ASIC register requires an authenticated session and
  returned 403 as before, so this is an entity-existence check only.
  Multiple independent trade-press profiles (Radio Today, Mediaweek,
  Forbes Australia 30 Under 30, Saxton speaker-bureau bio) consistently
  describe the company as reaching eight-figure annual revenue
  "without external investment" over its eight-year history, with no
  funding round or investor found anywhere. Radio Today specifically
  cites "set to crack $10 million in revenue for FY25" per the
  co-founders; Mediaweek separately reports a 25-person Melbourne team
  (an older figure cites 15 staff, reflecting growth over time) --
  net_revenue_per_head=$400,000 is derived from that matched pair,
  though it's on the high end for this file's agency entries, plausibly
  reflecting a media/ad-sales revenue model rather than a pure services
  headcount ratio -- flagged as a modeling caveat rather than asserted
  with full confidence. Classified under agency (not creator-specific
  talent management or performance marketing) as the closest fit, same
  treatment as NØRR3 elsewhere in this file.
- **Inquivix** (Seoul, South Korea) — https://inquivix.com — digital
  marketing agency helping foreign brands enter the Korean market (and
  vice versa), founded by sole founder Joon K. Lee, who started it as
  a side hustle in 2017/2018 while still elsewhere employed. First
  South Korea entry. A Starter Story profile (originally Dec 2021,
  referenced again in 2023) quotes Lee directly and explicitly on
  funding: "I didn't borrow any loans, any debt, or capital
  investments" -- he started with his own earnings plus a small amount
  of family money ("a couple hundred bucks"), not an institutional or
  investor round. No funding round, investor, or Crunchbase/funding-
  database record found anywhere corroborating or contradicting this
  (Crunchbase's own profile lists Lee only as "Managing Director" with
  no funding data). Revenue reported at ~$110K/month (~$1.2-1.3M
  annualized) with 15 employees -- both self-reported and dated
  (2021-2023); net_revenue_per_head=$80,000 is derived from that
  matched pair. Revenue is well below this watchlist's $5M threshold,
  but included given the explicit, direct founder quote on financing
  and an 8-year independent track record (now operating regional hubs
  across South Korea, Indonesia, Singapore, the UK, the US, and
  Thailand per the company's own site) -- same standard applied to
  Publer/Subscribr/Feedalpha elsewhere in this file.

### Excluded (verified funded or acquired)
Social Soup (Melbourne, Australia -- influencer/creator marketing
agency founded 2010 by Sharyn Smith, $6.16M revenue and 32 employees
per SmartCompany's 2018 Smart50 listing) -- in 2022 Social Soup and
sister company Pollinate formed an umbrella entity, The Influence
Group, and ex-Dentsu/Mediabrands executive Henry Tajer took a
disclosed "minority but significant" equity stake in that group while
joining as CEO -- a real outside-capital event (the group was
explicitly described as "well capitalised" at the time), not an
aggregator error. Funded, not bootstrapped, since 2022.
Bombayworks AB (Stockholm, Sweden -- digital agency, founded 2007,
~33-70 employees depending on source, SEK47.5M revenue FY2025
~$4.5M) -- multiple data aggregators (Latka-style sources, Bouncewatch,
Prospeo) claim it has "never raised funding" or show no funding data,
but direct verification via the Swedish company registry (allabolag.se,
org.nr 556720-9357) shows it is part of a corporate group with parent
company Storskogen 3 Invest AB -- Storskogen Group AB (publ) is a
Nasdaq Stockholm-listed serial acquirer/permanent holding company for
SMEs, acquiring majority stakes (70-80%+ in disclosed deals) --
acquired/institutionally owned, not bootstrapped, another aggregator
"no funding" claim proven wrong by a registry check, same pattern as
IMA/SocialBee/FATJOE/Involve Asia elsewhere in this file.
Simply Zesty (Dublin, Ireland -- social media agency co-founded 2009 by
Niall Harbison and Lauren Fisher) -- took a EUR500,000 minority-stake
investment from TORA (now SPA Future Thinking) in 2010, then was
acquired by UTV Media plc in 2012 for an initial GBP1.7M plus a
deferred consideration of up to ~GBP5-6.7M -- both funded and
acquired, not bootstrapped. Fabric Social (Ireland/UK -- social-first
creative agency founded 2021 by Niall McGarry, grew from ~EUR2M to
~EUR16M revenue in 24 months) -- acquired by Publicis Groupe UK -- no
longer independent.
Calibrate (Copenhagen, Denmark -- media/performance marketing agency
founded 2020, repeatedly rated "Denmark's most independent media
agency" in MyImage surveys 2022-2025, and named alongside NØRR3 as a
peer in the "Independent Nordic Network" elsewhere in this file -- but
acquired by iO (a pan-European digital agency group) effective 1
January 2026, confirmed via iO's own press release -- no longer
independent, a useful correction given it was referenced as an
independence peer for an existing watchlist entry), TRY / TRY Opt AS
(Oslo, Norway -- "full-service media, performance, and production
agency," repeatedly named Epica's Independent Agency of the Year --
but TRY's own "about us" page discloses 60% ownership by Ferd, a large
Norwegian family investment/holding company, with the remaining 40%
employee-owned -- majority-owned by an outside institutional investor,
not bootstrapped, despite the "independent" branding referring to
independence from global ad-network holding groups rather than from
outside capital), Village Marketing (acquired, WPP), Movers+Shakers (acquired, Stagwell),
Obviously (acquired, WPP), Whalar (multiple seed rounds + 2025 round),
Viral Nation (~$198M PE, Eldridge/Maverix), Sixteenth (acquired by Whalar),
Fanbytes (VC-funded, acquired by Brainlabs), The Goat Agency (VC-funded,
acquired by WPP), Cashmere Agency (acquired, S4 Capital), Digital Voices
(acquired, PMG), Open Influence (Series A), Mediakix (acquired, Stadiumred),
Narrators (Singapore -- started with $2M initial funding per founder
Laurent Verrier's background; checked as an APAC influencer-agency
candidate but funded, not bootstrapped), Influency.me (Sao Paulo, Brazil --
2021 press release announced it "commences fundraising to accelerate
growth," so treated as funded/fundraising rather than bootstrapped;
re-checked 2026-10: confirmed to be a business division of Grupo
Comunique-se (founder/CEO Rodrigo Azevedo also runs the parent group),
not an independently-owned startup, and 2024 revenue of R$11M (~$2.1M)
is below this watchlist's $5M threshold regardless of funding status),
FLUVIP (Bogota, Colombia -- $7.87M raised over 5 rounds, Series A in 2018,
per Crunchbase), AJ Marketing (Singapore/Seoul -- Crunchbase shows seed
funding round(s) on record), Arfadia (Jakarta, Indonesia -- founded 2008
"with zero investors" per its own site, but its company-profile page now
states a co-investor/advisor joined in 2024, so it's no longer purely
bootstrapped as of that date), House of Marketers (London, UK TikTok
agency -- backed by private-equity investor Ethos Partners via a buy-out
funded with a seven-figure loan from Frontier Development Capital —
https://www.frontierdevelopmentcapital.com/news/fdc-backs-private-equity-buy-out-at-leading-tiktok-agency/
), Creative Converters (Melbourne, Australia UGC/TikTok agency founded
2020 by Noah Hunter Dorsey -- TMSPC Group (parent of Admosis Media Group)
acquired an 85% majority stake, per B&T and Campaign Brief trade coverage,
so no longer independent), Gushcloud International (Singapore -- pan-Asia
influencer/talent agency founded 2011 by Althea Lim and Vincent Ha;
Crunchbase/Tracxn show $14.5M raised over 6 rounds including a Series A,
with investors incl. YG Entertainment, Wavemaker Partners, and YDM --
checked as an APAC talent-agency candidate but funded, not bootstrapped),
Kingfluencers (Zurich, Switzerland -- Swiss market-leading influencer
agency founded 2015; Swiss Founders Fund invested, and the company was
acquired by Naoo on 14-Mar-2025 -- both funded and no longer independent),
Wowzi (Nairobi, Kenya -- creator/influencer marketplace founded 2019 by
Brian Mogeni, Mike Otieno, and Dr. Hassan Bashir; raised $3.2M total
across pre-seed and seed rounds led by 4DX Ventures, with To.org, Golden
Palm Investments, LoftyInc Capital, and others -- funded, not
bootstrapped; checked as an East Africa creator-platform candidate),
BeInfluence (Brussels, Belgium -- influencer marketing agency
co-founded by Thomas Angerer and Arthur Mylle, grew from EUR1M to EUR8M
revenue in three years per trade press -- Dealroom shows a EUR400K seed
round, funded not bootstrapped), MOCAPP (Bucharest, Romania --
influencer marketing marketplace/agency founded 2017 by Florin Grozea,
700+ influencer network across Romania/Moldova and 5 other countries)
-- Romanian press confirms a EUR200K equity-crowdfunding round via
SeedBlink (2020) and a later EUR175K bridge round from ROCA X and
Netopia Ventures -- funded, not bootstrapped.

**Inconclusive, not added (needs further diligence before re-checking):**
Mad Influence / Dutch Vibrations Solutions Pvt Ltd (Noida, India --
influencer-marketing agency founded 2018 by Gautam Madhavan, agency-
commission/ad-fee model, 60-employee fact sheet in a 2022 Storyboard18
feature and later ~36 employees per Inc42, FY25 revenue ~INR24 Cr+ per
Inc42; also runs a Dubai/MENA office opened 2021/2022) -- press
(YourStory, Storyboard18) and Tracxn both describe/label it
"bootstrapped"/"unfunded," and Madhavan is quoted as saying the
company is "completely bootstrapped," with early capital described as
a Rs 1 lakh loan from friends and family -- but Inc42's own cap-table
page (sourced from Indian regulatory filings, last filing 30 Mar 2021)
shows "investors collectively hold 41.7% equity" across "7 funding
events," alongside two other named individual shareholders besides
Madhavan (Sethumadhavan Sudharani, Manav Mehra) -- an internal
contradiction within the same database (labelled "Bootstrapped" in
one field, "41.7% investor-held" in another) that leaves it unclear
whether that 41.7% reflects genuine institutional/angel investment or
family/co-founder shareholding mislabeled as "investors" -- too
conflicting to add either way without resolving the cap-table detail
against an actual MCA/ROC filing.
Flock Indonesia (Jakarta -- independent creative agency founded 2016
by Ivan Hady Wibowo after leaving JWT Jakarta, now the holding company
for a group incl. Maleo (social), Kokako (production), and OU Design
(branding)) -- one 2016-era report describes Flock as set up to sit
inside a tech community backed by East Ventures (a VC firm), a soft
funding-adjacent signal never independently resolved either way; the
group now sits under Future Creative Network (FCN), a larger
600+-employee network, which further complicates treating it as a
single founder-controlled company. No revenue or headcount figure
found for Flock specifically (the 600+ figure is network-wide). Left
out on both the unresolved VC-community signal and the now-complex
group structure. The Bond (Latin America, HQ unstated -- talent/
business-management agency for content creators, founded by partners
Alejandra Martinez, Arantxa Lopez, and Jackeline Aguirre per a Forbes
Mexico piece) -- the only coverage found is labeled sponsored content
("Infomercial | Conteudo Patrocinado"), with no revenue, funding, or
employee figures of any kind, and a name-collision risk (other,
clearly-unrelated companies share the generic "Bond" name on
Crunchbase). Left out on data-availability and source-reliability
grounds. WeTalkSound (Lagos, Nigeria -- media/creative agency and
community spanning music, design, and events, co-founded 2016 by
Dolapo Amusat with Dunsin Bankole as co-founder/head of operations,
reaching 400K-500K followers across platforms) -- a direct founder
quote ("We had no funding, so everything was bootstrapped") confirms
bootstrapped origins, but a more recent profile has Bankole saying the
company is "actively exploring investment from VCs with a track record
in the creative industry" -- an active-fundraising signal, the same
disqualifying pattern used for Publifyer/Influency.me elsewhere in
this file, even though no round has closed yet. No revenue figure
found either way. Left out on both the in-progress fundraising signal
and the lack of financial data; worth rechecking only if it stays
independent.
Upeo Talent Agency (Nairobi, Kenya -- East African talent management and
creative consultancy founded 2016 by Mike Mutenyo, representing
musicians, actors, and content creators across 10+ African markets) -- no
funding, revenue, or headcount information found anywhere; genuinely
unknown funding status rather than confirmed bootstrapped. GO2JUMP
(Barcelona/Madrid, Spain -- general digital marketing agency, Google/
HubSpot/Meta partner, founded 2008) -- no founder name found to check
against any registry, and it reads as a generalist digital-marketing shop
(SEO/PPC/CRO/web analytics) rather than a creator-economy-specific
business, so it doesn't clearly fit this watchlist's scope even before
funding status is considered. Vibrander (Cordoba, Argentina -- performance/"brandformance" marketing
agency founded 2019 by Tatiana Morozovsky and Giuliano Flesler, ~22-25
people, 40-50+ clients, first Great Place to Work-certified performance
agency in Cordoba) -- no funding announcement found either way, and no
explicit founder no-VC statement; also no managed-ad-spend or revenue
figure disclosed anywhere, so even if bootstrapped status were confirmed
there's no real number to feed the performance_marketing model. Left out
on both evidentiary and data-availability grounds. Zulu Alpha Kilo
(Toronto, Canada -- independent creative/advertising agency founded
~2008 by Zak Mroueh, ~140-200 staff across Toronto, Vancouver, and a
New York office; WARC Effective 100-ranked, multiple Strategy Agency
of the Year Silvers and an Ad Age 2024 Standout Agency listing) --
repeatedly and consistently described as "vehemently independent" by
trade press (LBB, Strategy Online, The Drum) across more than a
decade, and no funding round, investor, or private-equity record found
anywhere despite real scale and major-brand client work; CB Insights
even lists the firm on an "investor" page (consistent with its 2021
equity stake taken in client Consonant Skin + Care), not as a company
that received investment. SEC EDGAR full-text search for "Zulu Alpha
Kilo" returns zero Form D hits. However, no explicit founder quote
denying outside funding was found (only third-party "independent"
framing), and critically no revenue figure of any kind was found
anywhere despite extensive trade-press coverage -- only a "revenue
grew 42% YoY" (2023) data point with no base figure. Left out for now
on the missing-absolute-revenue-figure gap even though the
funding-independence signal is unusually strong; worth re-adding if a
billings/revenue figure surfaces (Ad Age/Adweek agency report cards
would be the next place to check). Purple Path (Vienna, Austria --
outsourced/fractional-CMO marketing business founded by Irish
entrepreneur Andy Culligan) -- founder describes it as funded by a
EUR700,000 founders' own investment and growing organically with no
outside investors, but revenue (EUR500K in Q1 2025, trending toward
~EUR1M for the year) is far below this watchlist's $5M threshold.
Hashtag South Africa (Rosebank, Johannesburg -- social media agency
founded by Conrad Travis David, started with a R100 budget) -- only
~5 employees per a Bizcommunity listing, no revenue figure found
anywhere, and the most substantive press coverage is a decade old
(2014-2018); left out on data-availability/staleness grounds. AdUnion
(Melbourne, Australia -- independent streaming/TV media agency with a
proprietary ad-tech attribution platform, co-founded ~2015/2016 by
Adam Shalagin and Robert Ong, 10-year anniversary in 2025) --
repeatedly described as "independent" across multiple Australian
trade outlets (AdNews, B&T, Mediaweek), with no funding round found
anywhere (ZoomInfo shows no funding data). Verified growth rankings:
#31 on Deloitte's 2025 Technology Fast 50, #26 on AFR's 2025 Fast 100,
#8 (top media agency) on SmartCompany's Smart50. The only real
revenue figure found is dated: SmartCompany's 2021 Smart50 profile put
it at AU$3.3M (FY2020-21, ~$2.2M USD at the time) -- below this
watchlist's threshold on that figure alone. A May 2026 AdNews piece
says the agency has "tripled revenue since 2023," but gives no 2023
base figure, so the current absolute revenue can't be pinned down
without extrapolating/guessing. Left out on this gap rather than
estimating; worth revisiting if a current AU$ figure or ASIC filing
surfaces. Thompson Spencer Group (Auckland, New Zealand -- independent
creative/media agency formed March 2025 when Thompson Spencer, grown
from Wendy Thompson's 2016 Socialites, merged with Reason) --
consistently described as one of NZ's largest independent agency
groups, but no revenue figure or ownership/equity-split detail was
found for either the pre-merger or combined entity, and a "merger"
between two agencies is a different structure than this file's usual
founder-controlled single company, so it isn't clear the combined
entity is a clean fit for a single CSV row even if revenue surfaces.

**Inconclusive, not added (needs further diligence before re-checking):**
Stride Social (Worthing, UK influencer agency co-founded by Alex Hendy and
Ollie Kitson) -- UK Companies House (#14198728) shows both founders held
PSC status only until 13 Oct 2025, when it was replaced by a filed
statement of "no registrable person"; critically, a Singapore entity,
"Stride Global Holdings Pte. Ltd.", held 75%+ control immediately before
that change. Unclear whether this Singapore holding company is itself
wholly founder-owned (a common tax-structuring move) or represents
outside/institutional capital -- no funding announcement was found either
way. Left out rather than guessed; a future run could try to trace
Stride Global Holdings Pte. Ltd.'s own ownership via Singapore's ACRA
(previously found to require paid access) or a founder interview that
addresses the Singapore entity directly. Minimalist Agency (Mexico City --
performance/influencer marketing agency founded 2015 by CEO Alexis
Soubran, described in press only as "one of Mexico's leading independent
digital agencies") -- "independent" here reads as ad-industry shorthand
for "not part of a holding network" (WPP/Omnicom/etc.) rather than a
funding claim, no explicit no-VC statement or revenue/headcount figure
found anywhere, and Tracxn's page returned 403/blocked -- left out for
insufficient evidence rather than guessed either way. Curve (Tromso/Oslo,
Norway -- performance marketing agency founded 2023 by Sivert Ridderseth
and Alex Andreessen, paid-per-performance model across Meta/Google/
Snapchat/TikTok for Scandinavian B2C brands) -- no funding confirmation
either way was found (Crunchbase/PitchBook/Dealroom pages didn't resolve
to usable content), and the company's own materials gave conflicting
managed-ad-spend figures across sources (one said "over 1.5 million EUR
monthly," another said "15 million EUR" -- a 10x discrepancy). Using the
more conservative, primary-source figure (EUR1.5M/month = EUR18M/year)
against a typical performance-marketing fee rate doesn't clearly clear
the $5M threshold either. Left out on both funding-ambiguity and
data-quality grounds; a future run could revisit once the company (very
new, founded 2023) has more third-party coverage. Mad Influence (Noida,
India, with a Dubai/MENA office since 2021 -- influencer marketing/social
agency founded 2018 by Gautam Madhavan, grew from launch capital of just
Rs 1 lakh (~$1,200) to reported monthly revenue of Rs 50 lakh-2 crore in
2019-2020 and ~60 employees; average client ticket size ~$100K/month at a
reported 25-30% agency margin) -- strong bootstrap origin story but no
explicit "no outside funding" statement found, and the company's legal
entity couldn't be pinned down on India's MCA registry (several
similarly-named but unrelated "Mad ___ Private Limited" companies turned
up instead) to check for institutional shareholders the way Companies
House/NZ/French registries have been used elsewhere. Left out on
verification-gap grounds, not a funding concern -- worth revisiting if a
clear MCA company name or CIN surfaces. Creatorbuzz (B2B/LinkedIn
influencer marketing agency founded by Vin Matano, a part-time LinkedIn
creator turned agency owner) -- only source is a Cannes Lions speaker
bio self-describing it as a "7-figure" agency; no funding statement, no
fee/revenue breakdown, and no registry or EDGAR check attempted since
the entity name/location weren't established. Left out on
data-reliability grounds -- a single self-reported bio line isn't enough
to verify either bootstrapped status or threshold-clearing revenue. The
Wishly Group (Canada -- B2B/LinkedIn creator-brand matchmaking agency,
founded 2022, 25+ creators repped, 80+ campaigns/month) -- a
third-party estimate puts revenue "under $5M" (i.e. likely below
threshold on its face), and two different CB Insights/VCBacked funding
entries (a $0.4M pre-seed and a $800K seed) could not be confidently
matched to this company versus a similarly-named, unrelated "WISHLYapp"
community platform. Left out on both revenue-threshold and
entity-confusion grounds. Khosh Fkra Media (Manama, Bahrain -- social
media/content agency co-founded by Bader Almadaifa, Abdulla Ahmadi, and
Wasan Yousif, started as a podcast about Bahraini entrepreneurs before
pivoting into brand-deal/social-management work for banks, malls,
restaurants, and startups; expanded to Qatar and recently Riyadh) -- an
AGSIW profile covers the founders' origin story in detail but gives no
revenue figure, employee count, or funding statement either way, and no
company-registry filing was located for a Bahrain-registered entity under
this name. Left out purely for lack of any financial data to evaluate,
not a funding concern -- worth revisiting if a revenue figure or Bahrain
commercial-registration record surfaces. Creator Match (US, city/state
unstated -- B2B creator-marketing agency placing LinkedIn/B2B creators
with brands incl. Anthropic, Notion, HubSpot, founded ~June 2024 by AJ
Eckstein after leaving Accenture) -- a HubSpot founder-profile piece
headlines it as "bootstrapping... to eight figures in spend" and notes
Eckstein "didn't pay himself a salary for the first year," but the body
never states "no investors" or "bootstrapped" outright, and gives no
company revenue/fee figure at all -- only spend facilitated ("$1M in
LinkedIn creator payouts" in a week) and a team size ("more than 40" in
two years), neither of which is revenue. No legal entity name or HQ
location found, so no state-registry or EDGAR check was possible. Left
out for lack of any real revenue figure or a clean bootstrapped
statement, not a funding concern -- same data-reliability gap as
Creatorbuzz elsewhere in this file. Unlocked Branding Group (US/UK/
Netherlands/UAE presence -- influencer-marketing/branding agency
founded by Jessica Henig, ~7 years old, women-owned) -- an Influencity
editorial says it expanded into multiple markets "without relying on
external investment," but no revenue figure, employee count, or legal
entity name was found anywhere searched (name collisions with several
unrelated "Unlock(ed)"-named companies on ZoomInfo/Latka/Dealroom
complicated the search further). Left out for lack of any financial
data to evaluate. The Arab Influencer Agency (Dubai, UAE -- MENA
talent/influencer agency founded 2022 by CEO Imane Hmile, described as
focusing on marketing strategy and measurable outcomes rather than
traditional bookings/fees) -- the only financial data found is from a
single data-aggregator (Prospeo): ~$171K estimated annual revenue,
1-10 employees, and a "never raised funding" claim, none of which is a
company disclosure or independently corroborated. Left out on both
revenue-threshold (well below $5M even if the estimate is roughly
right) and single-weak-aggregator-sourcing grounds. Stay Viral (San
Diego, US -- TikTok Shop creator-coaching program + agency division +
proprietary brand-marketplace app, co-founded by Ryan Rigney and a
creator known only as "Michael") -- the only source found is a single
company-supplied press release (IPS News/Evertise, Mar 2026) stating
the founders "co-founded Stay Viral without outside funding or
investors," but it gives no actual company revenue/fee figure (the
"$20M in tracked TikTok Shop sales" and "$500K/month... for partner
brands" figures are client GMV/brand revenue, not Stay Viral's own
income), no legal entity name, founding date, or team size. Left out
for lack of any real financial data or independent sourcing -- same
promotional-single-source gap as Creator Match/Unlocked Branding
Group elsewhere in this file. Expand Co-Lab (US -- creator-led
influencer-marketing agency/consultancy, does not represent talent or
take creator commissions, works with a creator group on consulting/
ideation instead, founded by Natalie Marshall aka "Corporate Natalie,"
launched per an April 2026 Fortune profile) -- Fortune reports Marshall
"declined to share revenue or income," and no funding/bootstrapped
statement either way was found in any source; a secondary aggregator's
3-staff figure is unverified. Left out for lack of any financial data
to evaluate, not a funding concern.

## Software

- **SARAL** (Mumbai, India) — https://www.getsaral.com — influencer
  marketing SaaS platform (InfluencerOS) for ecommerce/DTC brands,
  sole founder Yash Chavan (first paying customer Dec 2022). In a
  Sept 2023 GetLatka founder interview, when asked "So you still
  have a 100% today?" Chavan directly confirmed "Correct," describing
  himself as solo founder and saying he didn't want to "go to a VC
  route." Net Influencer (citing a Medianews4U company report)
  independently covers the company as a "bootstrapped
  software-as-a-service startup" that surpassed $1.2M in revenue for
  FY2023-24, quoting Chavan: "Surpassing $1 million in revenue while
  remaining bootstrapped speaks volumes..." Added as a sub-threshold
  case given the direct founder confirmation plus independent press
  corroboration. Customer/revenue figures are inconsistent across
  sources and dates (GetLatka's Sept 2023 snapshot of $34K/mo and 103
  customers vs. the later $1.2M/year figure, and GetLatka itself
  flags its numbers as a historical snapshot, not current) so
  customers/arpu are left blank. First India software entry.

- **Scope** (Stockholm, Sweden) — https://scopeapp.io — influencer
  marketing/management SaaS platform (helps brands and agencies
  discover influencers, manage campaigns, and track performance),
  founded 2018 by co-founders Sebastian Linden and Paiame Shalalvand.
  Two independent Nordic-startup directory/job-board sources
  (TheHub.io, a well-known Nordic startup database, and a Hyper
  Island job listing) both separately describe the company as
  "bootstrapped" with "no venture capital" and "profitable early,
  backed by our customers." Cross-checked Crunchbase/CB Insights: the
  correct "Scope" entity (crunchbase.com/organization/scope-5d6f,
  matched by business description) shows no usable funding data
  (placeholder/empty financials); two other same-named "Scope"
  companies (a Zurich content-marketing firm with a trivial $10K
  raised, and an unrelated 2023-founded Swedish startup at scopes.se)
  were checked and ruled out as name collisions. No independent press
  coverage was found confirming the bootstrapped claim -- this rests
  on two mutually-consistent directory/self-reported sources plus a
  clean funding-database check rather than this file's stronger
  tiers, flagged explicitly. First Sweden entry. No revenue, customer
  count, or ARPU figures found, so all financial-driver fields are
  left blank.

- **Nestuge** (Nigeria) — https://nestuge.com — monetization/
  marketplace platform for digital creators, experts, and coaches
  (creators build "nests" -- courses, masterclasses, paid communities,
  ebooks, consulting -- with Telegram/Zoom/Google Meet integrations
  and automated buyer/community-join follow-ups); idea conceived by
  co-founder/CEO Nelson Eze in 2021, built 2022, officially launched
  2023, with co-founders Ruth Okoli and Jude Enete. Techpoint Africa
  (an established, independent Nigerian tech outlet used elsewhere in
  this file) directly quotes the company (July 2025): "With no
  external funding -- apart from contributions from friends and
  family -- and a lean five-person team, Nestuge had to be creative
  with marketing," and separately quotes Eze saying fundraising
  "hasn't been a priority" though "not off the table" -- an explicit,
  attributable no-institutional-funding statement. No funding round
  found in any further search. Revenue model is commission-based
  (3.9% local / 7.5% international payments) plus usage-based
  automation fees, but no company-earned revenue figure was ever
  disclosed; the widely-cited "paid out over 500 million naira
  (~$326K) to 7,000+ active creators" figure (and a separately
  reported ~$5-6.5M lifetime figure by 2026) is creator payout/
  transaction volume -- explicitly NOT the company's own revenue per
  the source itself -- so none of the financial-driver fields are
  populated from it.

- **EzyCourse** (Sylhet, Bangladesh) — https://ezycourse.com —
  course-hosting/creator-monetization SaaS platform (online courses,
  memberships, digital/physical products, coaching, communities;
  positioned against Kajabi/Thinkific), founded by Md Sadek Hossain,
  development begun 2020 after frustration with existing course
  platforms while trying to launch his own YouTube channel; initially
  funded entirely by the founder's own Fiverr freelance income before
  the product became self-sustaining. The Financial Express
  (Bangladesh's dedicated English-language business daily, Aug 2025
  profile) reports the company "bootstrapped... to seven figures
  without a single dollar of outside funding," trailing-twelve-month
  revenue having "crossed US$1.5 million" as of the article, and
  1,800+ active creators on the platform. This watchlist's first
  Bangladesh entry -- sourcing rests on a single dedicated-outlet
  interview (no second independent corroborating article found; a
  Dhaka Tribune piece that may be relevant 403'd on fetch), flagged
  explicitly per this file's single-source caution, though the outlet
  is a genuine business-news publication rather than a promotional
  aggregator and the figures given are specific and internally
  consistent. No US EDGAR entity found ("EzyCourse," "EzyCourse Inc,"
  "EzyCourse LLC" all zero hits). Revenue (~$1.5M) is below the $5M
  threshold; included on sub-threshold-inclusion precedent (Publer,
  Feedalpha, Selar, TuManag3r, Vidovo). No clean customers x arpu pair
  disclosed, so those fields are left blank rather than guessed.
- **Postiz** (Hong Kong/Delaware, solo-founder) — https://postiz.com —
  open-source AI-agentic social-media scheduling/publishing platform
  (30+ channels, MCP server for AI-agent-driven posting, AI text/
  image/video generation, analytics), founded by solo operator Nevo
  David, open-sourced Sept 2024. Legal entities per postiz.com's own
  Terms of Service: Gitroom Limited (Hong Kong) and Gitroom LLC
  (Delaware), stated to be "under common ownership" -- read as the
  founder's own holding structure (solo founder, no team, per every
  source checked) rather than an external investor's entity, though
  this wasn't independently traced the way UK/Spain PSC filings have
  been elsewhere. An unusually well-documented, continuous 18+ month
  public revenue trail directly from the founder's own dev.to/Indie
  Hackers posts and third-party case studies: $700/mo, then $14.2K/mo
  (2025), $21K MRR (Mar 2026), $80K (Apr 2026, ~$960K ARR per ARR
  Club), $118K (Jun 2026), $145K MRR with "$2M ARR days away" (per
  Superframeworks, announced Jul 2, 2026), $400K+ MRR (per ARR Club,
  mid-Nov 2026), and two independent, closely-dated Nov 2026
  convergent figures: ARR Club's "Postiz Hit $5M ARR, Adding $2M in a
  Month, Fully Bootstrapped" (dated Nov 24, 2026) and Solo Business
  Hub's Stripe-data-verified $446,739 MRR as of Nov 20, 2026 (=
  ~$5.36M annualized). Every source consistently describes the
  company as bootstrapped/solo-founder/no outside funding throughout,
  though no single fetched page carries a direct founder quote using
  the exact words "no VC" or "never raised" -- the strongest signal is
  an 18-month continuous public revenue-blogging trail that never once
  mentions a funding round. This tool's own SEC EDGAR full-text Form D
  search for "Postiz," "Gitroom," "Gitroom LLC," and "Gitroom Limited"
  returns zero hits across all four name variants. Over 13,000 paying
  subscribers and 40,000+ GitHub stars per ARR Club (Nov 2026).
  Included as the first watchlist entry whose own reported revenue
  clears the $5M threshold outright (not a sub-threshold-precedent
  case); no clean customers x arpu pair disclosed as a matched figure
  (the $29/mo entry price is a starting tier, not a blended ARPU), so
  those CSV fields are left blank rather than back-calculated.
- **Vidovo** (Boston, US) — https://vidovo.com — UGC (user-generated-
  content) creator-marketplace platform connecting DTC/retail brands
  with a vetted creator network (10,000+ creators, campaigns from
  $10K) to produce ad content for paid social, founded July 2023 by
  then-19-year-old Elijah Khasabo after an earlier failed "tech
  agency" attempt. Multiple independent profiles (Starter Story direct
  interview, Sept 2025; Black Enterprise, citing a Fortune revenue
  projection; NetInfluencer; several podcasts) consistently describe
  the company as bootstrapped and built by "focusing first on
  creators instead of chasing investors" -- a repeated framing across
  outlets, though none quote an explicit "declined VC" statement in
  those exact words. This tool's own SEC EDGAR full-text search for
  "Vidovo," "Vidovo Inc," and "Vidovo LLC" (Form D filter) returns
  zero hits across all three name variants, consistent with no US
  securities offering on record. Revenue figures are self-reported
  and not fully consistent: Starter Story cites $83,333/month
  alongside the founder's own forecast of "$1M in revenue" for the
  year; a separate Fortune projection (via Black Enterprise)
  independently cites a $1M milestone for 2025 -- two separately-
  sourced figures converging on roughly the same ballpark, though
  both below this watchlist's $5M threshold. Included given the
  unusually consistent multi-source bootstrapped framing and
  converging (if unaudited) revenue figures, consistent with the
  sub-threshold-inclusion precedent used elsewhere (Publer, Feedalpha,
  Selar, TuManag3r). No clean customers x arpu pair disclosed, so
  those fields are left blank rather than guessed.
- **Submagic** (Paris, France) — https://www.submagic.co — AI-powered
  video editing/auto-captioning SaaS for short-form video creators
  (YouTube Shorts, TikTok, Reels), founded May 2023 by David Zitoun
  (CEO) and Tsi-Fei Chan (CTO). Legal entity TURBO STUDIO SAS (RCS
  Paris 953 440 716) -- president is Netanext Ltd, a UK company
  confirmed via UK Companies House to be wholly controlled by David
  Zitoun himself (he and ex-co-founder Alex Baudin are the only two
  persons with significant control, both individuals, French
  nationals -- no corporate/institutional PSC at any point in that
  company's history) —
  https://find-and-update.company-information.service.gov.uk/company/11959235/persons-with-significant-control
  Multiple founder interviews (Latka, Founderpath, Baremetrics
  "Founder Chats") consistently and explicitly describe the company
  as bootstrapped with "$0 in outside funding." One weak,
  uncorroborated directory listing (ToolDirectory.ai) claims a ~$4M
  seed round, but no other source -- including dedicated trackers
  (AIWiki, Neuronfeed) that explicitly checked -- found any
  institutional funding record; treated as a likely aggregator error,
  same pattern as other such mismatches elsewhere in this file. Noted
  transparently: societe.com shows Turbo Studio SAS's share capital
  increased sharply in 2026 (EUR1,000 to EUR50,635.10, per a June 2026
  legal filing/BODACC announcement) -- the beneficial-owners register
  is paywalled so the destination of the new shares couldn't be
  confirmed, but with Netanext Ltd remaining the sole listed
  president and no new PSC shown, this reads more like an internal/
  founder-level recapitalization than an institutional round; flagged
  as a verification caveat rather than a disqualifying finding.
  Revenue reported at ~$8M ARR (mid-2025, founder interview);
  employees 10-13 depending on source (12 used as midpoint) -- clears
  this watchlist's $5M threshold if the figure holds, though it is
  founder-self-reported rather than independently audited. No clean
  paying-customer count disclosed (press cites 4M+ total users,
  including free tier), so customers/arpu left blank.
- **Revid.ai** (Paris, France) — https://revid.ai — AI short-form
  video generation tool for creators (originally launched as
  Typeframes, a text-to-product-video tool, acquired by holding
  company TMAKER in Sept 2023 and rebranded revid.ai), founded/
  operated by Tibo (Thibault) Louis-Lucas (CEO) and Nicolas Coutureau
  (CTO). Louis-Lucas previously co-founded Tweet Hunter and Taplio,
  sold to Lempire for $10M+, then started TMAKER as a bootstrapped
  multi-product studio funded from that personal exit rather than
  outside capital. The company's own official "AI instructions" page
  explicitly self-describes as "an independent software company
  based in Paris, France." Both Latka and Dealroom list $0/no known
  external funding. Revenue figures conflict sharply by source:
  Latka's own (weaker, aggregator) estimate is ~$440K/year (July
  2025, 4-person team) -- below this watchlist's threshold -- while
  Peter Yang's "Creator Economy" newsletter (a dedicated, reasonably
  credible industry publication, interviewing Louis-Lucas directly)
  attributes a chart caption to him stating Revid "alone does
  $600K+/month" (~$7.2M/year), roughly 60% of his ~$1M+/month
  five-product portfolio -- which would clear the threshold outright.
  Given the direct-interview sourcing, the higher figure is treated
  as more credible than the generic aggregator estimate, but the
  discrepancy is flagged transparently rather than resolved; couldn't
  locate the exact operating entity's SIREN via INSEE/Infogreffe to
  cross-check independently. No clean customer/ARPU pair disclosed,
  so those fields are left blank.
- **Kit (formerly ConvertKit)** — https://kit.com — founder Nathan Barry:
  never raised VC — https://yaro.blog/nathan-barry-vc10/ — revenue growth
  history — https://startupgtm.substack.com/p/convertkit-now-kit-growth-story-how
- **Buffer** — https://buffer.com — bought back all outside investor equity
  — https://buffer.com/resources/buying-out-investors/ — ~$22.7M ARR /
  67,000 customers (2025, aggregated from Tracxn/Buffer reporting)
- **Gumroad** — https://gumroad.com — founder described buying back investor
  equity, paying $5.34M shareholder dividend — https://sahillavingia.com/dividends
  — Q2 2023 revenue $5.29M/quarter — https://x.com/shl/status/1690330199055896576
  — **correction found by this tool's own Form D check**: EDGAR shows
  Gumroad, Inc. (CIK 1532978) filed a real equity Form D on 2024-03-04
  ($2,136,975 offering, fully sold, "Other Technology" industry group) and
  another on 2023-06-16 -- both post-dating the "bought back investors"
  narrative. Kept in the watchlist as a demonstration of the funding check
  catching something the qualitative research alone would have missed;
  should not be treated as a confirmed-bootstrapped company without further
  diligence on what those 2023/2024 raises were.
- **Ghost** — https://ghost.org — nonprofit Ghost Foundation, funded via
  2013 Kickstarter after 2x YC rejection; crossed $10M ARR per founder —
  https://x.com/JohnONolan/status/2029195753428758756
- **Buttondown** (Seattle, US) — https://buttondown.com — newsletter/
  email-list SaaS for independent writers/creators, founded 2017 by
  Justin Duke (ex-Stripe) as a side project. SEC EDGAR full-text Form D
  search for "Buttondown"/"Buttondown Inc"/"Buttondown LLC" returns
  zero hits. The Open Source Pledge's profile of the company, written
  by veteran tech journalist Greg Kumparak (July 2025), states the
  team "has grown to a half-dozen-or-so full time employees, but they
  still haven't raised venture capital -- and not for lack of outside
  interest" — https://opensourcepledge.com/blog/story-of-buttondown/
  — an explicit, named-journalist no-VC claim, stronger than a bare
  aggregator label. Duke has separately described the business as
  "fully bootstrapped, profitable" at roughly $1M ARR in Indie Hackers/
  Indie Bites podcast interviews — https://www.indiehackers.com/post/eL15KZvm2ax20BtiM5i8
  — broadly consistent with an earlier $75K/month ($900K annualized)
  figure via Starter Story — https://www.starterstory.com/stories/buttondown
  — Buttondown's own 2026 year-in-review cites 20,000+ users and 50M+
  emails sent but no revenue figure — https://buttondown.com/blog/2026
  — Revenue (~$1M ARR) is below this watchlist's $5M threshold;
  included on the sub-threshold-inclusion precedent (Vidovo, EzyCourse,
  Faved) given the named-journalist no-VC statement plus the clean
  EDGAR result. No legal entity name or current HQ confirmed beyond
  Duke's Seattle origin story, so this is not registry-verified like
  the UK PSC-tier entries -- financial-driver fields left blank.
- **Kunfupay** (Murcia, Spain, Delaware-incorporated) — https://www.kunfupay.com
  — founded 2022 by Ruben Romero; press quote: "ha crecido... de forma
  completamente organica, sin recurrir a financiacion externa" —
  https://ecosistemastartup.com/kunfupay-un-millon-al-mes-sin-inversion-externa/
  — ~EUR1M/month revenue, 2,000+ creators, though US funds have since
  shown interest — https://www.cantabriaeconomica.com/patrocinado/informacion-al-dia/kunfupay-la-startup-espanola-que-factura-un-millon-de-euros-al-mes-sin-inversion-capta-la-atencion-de-fondos-estadounidenses/
  — SEC EDGAR full-text search for "Kunfupay"/"Kunfu" (with Form D
  filter) returns zero hits, consistent with no US securities offering
  to date.
- **Senja** (London, UK) — https://senja.io — co-founded 2023 by Olly
  Meakings and Wilson Wilson, who met via X's #buildinpublic community —
  https://support.senja.io/who-created-senja-9kqxi — explicitly
  self-described as bootstrapped, $0 external funding and ~$800K ARR per
  https://getlatka.com/companies/senja.io — verified via UK Companies
  House (Senja Proof Ltd, #14609789), persons-with-significant-control
  filing —
  https://find-and-update.company-information.service.gov.uk/company/14609789/persons-with-significant-control
  — confirms Oliver Dominic Meakings and Nnani Wilson Wilson (ceased June
  2025) as the only controllers, both individuals, no institutional
  entity listed.
- **Subscribr** — https://subscribr.ai — AI scriptwriting/ideation
  platform built exclusively for YouTube creators; founder Gil Hildebrand
  ran it solo for ~1.5 years before a co-founder joined, explicitly chose
  "the path of not taking VC money," bootstrapped from $0 plus a $20K
  customer pre-launch presale (not equity) —
  https://startupfounderstories.com/stories/gil-hildebrand-subscribr-10k-mrr
  — reached $1M in annual revenue within 18 months of launch with 4,000+
  paying customers — https://www.thestartupstorys.com/2026/03/gil-hildebrands-subscribr-story.html
  — this tool's own SEC EDGAR full-text search for "Subscribr" returns
  zero Form D filings. customers=4,000 and arpu=$250 are both derived
  from the two independently disclosed figures above, not a benchmark
  guess. Likely below the $5M qualifying threshold at current scale, but
  included given the unusually clean, explicit-founder-quote sourcing.
- **Flodesk** — https://flodesk.com — founders rejected by YC, self-funded
  with ~$90k savings, now ~$36-37M ARR — https://www.inc.com/jennifer-conrad/she-was-rejected-by-y-combinator-bootstrapped-startup-36-million-arr-flodesk/91278173
  — growth detail — https://www.indiehackers.com/post/tech/growing-a-fully-bootstrapped-email-marketing-platform-to-37m-arr-yEzvbRhw1NFn0lHedTWu
- **Systeme.io** (France) — https://systeme.io — "has not raised any
  funding yet," founder Aurelien Amacker bootstrapped from personal course
  sales — https://yaro.blog/aurelien-amacker/ — $20.1M ARR (2024), up from
  $8M (2023) — https://getlatka.com/companies/systemeio
- **Subs (Subco Group)** (UK) — https://subs.com — creator subscription
  platform launched May 2025 by Tim Stokely, founder of OnlyFans —
  https://en.wikipedia.org/wiki/Subs.com — verified via UK Companies
  House #14818102: officers filing confirms Timothy Christopher Stokely
  and Guy Robert Stokely as directors —
  https://find-and-update.company-information.service.gov.uk/company/14818102/officers
  — persons-with-significant-control filing confirms Timothy Christopher
  Stokely as sole controller, an individual holding 75%+ of shares and
  voting rights, no institutional/corporate entity listed —
  https://find-and-update.company-information.service.gov.uk/company/14818102/persons-with-significant-control
- **Payhip** (London, UK) — https://payhip.com — digital-product storefront
  for creators (courses, downloads, memberships, 5%/2%/0% fee tiers by
  plan); founded 2012/2013 by brothers Abshir ("Abs") and Kahin Farah.
  Verified via UK Companies House: Payhip Ltd (#08386910)
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/08386910/persons-with-significant-control
  — confirms both brothers as the only controllers, each an individual
  holding 25-50% of shares/voting rights; the related Payhip Holdings Ltd
  (#16772931) —
  https://find-and-update.company-information.service.gov.uk/company/16772931/persons-with-significant-control
  — is wholly controlled by Kahin Farah (75%+), no institutional/corporate
  PSC anywhere in the structure. Third-party aggregator revenue/headcount
  figures (~$14.2M revenue, 152-164 employees) conflict sharply with
  LinkedIn's own 2-10 employee count and are not disclosed by the company
  -- treated as unreliable, so customers/arpu left blank rather than
  guessed. Fourth UK software entry.
- **Publer** (Tirana, Albania) — https://publer.com — social media
  scheduling/management SaaS (Instagram, Facebook, X, LinkedIn, YouTube,
  TikTok, Pinterest, etc.), founded by sole founder Ervin Kalemi -- began
  2012 as a side project automating Facebook updates for his family's
  travel agency (Kalemi Travel & Tours), formally established as a
  company in 2017. First Albania entry. Publer's own first-party blog
  post (Oct 2025, "How Publer Went from $0 to $3M ARR and Almost Died
  (Twice) Along the Way") states the company reached $3M ARR after a
  13-year journey that twice nearly ended in bankruptcy, explicitly
  framed as self-funded throughout; a Starter Story breakdown and an
  Indie Hackers interview both independently corroborate the
  no-outside-funding framing. No funding round, investor, or
  Crunchbase/CB Insights record found anywhere; the only partnership
  found (AppSumo) is a lifetime-deal reseller/distribution channel, not
  equity investment. Could not locate the entity on Albania's QKB
  national business registry (the product name doesn't appear to match
  the registered company name, and QKB's search tool isn't indexable by
  this tool), so this is an absence-of-funding-record +
  explicit-founder-statement verification tier, not a registry-verified
  check -- same tier as Kunfupay elsewhere in this file. customers=13,300
  and arpu=~$180 are derived from a matched Latka FY2024 pair
  ($2.4M revenue / 13,300 customers), not guessed; Publer's own later
  blog post independently reports ARR had grown further to ~$3M by Oct
  2025, not reflected in the modeled figure since a matching current
  customer count wasn't found. Either revenue figure is below this
  watchlist's $5M qualifying threshold, but included given the
  unusually clean, multi-source, first-party founder sourcing and 13-year
  independent track record -- same standard applied to Subscribr
  elsewhere in this file.
- **Sked Social** (Melbourne, Australia) — https://skedsocial.com —
  social media scheduling/approvals platform for in-house teams and
  agencies, built by solo founder Hugh Stephens starting 2013/2014
  (originally Schedugram, renamed after adding Facebook scheduling),
  bootstrapped from his existing social-media consultancy's (Dialogue
  Consulting) revenue. Operating entity Dialogue Consulting Pty Ltd
  confirmed active via the free Australian Business Register
  (https://abr.business.gov.au, ABN 29 153 007 259, VIC) -- Australia's
  ASIC register (directors/shareholders) requires an authenticated
  session and returned 403 as before, so this is an entity-existence
  check only, not an ownership/PSC-equivalent confirmation. No funding
  rounds found on CB Insights/Crunchbase/Tracxn. Two independent
  third-party sources (Latka, Starter Story) both describe it as
  self-funded/bootstrapped, though they conflict on figures: Latka
  reports $10.1M revenue (2024)/~23 employees; Starter Story reports
  ~$6M annualized. "10,000+ marketers" use the platform (Qantas, IHG,
  Accor) but isn't a clean paying-customer count, so customers/arpu left
  blank. First Australia entry.
- **Hopper HQ** (London/Birmingham, UK) — https://www.hopperhq.com —
  social media scheduling/content-planning SaaS (Instagram, Facebook, X,
  LinkedIn, YouTube, TikTok, Pinterest), founded 20 March 2015 by Dr
  Michael Bandar and James Vardy as an Instagram-only scheduler before
  expanding to other platforms. Verified via UK Companies House: HOPPER
  HQ LTD (#09501144), active, zero registered charges —
  https://find-and-update.company-information.service.gov.uk/company/09501144/charges
  — and its sole persons-with-significant-control entry is TURN PARTNERS
  LIMITED (#08523187), itself wholly owned by the same two individuals
  (Bandar 75%+, Vardy 25-50% until his Dec 2024 resignation as a Hopper
  HQ director) —
  https://find-and-update.company-information.service.gov.uk/company/09501144/persons-with-significant-control
  https://find-and-update.company-information.service.gov.uk/company/08523187/persons-with-significant-control
  — a clean founder-ownership chain with no institutional investor, fund,
  or corporate entity anywhere in either company's PSC register, and no
  secured/venture debt. Company self-reports 10,000+ businesses served
  across 60+ countries; Companies House filings are "total exemption full
  accounts" with no P&L disclosed, and no independent revenue/headcount
  figure was found elsewhere, so all revenue-model fields left blank
  rather than guessed.
- **SmarterQueue** (UK -- founder splits time between London and
  Vancouver, team fully remote) — https://smarterqueue.com — social
  media scheduling/content-recycling SaaS, founded by sole founder
  Claude Schneider (astrophysics/computer science background); a beta
  landing page dates to May 2016, reaching profitability in 2017.
  Verified via UK Companies House: SMARTERQUEUE LTD (#09981623), active,
  incorporated 2 Feb 2016, zero registered charges —
  https://find-and-update.company-information.service.gov.uk/company/09981623/charges
  — and its sole persons-with-significant-control entry is Claude
  Schneider himself (75%+ shares/voting rights, individual, no
  institutional/corporate PSC) —
  https://find-and-update.company-information.service.gov.uk/company/09981623/persons-with-significant-control
  — same registry-verified tier as Hopper HQ/Senja/Payhip/Subs elsewhere
  in this file. Still actively filing current accounts (most recent made
  up to 28 Feb 2026), confirming it remains operating and independent a
  decade later. Founder's own 2018 blog post explicitly describes the
  goal as staying "completely bootstrapped and grown from organic
  revenue," reporting ~2,000 paying customers and a 15-person team at
  that time -- but Companies House only files exemption/micro accounts
  with no P&L, and no independent current (2024-2026) revenue or
  headcount figure was found, so all revenue-model fields left blank
  rather than guessed at a decade-stale number.
- **Feedalpha** (Carlow, Ireland) — https://feedalpha.com — social
  media scheduling/content-curation SaaS, founded ~2016-2018 by
  husband-and-wife team Jane Kavanagh and Gary Evans after their own
  digital agency struggled to find content to share with clients. First
  Ireland entry. A Feb 2020 Business & Finance profile quotes the
  founders describing the company as "mainly self funded," with some
  non-dilutive help from their Local Enterprise Office -- the same
  article notes they were "starting a seed investment round" at that
  time, but no subsequent press, Crunchbase, or CB Insights record of
  that round (or any funding event) was found in the 5+ years since, and
  the company has stayed a small team (7 employees per LinkedIn, 2025)
  at consistent small scale, consistent with the round not closing or
  not being disclosed -- flagged transparently rather than assumed
  resolved. Could not locate the entity on Ireland's CRO register
  (paywalled via Vision-net/SoloCheck, a recurring gap for Ireland in
  this file), so this is an absence-of-funding-record +
  explicit-founder-statement tier, not a registry-verified check -- same
  tier as Kunfupay elsewhere in this file. Latka estimates ~$770K
  revenue (2025)/$0 funding, a single unverified aggregator figure (not
  a matched revenue/customer pair), so customers/arpu left blank.
  Revenue is well below this watchlist's $5M threshold, but included
  given the explicit founder sourcing and multi-year track record --
  same standard as Subscribr/Publer elsewhere in this file.
- **Tezza** (Los Angeles, US) — https://tezza.co — photo/video editing
  app for creators (filters, presets, collage tools; also sells
  physical collage kits, apparel, and a magazine), co-founded by Tessa
  ("Tezza") Barton (freelance photographer) and Cole Herrmann (software
  developer); launched filters on Adobe Lightroom in 2017 before
  shipping the standalone app in June 2018. Multiple independent press
  pieces (CNBC/NBC affiliate network, Benzinga, an Italian business
  outlet) consistently frame it as self-started with no outside
  capital -- headline language is "spent $0 to launch," founders
  describe the business as "profitable almost since inception," and
  none of these pieces mention an investor, loan, or funding round.
  This tool's own SEC EDGAR full-text search for "Tezza"/"Tezza Inc"
  (Form D filter) returns zero hits, consistent with no US securities
  offering on record -- the same high-confidence absence-of-record
  check used throughout this file for US entities. One data aggregator
  (CB Insights) lists a "$5M round led by General Catalyst" on a page
  associated with the Tezza name, but the snippet doesn't clearly tie
  that round to this company (no date given, no corroboration found
  anywhere else), so it's treated as likely a mismatched/different
  entity rather than evidence against the EDGAR result. CNBC reviewed
  company documents showing $26.5M in sales for the most recent full
  year reported (2023), clearing this watchlist's $5M threshold
  outright; 14 employees per the founders. No subscriber/customer count
  disclosed (paid tiers at $5.99-$9.99/month), so customers/arpu left
  blank rather than guessed.
- **Selar** (Lagos, Nigeria) — https://selar.co — creator e-commerce/
  SaaS platform (storefronts for digital products, courses,
  memberships; payments across 194 countries), founded 2016 by Douglas
  Kendyson (ex-Paystack founding team member). First Nigeria/West
  Africa entry. Exceptionally well-corroborated bootstrapped status:
  independent, consistent coverage across six years and five separate
  Nigerian/pan-African tech outlets (TechCabal, Techpoint Africa,
  Disrupt Africa, WeeTracker, BusinessDay), each explicitly calling it
  "bootstrapped" with "yet to receive any institutional funding."
  Direct founder quote (Techpoint, 2022): "We have enough money in the
  bank to keep going, and there's no reason for us to raise." Only
  outside money found anywhere is non-dilutive: a $5,000-$10,000 Tony
  Elumelu Foundation grant (2018) and a $50,000 Job Tech Alliance
  accelerator grant (2023) -- treated as grants, not equity, same
  non-dilutive-funding treatment as the PPP loan noted for NP Digital
  in the performance marketing section. One CB Insights entry lists
  "Selfany" as an investor with an "Acq - Rumored" tag dated 2026 that
  doesn't match any other source or the company's own statements --
  treated as aggregator noise, consistent with this file's repeated
  findings of CB Insights/similar databases being unreliable. No
  Nigerian CAC (Corporate Affairs Commission) registry access was
  available via this tool, so this rests on the press-statement tier
  rather than a registry-verified check. 21 employees per TechCabal
  (Jan 2024), likely dated upward since. Revenue model is a blend of a
  4-6% commission on creator sales, a SaaS subscription tier, and an FX
  spread -- co-founder Kendyson has said the company "has never really
  checked" MAU/ARPU, so no clean customers/arpu pair exists and those
  fields are left blank. The widely-reported "$4M+," then NGN9.8bn
  (~$6.6M, 2024), then NGN18bn (~$12.8M, 2025) figures are creator
  payout/GMV, not Selar's own revenue -- a WeeTracker piece (July 2026)
  puts the company's own net margin at only 1-3% after payment-gateway
  costs on top of the ~4% commission, implying Selar's actual revenue
  is very likely well below this watchlist's $5M threshold. Included
  despite this on the strength of its sourcing (among the
  best-corroborated bootstrapped claims in this file) and to close a
  real West Africa coverage gap, consistent with the
  sub-threshold-inclusion precedent used elsewhere (Publer, Feedalpha,
  KPI Media) -- flagged explicitly here since the revenue gap below
  threshold is wider than those precedent cases.

### Excluded (verified funded)
Post for Rent (Budapest, Hungary -- influencer-marketing marketplace/
management platform, co-founded 2015/2016 by Gergo "Gary" Csiszar,
10,000+ campaigns managed per G2) -- CB Insights lists its latest
funding round as VC-backed with Hiventures (the Hungarian state-
backed venture fund) as an investor -- funded, not bootstrapped.
Social Square (Dhaka, Bangladesh -- AI influencer-marketing platform
that runs campaigns with hundreds of micro-creators via WhatsApp,
CPM-based pricing, founder/CEO Mehedi Mahmood/Mehedi Al Mahmud) --
TBS News (The Business Standard) directly reports the company "is
generating revenue and has secured external investment," though the
founder declined to disclose the amount or name investors -- funded,
not bootstrapped (amount/investor undisclosed, but the fact of
outside investment is confirmed by a named founder quote).
Hiperfy (Brazil -- influencer/brand "match" marketplace, founded by
Guilherme Brunhole, former CEO of UAUBox/beautytech) -- VCBacked
aggregator lists ~US$400K total raised, latest round a pre-seed
announced Feb 2023, with named investors 4equity/Media Ventures,
Diego Barreto, and Marco Tulio Kehdi; a Startups.com.br launch piece
also says the company intended a further raise -- funded, not
bootstrapped.
Lafluence (Prague, Czech Republic -- influencer marketing marketplace/
database/campaign-reporting platform, founded 2017 by CEO Peter
Varga, "the largest online platform of its kind in the Czech
Republic and Slovakia") -- GetLatka's profile gives no founder
interview and doesn't label it bootstrapped (a revenue estimate only,
$3.5M), but a May 2022 cc.cz/CzechCrunch article directly quotes
Varga describing a 20M CZK angel round (first tranche paid about two
years earlier) from the Venture Club investor group, with backers
incl. Josef Matejka's Nextech Ventures, startup studio TopMonks,
Petr Sadilek, Ludek Motycka, and Jiri Fabian -- funded, not
bootstrapped.
Uplodio (Athens, Greece -- AI-powered influencer marketing automation
platform, "Amy" AI agent for influencer discovery, founded 2023 by a
team of then-20-year-old students incl. Konstantinos Lampropoulos and
Alexios Vasileiou; clients incl. SKYexpress, e-food, KFC) -- an AUEB
incubator case study confirms a $158,000 pre-seed round closed Dec
2024, led by Genesis Ventures with angel participation -- funded,
not bootstrapped.
Hotmart (Belo Horizonte, Brazil -- digital products/online course
sales platform for creators, founded 2011 by Joao Pedro Resende and
Mateus Bicalho) -- widely described in Brazilian press as lean/
capital-light in its earliest days, which could read as a
bootstrapped origin story, but the company in fact raised a $300K
seed round from Buscape in 2011 (the year it was founded), a second
round from Kaszek Ventures in 2013, and a R$735M (~$140M) Series C
led by TCV with Alkeon Capital participating in March 2021 that
pushed it past a $1B unicorn valuation -- clearly VC-funded, not
bootstrapped, despite the "bootstrapping in Brazil" framing used in
at least one founder podcast interview. Logging explicitly since its
scale and creator-economy relevance make it a likely repeat
candidate for a future run.
Hiip (Ho Chi Minh City, Vietnam -- algorithmic influencer-matching
platform, co-founder/CEO Phi Nguyen) -- confirmed funded across
multiple disclosed rounds: a 2016 pre-seed from Expara and angel
investors, a 2017 seed round led by 500 Startups and Cocoon Capital,
and a March 2019 "seven-digit" Series A led by Vnet Capital with
Japan Strategic Capital, Rentracks, and Vulpes Investment Management
participating -- funded, not bootstrapped.
NapoleonCat (Warsaw, Poland -- social media management/automation
platform founded 2013 by CEO Greg Berezowski) -- a Starter Story
founder-interview profile reads like a typical self-funded indie SaaS
story, but Crunchbase and CB Insights both confirm outside funding
(CB Insights: $1.5M total across 2 rounds, latest a $1.5M "Corporate
Minority" round in Nov 2021 with RTB House as investor; Latka
separately reports an earlier $675K seed round in Sept 2018) --
funded, not bootstrapped; another case of a Starter Story-style
profile omitting a real funding history.
Postoplan (Tallinn, Estonia -- automated social media/messenger
posting platform, three co-founders incl. Alexey Bozhin) -- CB
Insights and Nordic9/FinSMEs confirm a $1.5M seed round (led by TMT
Investments, with YellowRockets, Startup Wise Guys, and Insta
Ventures also named as investors across sources) closed ~Jul 2021 --
funded, not bootstrapped.
CreatorDB (Taiwan -- influencer database/API and AI-powered influencer-
marketing platform, founded 2019-2021 depending on tracker) -- Taiwan
News had described it as "completely bootstrapped" (pre-2025), but
multiple independent sources (ContentGrip, Pulse2, BusinessWire,
CB Insights, PitchBook) confirm an oversubscribed ~$4.67-4.85M Series A
closed Sept 2025 with investors including Pegatron, Taiwan's National
Development Fund, Meimaii, Acorn Pacific Ventures, and 500 Global --
funded, not bootstrapped; another case of an older "bootstrapped"
characterization made stale by a subsequent round, surfaced during a
Taiwan/Hong Kong agency search (the company itself blends a database/
SaaS product with agency services).
inSTREAMLY (Warsaw, Poland -- live-streaming sponsorship/ad platform
connecting brands with live-streaming creators, founded 2018-2019) --
multiple independent sources (tech.eu, Business of Esports, European
Gaming, ain.ua citing MamStartup) confirm a seed round of ~$250K led by
SMOK Ventures (2020), a EUR1.1M seed led by Supernode Global (reported
Apr 2021), and CB Insights lists a further Series A (Dec 2022, hub:raum)
-- funded, not bootstrapped; surfaced during a Poland/Baltics software
search, included for completeness since total-raised figures vary
widely across trackers ($1.3M-$3.3M) but the funded status itself is
consistent and well-corroborated.
Boksi (Helsinki, Finland -- influencer marketing/UGC/content-sourcing
platform, founded 2018 by Lasse Laaksonen, Tomer Atzmon, Linus
Lidgard, and Dan Lindholm) -- GetLatka describes it as having grown to
"$7.2M in revenue without raising venture capital or outside funding,"
but this is directly contradicted: a EUR1.2M round led by Trind
Ventures (with Business Finland participating) was reported in 2020,
followed by a EUR7M Series A in late 2022 (investors incl. Nexit
Ventures, 3TS Capital Partners, Business Finland, Aikainen), per
FinSMEs and CB Insights -- funded, not bootstrapped, another
aggregator "no funding" claim proven wrong, same pattern as Influur/
Lafluence/Bombayworks/Involve Asia elsewhere in this file. (Boksi
itself has since acquired two influencer agencies, Monochrome in
Finland and "the influencer GmbH" in Germany -- worth checking those
names independently before assuming either is bootstrapped, since
both are now owned by a VC-backed parent.)
Lafluence (Czech Republic -- online influencer marketplace/platform
connecting brands with influencers, founded 2017) -- GetLatka lists
"$0 funding," but Czech business press (CC.cz, 2018) directly reports
an investment from Nextech Ventures, the investment vehicle of Josef
Matejka (founder of the CZC.cz e-shop), with a follow-on investment of
"dalsi miliony korun" (more millions of crowns) reported the same
year -- funded, not bootstrapped, another aggregator "no funding"
claim proven wrong by independent press, same pattern as Involve
Asia/Bombayworks elsewhere in this file.
Uscreen (Washington, DC, US -- video monetization/membership platform
for creators, founder Pejman "PJ" Taei) -- genuinely bootstrapped for
roughly a decade (Taei: "As a bootstrapped business, we're very small,
nimble"), but PSG (a growth equity firm) made a $150M investment for
a majority stake in 2025, the company's first institutional capital --
funded, not bootstrapped, as of 2025.
SocialPilot (Ahmedabad, India -- social media management/scheduling
SaaS, co-founded by Jimit Bagadiya (CEO) and Tejas Mehta (COO)) --
genuinely bootstrapped with no venture capital raised for most of its
life, but acquired by group.one (Malmo, Sweden) in a ~$50M deal
announced July 2025; founders stayed on and the brand continues
standalone, but it is no longer an independent company -- noting this
explicitly since multiple sources still describe its bootstrapped
history in the present tense, which could otherwise mislead a future
run into re-adding it.
Involve Asia (Kuala Lumpur, Malaysia -- affiliate marketing/campaign
management platform connecting advertisers with affiliates, creators,
and influencers across Southeast Asia; founded 2014 by Jimmy How and
Rene E. Menezes; one aggregator-style search result incorrectly
suggested it was unfunded at "$56.4M revenue," but direct verification
found it has raised VC funding repeatedly: 500 Startups and Cradle
Seed Ventures invested in 2015, and it raised a US$10M+ round in Feb
2023 led by Bintang Capital Partners with participation from Accord
Ventures and OSK Technology Ventures -- funded, not bootstrapped,
another case of a secondary source being wrong about funding status,
same pattern as EzDubs/SocialBee/IMA elsewhere in this file),
EzDubs (San Francisco, US -- real-time AI dubbing/translation app
co-founded by Padmanabhan Krishnamurthy and Amrutavarsh Kinagi, YC-
backed; a data aggregator (Latka) wrongly lists it as having "no
outside funding," but TechCrunch and other outlets confirm a $4.2M
raise, and the company was later acquired by Cisco in Nov 2025 --
funded and acquired, not bootstrapped, another aggregator "no
funding" claim proven wrong, same pattern as several other cases
elsewhere in this file),
Inbazz (Brazil, formerly BuzzMates -- CRM for managing influencer/
creator communities for e-commerce brands, led by CEO Matheus
Barcelos; clients incl. Farm, Natura, Insider -- took a pre-seed
investment from Antler (2024, US$125K for 10% equity) and a further
bridge round from Stamina VC (Apr 2025) -- funded, not bootstrapped,
and also below this watchlist's $5M threshold on its 2025 revenue of
R$3M regardless), Brief (AI PM/CRM for influencer marketing teams,
solo-founded by a former influencer-marketing commercial-side
operator with 6 years/1,000+ campaigns of industry experience; no
country of incorporation found anywhere -- but it was accepted into
and received initial funding from LvlUp Labs' Marketing Edge
accelerator, and reported figures were a 12-month revenue target
($799/mo x 50 teams), not an actual result) -- funded (accelerator
equity) and pre-revenue, not bootstrapped,
SocialBee (Cluj-Napoca, Romania -- AI-driven social media
management/scheduling SaaS, co-founded ~2016/2017 by Ovi Negrean and
Vlad Hosu; founder Negrean has said "we are mostly a bootstrapped
company," and Latka lists it at $5.5M revenue (2025) with no VC --
but WebPros (Luxembourg, parent of cPanel/Plesk/WHMCS) announced its
acquisition of SocialBee on 20 Aug 2024, confirmed via multiple
Romanian outlets (Economedia, Actual de Cluj) and WebPros' own
announcement; one Romanian report also notes the business had already
been "held by its founders and a German company" before the sale,
suggesting some institutional involvement predated the acquisition --
no longer independent either way, another Latka "no funding" claim
proven wrong, same pattern as IMA/FATJOE elsewhere in this file),
FATJOE (Cannock/Birmingham, UK -- outsourced link-building/SEO/content
marketplace for agencies and resellers, founded 2012 by Joe Davies;
Latka describes it as grown to $7.3M in revenue without raising any
venture capital, and no funding round was found in general press
searches -- but a direct UK Companies House check tells a different
story: the operating entity, GET IDEAL LIMITED (#08475801), was placed
under a new holding company, GET IDEAL HOLDINGS LIMITED (#14978212),
in October 2023, and that holding company's persons-with-significant-
control register shows control passing from founder Joseph Davies to
SAAS HOLDING AS -- a Norwegian private limited company -- as of 8
January 2026. SAAS Holding AS is itself a NOK 2+ billion SaaS
roll-up/holding group (wholly owned by Jotta Group AS) with multiple
software subsidiaries, per a third-party Norwegian registry aggregator.
This is a clear corporate change-of-control, confirmed via the primary
UK registry rather than press, directly contradicting the "no VC
funding" aggregator claim -- same "registry overrides aggregator"
pattern as IMA/Matriochka Influences elsewhere in this file), Plann
(Sydney, Australia -- Instagram-first social media scheduling app
founded ~2015/2016 by Christy Laurence, who said she turned down
outside investment in the past to focus on product development;
GetLatka describes it as grown to $1.7M in revenue without raising any
venture capital -- but it was acquired by fellow Australian company
Linktree in August 2024, with Laurence and the team joining Linktree --
no longer independent, regardless of its earlier bootstrapped
history), Social Champ (Karachi, Pakistan -- social media scheduling tool
co-founded by Sameer Ahmed Khan, genuinely bootstrapped from personal
savings/freelance work in its earliest days -- but took $100K from Oman
Technology Fund's Wadi accelerator (2019) and a further $225K angel
round in 2020 -- institutional/angel funding confirmed, not
bootstrapped), Crowdfire (Mumbai, India -- Twitter/social-growth tool
bootstrapped for 5 years per founder Nischal Shetty, but raised a $2.5M
Series A from Kalaari Capital in 2015 -- funded, not bootstrapped),
Blind Creator (Mexico City, Mexico -- influencer-management SaaS
founded 2022; raised a ~MX$10M (~$582K) pre-seed round announced Sep
2023 with Amador Holdings, Kuiper (a Mexico-based VC), and 16 angel
investors, plus a separate US$500K investment from Shark Tank Mexico
sharks Brian Requarth and Alejandra Rios -- institutional/angel funding
confirmed via multiple outlets (LatamList, Contxto, TheSaaSNews), not
bootstrapped),
SocialPilot (Ahmedabad, India -- social media management SaaS founded
2014 by Jimit Bagadiya and Tejas Mehta; genuinely bootstrapped for over
a decade, repeatedly self-described and press-described as such,
including an ET Startup Awards 2021 "Bootstrap Champ" nomination -- but
acquired by Sweden's group.one in a deal reported at USD 50M (per
Entrepreneur India, Jul 2025) -- no longer independent, so excluded
despite a clean bootstrapped history, same treatment as Captivate.fm/
TubeBuddy elsewhere in this section), Circle.so (~$30.5M incl. Tiger Global Series A), Beacons.ai (~$29.8M incl.
a16z/YC seed), Hype/HypeKit (creator marketing and payments platform
founded 2016 -- Crunchbase shows a Series A with Bullpen Capital among
investors -- funded, not bootstrapped), Podia ($4.75M across 4 rounds), Stan Store ($5M seed,
Forerunner Ventures), ThriveCart ($35M investment from LTV SaaS Growth
Fund, Jan 2023, after being bootstrapped 2016-2023), Modash (Tallinn,
Estonia -- $14M raised over 3 rounds incl. a $12M Series A led by henQ VC
— https://www.eu-startups.com/2024/10/tallinn-based-modash-raises-e11-million-to-help-consumer-brands-scale-creator-partnerships/),
Typefully (Italian founders, bootstrapped to $1.6M ARR but took backing
from Twitter co-founder Evan Williams -- notable-investor-backed, not
bootstrapped), Bonjoro (Sydney, Australia -- raised ~$743K seed plus ~$1M
AUD from Equity Venture Partners, Grand Prix Capital, and Tidal Ventures
per Crunchbase; personal-video messaging tool used by creators/businesses,
checked as a software candidate but funded, not bootstrapped), Pillar
(San Francisco -- creator storefront/link-in-bio tool; raised a seed
round with Four Cities Capital per Crunchbase), SendOwl (UK -- founded by
George Palmer 2010, but acquired by Plotke in 2020, which then raised
$4.5M in seed funding backed by Stripe -- https://www.siliconrepublic.com/start-ups/sendowl-seed-funding-stripe
-- no longer independent), Metricool (Madrid, Spain -- social media
analytics/scheduling platform founded 2014/2015 by Juan Pablo Tejela;
genuinely self-financed from inception (~EUR100K own funds + an Enisa
participative loan, per Alicante Plaza/Valencia Plaza) and reached
breakeven almost immediately, with Latka citing ~$11M revenue and
describing it as having raised no VC -- but a DLA Piper legal-advisory
release (24-Sep-2024) confirms team.blue became a strategic investor
alongside Axon Partners Group in a corporate-minority investment round,
also reported as a EUR5M raise "para su expansion internacional" per El
Referente -- institutional investment confirmed via primary legal/press
sources, so excluded despite a decade of genuinely bootstrapped history
before 2024), Beacons.ai (checked again 2026-09-11: also
raised a $23M Series A in Nov 2023 with a16z among prior investors,
confirming the earlier exclusion), Linktree (Melbourne, Australia --
link-in-bio pioneer, bootstrapped to $10M ARR by 2020 per company
retrospectives, but has since raised $165.7M total across Series B/C
rounds led by Index Ventures and Coatue at a $1.3B valuation -- no longer
bootstrapped, checked as an obvious Australian software candidate given
its founding story is often mis-cited as a pure-bootstrap success), Twigeo
(Stockholm, Sweden -- TikTok/app growth marketing agency; Crunchbase shows
$150K raised over 1 round, so not purely bootstrapped), Moongency
(Hamburg, Germany -- influencer/artist management agency founded 2022 by
Janet Pawelczyk; acquired by MYTY Group on Dec 18, 2024, no longer
independent), Agorapulse (Paris, France -- social media management tool
often cited as a French bootstrap success story, but Crunchbase shows
$18.3M raised across a seed round and a 2019 venture round led by Hi
Inov, with Cipio Partners and Starquest Capital also investors -- funded,
not bootstrapped), Sendible (London, UK -- founder Gavin Hammar
bootstrapped it from his spare bedroom in 2009 to ~GBP2M turnover by 2015
with no outside investment, but the company was acquired by Traject in
March 2021 -- no longer independent), TubeBuddy (bootstrapped YouTube
optimization tool per Tracxn/Latka, grew to $4.8M revenue with a 44-person
team, but acquired by Branded Entertainment Network on 29-Oct-2020 -- no
longer independent), vidIQ (YouTube optimization suite -- $7.3M raised
across 3 rounds per Crunchbase, backed by Mark Cuban and other angels --
funded, not bootstrapped), Fohr (New York -- influencer marketing
platform founded 2013 by James Nord; Crunchbase shows $1.76M raised from
Ataraxia Capital Partners, O'Reilly AlphaTech Ventures, Indie.vc, and
Joyance Partners -- funded, not bootstrapped), Skool (Las Vegas --
community-plus-course platform founded 2019 by Sam Ovens; raised $0 in
formal VC rounds, but Alex Hormozi's firm Acquisition.com became a
confirmed outside investor/partner in 2023, described by Ovens as "the
largest investment of his life" -- treated as notable-investor-backed
rather than bootstrapped, same standard applied to Typefully/Evan
Williams elsewhere in this file), Mighty Networks (community platform --
$66M raised across 3 rounds, most recently 2021 -- funded, not
bootstrapped), Captivate.fm (Sheffield, UK -- podcast hosting platform
founded 2019 by Mark Asquith and Kieran McKeefery; "has not raised any
funding rounds according to available records," but acquired by Global
(media & entertainment group) on Dec 20, 2021 -- founders stayed on
post-acquisition, but no longer independent), Monet (monet.money, London,
UK -- revenue management/embedded-finance platform for creators and
creative agencies founded 2020 by Jacob Casson; a third-party aggregator
(Latka) lists ~$5.6M revenue and "no VC funding," but this is directly
contradicted by press coverage of a GBP17M early-stage equity-and-debt
raise (Jul 2025) led by Paul Rippon (Monzo/Starling co-founder), Michael
Fischer (Modern Capital Group), Dan Adler (Railsr/D Squared Capital), and
Force Over Mass -- funded, not bootstrapped; Latka's self-reported figures
treated as unreliable per this file's established pattern), SquadCast
(San Francisco -- remote podcast recording platform, squadcast.fm,
founded 2016; founder described it in a 2022 podcast interview as
bootstrapped/revenue-funded with no outside investors, but CB Insights
and TinySeed's own announcement confirm it took TinySeed backing and was
acquired by Descript in Aug 2023 -- funded and acquired, no longer
independent), Paved (newsletter advertising marketplace founded 2016-17
by John McLaughlin -- acquired by Canadian firm Redbrick in Mar 2025, no
longer independent), Swapstack (newsletter ad network/monetization
platform launched 2021 by Jake Schonberger -- acquired by On Deck in Apr
2021, then acquired again by beehiiv in Sep 2023; a Swapstack investor
letter also references an earlier "investor" relationship -- funded
and/or acquired twice over, no longer independent), Uplodio (Athens,
Greece -- AI-powered influencer-marketing automation platform, "Amy" AI
influencer manager, founded early 2023 by three AUEB students Konstantinos
Ketselidis, Konstantinos Lampropoulos, and Alexios Vasileiou) -- an AUEB
case study and PitchBook both confirm a pre-seed round (~$158K, Dec 2024)
led by Genesis Ventures with Endeavor Greece/ACEin angel participation --
funded, not bootstrapped; also well below revenue threshold (4 employees
per PitchBook, no revenue figure disclosed).

**Inconclusive, not added (needs further diligence before re-checking):**
Skalah (Colombia/US/Mexico -- AI-powered creator-monetization SaaS,
positioned against Hotmart/Teachable/Kajabi, founded by Nicolas Gomez
and Joan Carreno, who previously ran an academy called Socio
Invisible that reportedly passed $1M-$2M in revenue before funding
Skalah's build "without any external capital raise") -- every source
found is the same outlet (Ecosistema Startup), republished across
several near-identical articles with internally conflicting figures
($1M vs $2M revenue, 20K vs 30K projected users) and no independent
corroboration from Forbes/Portafolio/other Colombian press. The
actual software product's "mass launch" is planned for July 2026 --
i.e. still pre-revenue as a SaaS product at the time of this check.
Left out on both single-source-reliability and product-not-yet-launched
grounds; worth rechecking after launch if independent coverage appears.
Boozt.io (Manila, Philippines -- creator-economy platform led by
co-founder/CEO Jason Deniega, mission to enable Filipino creators to earn
from their work) -- received a PHP4.1M (~$73K) DOST-PCIEERD government
startup grant, which is non-dilutive rather than VC equity, so doesn't
automatically disqualify it the way institutional funding would; but no
revenue, customer count, or other financial figure was found anywhere,
so there's nothing to feed the software model even if bootstrapped status
were otherwise confirmed. Left out on data-availability grounds. Nine
Agency (Sweden/Nordics -- influencer marketing agency founded 2018 by
Viktor Nylén and Jacob Boe as a continuation of Nouw.com, a Scandinavian
blogging platform sold off in 2022) -- the entity trail is genuinely
confusing: the original holding company (Nouw Media AB, renamed Nine & Co
Group AB) reported 32.1M SEK revenue in 2022 (~$3M), and a related entity
Collabri AB (board chaired by Jacob Boe) reported 30.5M SEK in 2025
(~$2.9M) with only 6 employees -- neither entity individually clears the
$5M threshold, and it's unclear how these relate to the wider "Nine
Agency" brand operating across Sweden/Norway/Denmark/Finland (possibly
separate national entities not surfaced here). Left out on both
threshold and entity-structure-clarity grounds rather than guessed at a
combined figure. Selar (Lagos, Nigeria -- digital-product storefront for
creators, founded 2016 by Douglas Kendyson, a former member of the
Paystack founding team) -- about as clean a bootstrap verification as
this file has seen: Kendyson told Rest of World "it dawned on me in
2022, when we'd reached profitability...there's no reason for us to
raise," and multiple outlets confirm Selar's only outside money was a
$10,000 non-dilutive Tony Elumelu Foundation seed grant in 2018 (TEF's
standard $5K-and-up entrepreneurship-programme award, not VC equity --
same non-dilutive-grant treatment as Boozt.io, above). The problem is
revenue: press repeatedly cites payouts *to creators* (NGN18bn / $12.8M
in 2025, up from NGN9bn/$6.6M in 2024), but that figure is net of
Selar's own cut, not the company's revenue. Selar's disclosed fee
schedule is ~7% + $0.50/transaction internationally (with volume
discounts above $5-15K in creator sales); applying that take rate to the
2025 payout figure implies Selar's own commission revenue is only
roughly $1-1.5M -- well short of this watchlist's $5M qualifying
threshold -- and no separate company-revenue or employee-count figure
was found anywhere to check that estimate against. Left out on
revenue-threshold grounds, not a funding concern; this is likely one of
the most solidly-verified bootstrapped companies checked so far, just
probably too small on the metric this watchlist actually requires.

## Performance marketing

- **Ad Specialist** (Bonn, Germany) — https://www.adspecialist.de —
  performance influencer marketing agency for e-commerce/D2C brands
  (Meta Ads and TikTok Shop creator campaigns, steered by new
  customers/CAC/ROAS rather than reach), founded 2019 by co-founders/
  managing directors Moritz Lambrecht and Bodo Büchsenschütz (clients
  incl. HelloFresh, Emma Matratze, Clark, Enpal per its own OMR
  trade-press profile). Named "No. 1 fastest-growing marketing agency
  in Germany" in the FT 1000 (Financial Times x Statista) 2024
  ranking. No funding round, investor, or acquisition news found in
  any search despite decent German trade-press coverage (OMR, Clutch,
  DesignRush). Cross-checked via Northdata (a German Handelsregister/
  commercial-register mirror): legal entity Ad Specialist GmbH
  (Amtsgericht Bonn, HRB 31055, incorporated 11 Jun 2019); share
  capital (Stammkapital) has remained EUR 25,000 since incorporation
  with no recorded capital increase (Kapitalerhoehung) through 2026 --
  a capital increase is the typical register-visible signature of
  institutional investment in a German GmbH, so its absence across 7
  years is a meaningful (though not conclusive) signal -- and the
  same two founders have been the sole managing directors
  (Geschaeftsfuehrer) since Dec 2019. The shareholder list itself
  (Gesellschafterliste) is paywalled on Northdata and was not
  directly viewed, so this falls short of a full registry-tier
  PSC-style check; treated as a clean-absence-of-funding-records case
  rather than a direct founder/press bootstrapped quote. Reported
  "EUR 100M in managed influencer budget" (English OMR profile; the
  German OMR profile instead gives ~EUR 50M) and "20,000+ campaigns"
  are cumulative since 2019 founding, not an annual managed_ad_spend
  figure, and no fee_rate was disclosed, so those model-driving
  fields are left blank.

- **Multiply** (fully remote, 13 countries, no single confirmed HQ) —
  https://multiply.marketing — creative-performance marketing agency
  for fintech and AI companies, founded 2020 by CEO Josh (Joshua)
  Kalms and a co-founder. Two syndicated founder-profile outlets
  (Market Realist, Sept 2026; Distractify, Aug 2026 -- both carry
  "Source/Courtesy of Multiply" image credits, likely company-supplied
  rather than independent reporting) quote Kalms directly: "With no
  funding, no clients, and no safety net, we had to build from the
  work we could win and deliver," describing the company as launched
  "with no outside capital" and "remaining entirely bootstrapped" six
  years on. Notable clients: Visa, Ramp, Scale AI, HackerRank, Monzo,
  Emirates NBD, 10+ unicorns, 40+ Y Combinator companies. Revenue
  reported two ways: a cumulative "$15 million... since launch"
  (2020-2026, not annual) per the founder profiles, and a separate
  GetLatka estimate of $4.1M specifically for 2025 with ~37 employees
  and $0 funding -- here the aggregator estimate corroborates rather
  than contradicts the founder-sourced claim (unlike several other
  aggregator "no funding" claims elsewhere in this file that were
  proven wrong), though it remains unaudited. IMPORTANT: a second,
  unrelated, VC-funded company is also named "Multiply" (founders Matt
  Jayson/Ashish Warty, $9.5M raised from Mayfield, Mar 2026, an
  AI-native B2B media agency) -- this entry is specifically the Kalms/
  multiply.marketing entity, confirmed via its distinct domain; future
  checks should not conflate the two. No EDGAR check was run given the
  unclear country of incorporation and the generic, collision-prone
  name. Revenue (~$4.1M per the one non-promotional estimate) is below
  the $5M threshold; included on sub-threshold-inclusion precedent
  given the direct founder quote and corroborating third-party
  estimate. No clean managed_ad_spend/fee_rate pair disclosed, so
  those fields are left blank.
- **Go Places** (London, UK) — https://goplaces.io — TikTok Shop/
  social commerce agency (live shopping production studios, paid
  social, affiliate-style creator commerce infrastructure for
  established consumer brands), launched 2024 by co-founders Sam
  Jacobs and Jack Finger (both ex-Amazon, with Coca-Cola experience
  also cited) -- originally incorporated 19 Dec 2023 as Ramp
  Marketplace Limited, renamed Go Places Limited May 2024. Verified
  via UK Companies House (#15360562), persons-with-significant-control
  filing: exactly two PSCs, Samuel Jack Jacobs and Jack David Finger,
  each an individual holding 25-50% of shares and voting rights
  (potentially summing to 100% between them) -- no institutional or
  corporate controller listed. Three additional directors joined the
  board in 2025-2026 but none appear as PSCs, so none holds a >25%
  stake; no funding round, investor, or press announcement of a raise
  found anywhere despite reasonable UK startup-press coverage
  (TechRound "Startup of the Week", Riding Unicorns podcast, Net
  Influencer). Co-founder/CEO Sam Jacobs directly quoted (GB News, May
  2026) describing the business bringing in "GBP6 million a year"
  (~$7.6M) -- framed as the company's own earnings/turnover rather
  than managed GMV (GMV growth is reported separately elsewhere as a
  distinct ~4x YoY metric), clearing this watchlist's $5M threshold,
  though not an audited filing. Grew from 6 to 35 employees in 12
  months per a podcast profile. Named clients include Samsung, Mars,
  PepsiCo, McCormick, Lola's Cupcakes, TRIP Drinks, SharkNinja, and
  LG. No managed_ad_spend/fee_rate breakdown disclosed, so those
  fields are left blank rather than guessed.
- **Marketwake** (Atlanta, US) — https://www.marketwake.com — creative/
  growth marketing agency (brand identity, web, social, and a
  dedicated performance line covering paid traffic/conversions/
  retention), founded 2015 by Brooke Beach (now using the name Brooke
  MacLean in recent coverage -- same person, name change not otherwise
  explained) alongside co-founder Maddie Richardson, starting from a
  solo consulting gig. This tool's own SEC EDGAR full-text search for
  "Marketwake," "Marketwake LLC," and "Marketwake Inc" (Form D filter)
  returns zero hits across all three name variants, consistent with no
  US securities offering on record. A Sep 2020 company press release
  (PR Newswire) confirms Marketwake itself launching an investing arm,
  "Marketwake Ventures," through which it invested its own capital
  alongside Slack and Parade in another startup's (Sonar) seed round --
  a sign of outbound financial strength, not evidence Marketwake took
  outside money. Multiple independent podcast profiles (The Digital
  Agency Growth Podcast, Soundstripe Sessions, The Entrepreneur's
  Logbook, spanning 2022-2026) consistently describe the company as
  built with "no funding and no debt," run "without outside investors"
  for eight years -- a repeated framing across outlets rather than a
  single aggregator claim. A CB Insights entry showing a "$6.12M Seed/
  Angel, 11/14/2023" round is tied to Marketwake's own acquisition of
  Punchlist that same date, not an investment into Marketwake -- likely
  a misattributed aggregator artifact (the acquired company's prior
  funding), the same pattern of aggregator confusion documented
  elsewhere in this file. Five-time Inc. 5000 honoree, ranked #603 in
  2020 with audited-for-the-list 772.64% three-year revenue growth
  (2016-2019) -- a stronger, independently-verified growth signal than
  most aggregator figures in this file. Later third-party revenue
  estimates vary widely (ZoomInfo: $35.7M; Prospeo: ~$34.5M; Latka:
  ~$13.7M, 2024) but all clear this watchlist's $5M threshold by a wide
  margin regardless of which is closest. No managed_ad_spend/fee_rate
  breakdown disclosed, so those fields are left blank rather than
  guessed. 80 employees per multiple 2026 podcast profiles (up from 4
  in 2017 and 26 in 2019 per the company's own 2020 release).
- **KPI Media** (Singapore) — https://www.kpimedia.co — performance
  marketing agency for venture-backed startups and SMEs across APAC
  (paid media across Meta, TikTok, LinkedIn, Microsoft, Google; a
  money-back guarantee if agreed KPIs aren't met), founded 2020 by
  Yashwin Naidu, a former regional performance manager at a global ad
  agency who had previously founded and sold another company. First
  Singapore-founded entry. Founder directly and explicitly quoted in
  an e27 piece: the company has "no VC, no PE, no holding company
  behind us," having bootstrapped because he couldn't raise money in
  2020 rather than from ideological opposition to VC. Independently
  ranked #8 overall on The Straits Times x Statista "Fastest Growing
  Companies in Singapore 2026" list (out of 100 companies, measuring
  revenue CAGR 2021-2024) per the same e27 piece -- could not
  independently re-verify the exact rank on Statista's own ranking
  page (its results table didn't load/match via this tool), so this
  rests on the e27 citation rather than direct primary confirmation.
  A separate, company-sponsored Marketing-Interactive profile (treated
  as company-sourced, not independent) gives specific milestones:
  SG$100K ARR in year 1, SG$600K ARR in year 2 (2022), and SG$1M+ ARR
  by July 2023 -- well below this watchlist's $5M threshold on that
  dated figure, but included given the explicit founder quote and the
  independent growth-ranking corroboration. Employees=35 per the e27
  piece; no managed_ad_spend/fee_rate breakdown disclosed, so those
  model-driving fields are left blank.
- **Hawke Media** — https://www.hawkemedia.com — founder Erik Huberman:
  self-funded growth, no outside investment — https://erikhuberman.com/posts/scaling-without-strings-the-power-of-self-funded-growth/
  — manages $500M+ in media spend (company-reported)
- **NP Digital** (San Diego, US) — https://neilpatel.com — full-service
  digital marketing agency (SEO, content marketing, paid media),
  co-founded late 2017 by Neil Patel and Mike Kamo (Global CEO of
  parent NP Brands); small-business arm NP Accel launched Jan 2019.
  Legal entity Neil Patel Digital, LLC -- a Delaware LLC formed 1 Dec
  2022, confirmed current/active via its North Carolina foreign-LLC
  registration (registered agent Capitol Corporate Services Inc,
  Raleigh NC). This tool's own SEC EDGAR full-text search for every
  name variant ("NP Digital," "Neil Patel Digital," "Neil Patel
  Digital, LLC," "Neil Patel") returns zero Form D hits. ZoomInfo's
  only funding entry is a single $1M round tagged "PPP" -- almost
  certainly a Paycheck Protection Program loan (non-dilutive COVID
  relief, not venture/equity funding). Patel has repeatedly and
  publicly described trying and failing to raise VC multiple times and
  choosing to bootstrap instead (The Investor's Podcast), and a
  secondary podcast summary quotes him describing the company as
  reaching "strong cash flow without outside investment." Trade press
  (MediaPost's 2021 Search Agency of the Year profile, Campaign
  Asia/India's "indie agency... takes on major holding companies")
  consistently frames NP Digital as independent of the VC-backed/
  holding-company competitive set. Revenue crossed $100M in 2024 per
  Patel's own company blog, clearing this watchlist's threshold by a
  wide margin; headcount (750, Patel's own site) kept as informational
  context only since no managed_ad_spend/fee_rate breakdown was
  disclosed. One aggregator (first-mrr.com) lists a conflicting "$35M
  Series B at $195M valuation" with no independent corroboration found
  anywhere -- treated as a likely mismatch with an unrelated company,
  same pattern as the Tezza/CB Insights case in the software section.
- **TripleDart** (Bengaluru, India) — https://www.tripledart.com — B2B
  growth/performance marketing agency (paid media, SEO, AI-driven
  growth via an in-house AI-agent platform called Slate), founded by
  Shiyam Sunder (Founder and Managing Director) roughly four and a
  half years before an August 2026 press announcement (implying a
  ~2021-2022 founding). Explicitly and directly quoted by the founder
  as having succeeded "without a single dollar of funding," described
  in the same release as a "bootstrapped B2B growth company." No
  funding round, investor, or Crunchbase/Tracxn/Entrackr/Inc42 record
  found anywhere despite searching outlets that reliably cover Indian
  startup funding news -- an absence-of-record signal consistent with
  Monk Entertainment/Dot Media elsewhere in this file. Crossed $7M ARR
  with a reported 50% EBIT margin; 120 employees; 300+ client
  companies (named clients incl. General Electric, SentinelOne,
  ByteDance, Sage, Glean, WeWork, Cognizant, MakeMyTrip) and $200M+ in
  cumulative managed ad spend -- but since that figure isn't clearly a
  clean, single-period rate matched to the $7M ARR, managed_ad_spend/
  fee_rate are left blank rather than back-calculating an implied
  rate. Sourcing is company-announcement-based (a press release via
  TheNextWeb) rather than independent reporting, but carries an
  explicit, attributable founder quote on funding status.
- **Positive Agency** (Lima, Peru) — https://www.positive.agency —
  performance/digital-media agency with distributed teams across Mexico,
  Colombia, Peru, and Chile (clients incl. Canon, Volvo Trucks, Sodimac);
  founded ~2009 by Miguel de la Roca and Hugo Rodriguez, who met as
  students at the University of Lima —
  https://www.latinpost.com/articles/166875/20260206/two-peruvian-marketing-visionaries-show-global-brands-how-intelligent-talent-distribution-creates.htm
  and https://www.techtimes.com/articles/314354/20260128/co-founders-miguel-de-la-roca-hugo-rodriguez-transform-how-international-companies-navigate-latin.htm
  — no funding rounds or investors found on Crunchbase for either the
  company or Miguel de la Roca's person profile. managed_ad_spend=$10M is
  a conservative floor from the company's own press materials ("manages
  over $10 million in digital media investment") -- treated as a floor,
  not a precise figure, so the true managed spend and implied revenue may
  be higher; fee_rate=15% is a benchmark, not disclosed. ~50 employees per
  one press source, not independently corroborated. NOT verified via a
  Peruvian company registry (SUNARP ownership data not freely accessible).
  First Peru entry.
- **King Kong** (Melbourne, Australia) — https://kingkong.co —
  digital direct-response/performance marketing agency (SEO, PPC, web
  design), founded 2014 by Sabri Suby, who started it from his bedroom
  with ~$50 and a laptop, "without any funding, venture capital or
  safety net" per multiple independent profiles (SmartCompany, Dynamic
  Business, Business News Australia). Legal entity King Kong
  Corporation Pty Ltd confirmed active via the free Australian Business
  Register (https://abr.business.gov.au, ABN 48 153 324 497, VIC 3101)
  -- Australia's ASIC register (directors/shareholders) requires an
  authenticated session and returned 403 as before, so this is an
  entity-existence check only, not a full ownership/PSC-equivalent
  confirmation. No funding round, investor, or private-equity/
  acquisition record found anywhere. Revenue=$7.5M and employees=40 are
  both from SmartCompany's 2018 Smart50 Awards profile (314.5% YoY
  growth that year) -- clears this watchlist's $5M threshold outright on
  that figure alone, well before later (unverified-to-the-same-standard)
  press describing a ~$50M valuation and international expansion
  (2021). No managed_ad_spend/fee_rate breakdown disclosed, so those
  model-driving fields are left blank rather than guessed; headcount
  kept as informational context only.
- **KlientBoost** — https://www.klientboost.com — founder built on personal
  savings, chose agency model over VC-backed SaaS deliberately — https://pod.tomhunt.io/e/x816wj1n-bootstrapping-klientboost-to-1m-mrr-with-jonathan-dane-of-klientboost
- **UGC3** (UK) — https://ugc3.co.uk — founded by Ashley Chinyangarara,
  inspired by his own experience as a UGC creator —
  https://www.influme.io/blog/top-ugc-agencies-uk — verified via UK
  Companies House #16812965, persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/16812965/persons-with-significant-control
  — confirms Chinyangarara as sole controller, an individual holding 75%+
  of shares and voting rights, no institutional/corporate entity listed.
- **Kynship** — https://www.kynship.co — no funding rounds found on
  Crunchbase/PitchBook/Tracxn
- **AdVenture Media Group** — https://adventuremedia.ai — no funding rounds
  found; founder retrospective — https://medium.com/@isaacrudansky/i-forfeited-760-560-in-revenue-last-year-f5f643670064
- **Brighter Click** — https://www.brighterclick.com — founded by a
  freelancer in 2019, no funding rounds found; pricing via https://themanifest.com/company/brighter-click
- **The Social Savannah** (US) — https://thesocialsavannah.com — UGC/
  paid-social ad production agency for DTC brands (Athletic Greens, The
  Farmer's Dog, Etsy); founded Dec 2019 by solo founder Savannah Sanchez
  after years at paid-social agencies —
  https://www.triplewhale.com/blog/social-savannah-tiktok-marketing —
  deliberately positioned as "quality over quantity," not scaling past
  ~50 client brands by design. This tool's own SEC EDGAR full-text search
  for "The Social Savannah"/"Social Savannah" returns zero Form D
  filings. No explicit funding statement found either way, and no
  revenue figure disclosed -- left with no revenue model populated
  (headcount-based benchmarking would be too speculative for a
  personal-brand-led agency without a registry or funding confirmation),
  included for subsector completeness at the lowest confidence tier used
  in this file.
- **inBeat Agency** (Montreal, Canada) — https://inbeat.agency — Tracxn:
  unfunded, has not raised any funding —
  https://tracxn.com/d/companies/inbeat/__W8IJQ2QJdLl3MDSgaw9Jxz4qCOOnr8de_Mn28sEqGEM
  — co-founded 2019 by David Morneau —
  https://ca.linkedin.com/in/morneaudavid
- **UGCers** (Haslemere, UK) — https://www.ugcers.com — UK Companies House
  #15201857, incorporated Oct 2023 —
  https://find-and-update.company-information.service.gov.uk/company/15201857
  — persons-with-significant-control filing confirms co-founders Leanne
  Orr and Riina Stocker each hold 25-50% share ownership as individuals,
  with no institutional/corporate controller listed —
  https://find-and-update.company-information.service.gov.uk/company/15201857/persons-with-significant-control
  — first watchlist entry verified directly via a national company
  registry rather than a third-party funding tracker or press statement.
- **Another Concept** (Leeds, UK) — https://anotherconcept.co.uk —
  founded May 2023 by four ex-agency colleagues — https://www.yorkshirepost.co.uk/business/new-leeds-marketing-agency-hopes-to-redefine-the-agency-model-4383433
  — verified via UK Companies House #14873367,
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/14873367/persons-with-significant-control
  — confirms Richard Hart, Marcus Hearn, Alexander Gregory, and Thomas
  Brook by name as the only controllers, each an individual holding
  25-50% of shares, no institutional/corporate entity listed.
- **TBAR Partners** (Los Angeles area) — https://tbarpartners.com —
  official TikTok Shop Partner agency launched June 2025 by Tyler
  Brechbiel and Alex Rudolph, college baseball teammates at Grace College,
  Indiana, who dropped out to run the agency full-time —
  https://www.netinfluencer.com/tbar-partners-built-a-tiktok-shop-agency-around-what-brands-get-wrong-about-the-channel/
  — this tool's own SEC EDGAR full-text search for "TBAR Partners" returns
  zero Form D filings. No explicit founder no-funding quote found, but
  also no funding round found anywhere. Manages $5M+/month in gross
  merchandise value (GMV, not company revenue) across 30+ brands. Very
  new (~15 months old at time of writing) -- likely still below the $5M
  threshold.
- **Somerce** (Manchester/London, UK) — https://www.somerce.com —
  social-commerce/TikTok Shop agency (TikTok Affiliates, TikTok Live,
  TikTok Ads; official TikTok Shop Partner); founded 2024 by Joe Yates, a
  repeat agency founder who sold his first digital agency at 21. Verified
  via UK Companies House (Somerce Ltd, #15611233),
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/15611233/persons-with-significant-control
  — confirms Joseph Yates as sole controller, an individual holding 75%+
  of shares and voting rights, no institutional/corporate entity listed.
  No funding rounds found on Crunchbase/Tracxn. 40+ specialists; press
  reports GBP100M+ GMV managed and GBP20M/month within the first year —
  https://www.netinfluencer.com/tiktok-shop-strategy-somerce-creator-community-method/
  — GMV, not company revenue, so managed_ad_spend/fee_rate left blank,
  same treatment as TBAR Partners.
- **Youdji** (Paris, France) — https://youdji.com — UGC content
  marketplace connecting brands with UGC creators (escrow payments,
  contracts, automated invoicing); operated by Finller SAS (SIREN
  897962361, incorporated Apr 2021), co-founded by Lucas Gabriele and
  Quentin Gabriele, launched under the Youdji brand in 2023 after Lucas's
  earlier UGC agency Scaleeo (2022). Explicit press statement: "bootstrapped
  company...built by just two founders without raising external funding."
  Verified via the French company registry (Pappers.fr,
  https://www.pappers.fr/entreprise/897962361): share capital increased
  only from EUR500 to EUR1,500 (2021-2023) -- a nominal change, not an
  institutional capital raise -- and current officers are SCALEEO and
  ELEGANTLY ENGINEERING, both founder-controlled holding companies
  (Lucas's and Quentin's own entities), not outside investors. First
  France entry, first use of the French registry/BODACC the way UK
  Companies House and the NZ Companies Register have been used elsewhere
  in this file. Platform takes a 20% commission on creator-side
  transactions (0% to brands) -- the real revenue driver is creator-GMV x
  take-rate, not managed_ad_spend x fee_rate, so left blank rather than
  guessed. Press-reported revenue "surpassed $5 million in annual revenue"
  (2026) clears the qualifying threshold but isn't fed into the model
  since the GMV/take-rate split isn't disclosed.
- **Match Agency** (Bogota, Colombia) — https://matchagency.com.co —
  influencer marketing agency (campaigns for brands, plus creator
  representation via "Match Management") founded by Karen Carreno, a
  former Rappi Country Head of Influencers for the Andean region.
  Legal entity Match Agency SAS confirmed via the EMIS company database:
  incorporated 26 May 2020, Bogota HQ, 42 employees (2026) -- EMIS
  paywalled the legal representative/shareholder fields, so this is an
  entity-existence/scale check, not a registry-verified ownership check
  (direct RUES/Camara de Comercio lookup wasn't accessible via this
  tool). No funding round found anywhere despite repeated coverage by
  major Colombian outlets (El Tiempo, Portafolio, La Republica, Noticias
  RCN) — https://www.noticiasrcn.com/economia/match-agency-la-agencia-colombiana-de-influencer-marketing-lider-en-latam-1002969
  — an absence-of-record inference, not an explicit founder statement.
  Press-reported revenue "superior a los US$12 millones" in 2025 (427
  campaigns, 2,245+ influencer network across 10 countries), projected
  above $16M in 2026 -- clears the $5M threshold on company-supplied but
  widely-repeated figures; no managed_ad_spend/fee_rate breakdown
  disclosed, so left blank. First Colombia entry.

**Inconclusive, not added (needs further diligence before re-checking):**
Nonsensical (Birmingham, UK -- TikTok agency founded Oct 2020 by Oli
Hills, 50+ creators/staff) -- advised by Dominic McGregor, co-founder of
Social Chain and now MD of VC firm Fearless Adventures, which is a soft
signal of investor involvement even though no funding round was found. A
Companies House search for "Nonsensical" only returned two unrelated
entities (one in liquidation, one dissolved) -- neither matches this
agency, so the correct registered entity name is unknown and couldn't be
checked. Left out on both the VC-advisor ambiguity and the inability to
verify ownership. Social Tale (UK, offices in London and New York --
TikTok Shop agency and official TikTok Shop/Affiliate Partner founded by
Ashley Wright, 1,200+ creator network) -- GMV figures in circulation are
inconsistent across sources ("$80M+ in social commerce revenue" vs.
"over $50M in sales" for "100+ ecommerce brands"), no funding
confirmation found either way, and the exact UK registered entity name
couldn't be identified (the company's own terms page doesn't disclose a
legal name, and "Ashley Wright" / "Social Tale" Companies House searches
were too generic to isolate a match). Left out on data-reliability and
registry-verification grounds; worth another look if a cleaner entity
name surfaces. Rock&stars digital (Hamburg, Germany -- owner-led
full-service agency founded 2015 by Stefanie Polster and others,
offices also in Munich, Vienna, and New York) -- genuinely privately
held with no funding found, but only ~$2M revenue and 35 employees per
third-party estimates, clearly below the $5M threshold. The Drive Agency
(US -- B2B creator talent management firm launched March 2025 by
Patrick Zielinski (ex-Cameo, ex-LinkedIn) and Leila Marsh (7 years
running PRIZMA MGMT)) -- this tool's own SEC EDGAR full-text search
returns zero Form D filings for "The Drive Agency"/"Drive Agency," and
the founders have legitimate creator-industry backgrounds, but no
revenue figure was found anywhere and the firm is only ~1 year old, so
there's nothing to model and it's very likely still below the $5M
threshold regardless. We The People (Melbourne, Australia -- official
TikTok Marketing Partner founded 2019, joined the Worldwide Partners
global independent-agency network) -- no funding or revenue information
found at all. Both left out purely on data-availability grounds.
GravitasQ (London, UK -- TikTok LIVE creator network/agency founded 2018
by Dipesh Pattni as a digital performance agency, pivoted to LIVE in
2022 with co-founder Ben Toye; operates in UK/ANZ/US/Canada, creator
earnings cited at $10K-$100K/month for top talent) -- no revenue,
funding, or headcount figure found anywhere, and attempts to match
"Dipesh Pattni" against UK Companies House turned up multiple
same-named officers with no confident link to this specific company
(name-collision risk, same caution as the earlier AFK Creators/Ghost
precedents) -- left unresolved rather than guessed. Left out on
registry-verification and data-availability grounds. Sakapapi Empire
Agency (Malaysia -- TikTok LIVE agency founded Nov 2021 by host Zuhamizam
Mohd Azami ("Papi"), 360+ Malaysian hosts) -- the only substantive
source is a TikTok-sponsored Vulcan Post article, so treat scale claims
as promotional; no revenue or funding figure found anywhere. Left out on
data-reliability and data-availability grounds. Lilo Social (Brooklyn,
NY -- e-commerce/Shopify-focused paid social, paid search, and creative
agency founded 2016, reportedly by Bobby Palmieri) -- this tool's own
SEC EDGAR search returns zero Form D filings, and several third-party
aggregators (Persana, Prospeo) independently describe it as unfunded,
but none of these are strong sources, no independent press coverage of
the founder or an explicit bootstrapped quote was found, and the only
revenue figure ($7.6M, 2024) comes solely from Latka -- which this file
has caught being wrong about "bootstrapped" status six separate times
elsewhere. Left out on source-reliability grounds pending independent
corroboration. Adler Social (Pompano Beach/Fort Lauderdale, FL --
local-marketing agency; Latka lists $6M revenue, 2024, 30 employees, $0
raised) -- no independent trace of this company or a named founder
could be found anywhere outside Latka and directory listings, so
neither its existence as described nor its funding status could be
corroborated. Left out on verification-gap grounds. Publifyer (Ecuador
-- creator-marketing platform/agency connecting brands with nano/micro
influencers across Ecuador, Peru, Guatemala, Mexico, and Colombia,
co-founded 2023 by brothers German and Benjamin Lopez and Alberto
Arauz) -- real scale (70 employees, ~50,000 registered creators, ~$5M
revenue in 2025) that would otherwise clear the threshold, but the
company's own press explicitly states it "plans to raise capital, which
it hopes to close next month" -- same active-fundraising disqualifier
used for Influency.me (software section) -- so treated as
funded/fundraising rather than bootstrapped. Content Studio (Lima, Peru
-- influencer talent management/campaign agency, co-founded by Manuel
Torres, Gabriel Mena, Jorge Falconi, and Luis Miguel Pazos) -- projected
2023 revenue of only S/7.5M (~$2M), clearly below the $5M threshold, and
one co-founder (Pazos) is also the leader of an active angel-investor
fund (Kukua Ventures) -- a soft signal worth flagging even though no
direct funding link to Content Studio itself was found. Left out
primarily on revenue-threshold grounds. PinUp (Chile -- SME/influencer
marketplace founded 2021 by Paulina Garrido and Agnes Feely) -- confirmed
funded via accelerator and angel investment (Cristian Tala, Patricio
Rojas) per DF.cl, and the only disclosed revenue figure (~$25K in 2021)
is far below threshold regardless -- funded and too small. Madrivo
(Las Vegas, US -- performance marketing/customer-acquisition agency
founded 2011 by Ronen Hamatian) -- several data aggregators (Prospeo,
Dealroom, Bounce Watch) say it has never raised funding, but PitchBook's
profile separately lists a 2011 Accelerator/Incubator deal entry and a
2024 "secondary transaction" -- no amounts, dates, or counterparties
were found behind the PitchBook paywall, so neither entry could be
confirmed or ruled out, and no explicit founder statement on funding
status was found either way. Revenue estimates also conflict sharply
(Starter Story: $44M/year; Prospeo: ~$12M/year). Left out on
verification-gap grounds (ambiguous PitchBook signal, no founder quote)
rather than as a confirmed exclusion -- worth rechecking if the
PitchBook deal details become accessible. Ghost Pepper Digital (Cape
Town, South Africa -- performance marketing agency, Google/Meta/LinkedIn
Ads; founded 2023) -- only 2-9 employees per directory listings, no
founder named, no revenue or funding information found anywhere. Left
out purely on data-availability grounds. Ifluenz (Plan-les-Ouates/
Geneva, Switzerland -- Instagram influencer marketing software, founded
2015) -- CB Insights lists a funding round with FONGIT (a Swiss public
tech-innovation foundation) as investor, and headcount (~3) and revenue
(shown as $0, likely a placeholder) both appear far too small to matter
regardless -- small, likely-funded, and effectively defunct-scale.

### Excluded (verified funded or acquired)
Hepmil Media Group / Hepmil Philippines (Singapore, with a
Philippines creator-network arm offering guaranteed-performance
tiering) -- confirmed funded across multiple rounds: a SGD1.3M
pre-Series A angel round in 2017, then the company's "first
fund-raise from institutional investors," a US$10M Series A in Nov
2021 led by Quest Ventures, Pavilion Capital, and Bent Pixels. In
Oct 2025 the company was acquired by Publicis Groupe -- funded and
since acquired, not bootstrapped.
MobAvenue (India -- madtech/ad-tech agency and DSP/SSP platform,
founded 2017 by Tejas Rathod and Kunal Kothari, Ishank Joshi joined as
CEO/cofounder 2020) -- multiple sources (the company's own About page,
Inc42 BrandLabs, a direct Tejas Rathod quote) describe it as a
long-running bootstrapped company, and its $40M+ cumulative revenue
claim (since 2017) was itself promising, but the operating entity
"Mobavenue Media Private Limited" was 100% acquired by publicly listed
"Mobavenue AI Tech Limited" (BSE: 539682) for Rs 59.68 crore (~$7M)
via a share purchase agreement dated Sept 3, 2025 -- no longer an
independent private company; it now operates as a subsidiary of a
listed entity with its own disclosed quarterly financials. A "was
bootstrapped, since acquired/went public" case like SocialPilot/
Uscreen/X10 Media elsewhere in this file. (Separately, the sourcing
for the original bootstrapped claim itself was mixed -- the main
Inc42 piece is BrandLabs-labeled sponsored content with no direct
founder funding quote, though a Tejas Rathod quote found via a
follow-up search was more direct -- but the subsequent acquisition
makes that moot either way.)
Ecomobi (Ho Chi Minh City, Vietnam -- affiliate marketing/UGC and
TikTok Shop agency platform, clients incl. L'Oreal, Unilever, P&G;
Lazada SEA "Affiliate of the Year" 2024) -- the company's own timeline
confirms a Series A round from ESP Capital and Nextrans -- funded, not
bootstrapped; do not confuse with the separate, unrelated Da Nang-based
agency Ecomdy Media.
Cacafly (Taipei, Taiwan -- social/digital advertising sales and
consulting agency, official Facebook ad-sales partner in Taiwan,
~120 employees) -- parent company funP Innovation Group raised
US$3.12M in a March 2023 round from Ennoconn, a Foxconn subsidiary,
explicitly tied to a digital-advertising/data/cloud partnership
involving Cacafly -- funded via its parent, not bootstrapped.
Thrive Digital (Vancouver, Canada -- performance marketing/paid
acquisition agency founded by Jonathan Becker, deployed $3.5B+ in paid
budgets for clients incl. Uber, Asana, Square; began as a freelance
consultancy run from a closet) -- PitchBook lists two minority
investors, Occasional Ventures (a VC firm) and Tiny Capital (a holding
company known for buying stakes in profitable bootstrapped
businesses), with the deal staged as "Early Stage VC"; CB Insights
corroborates at least the Tiny Capital investment. No round size or
date found, but this is a real institutional-investor signal (not an
aggregator error) -- funded, not bootstrapped, despite the
closet-freelance origin story.
LIFT Agency (San Francisco, US -- performance content/creative agency
for DTC and B2B brands, founded 2003 by Tim Carr; one aggregator
listing claims "never raised funding" with ~$3.9M revenue -- but
Digiday, MediaPost, and Mile Marker's own announcement confirm Mile
Marker acquired LIFT in 2026, with Carr becoming Mile Marker's Chief
Creative Officer -- no longer independent, and revenue was below this
watchlist's $5M threshold regardless), The Snow Agency (US -- DTC
performance marketing agency founded by brothers Daniel and Jonathan
Snow, who reportedly self-funded growth through their own ecommerce
brands before taking on client budgets -- but acquired by Avenue Z,
per Avenue Z's own press release; no longer independent),
Stack Influence (US -- Amazon-focused micro-influencer product-seeding
platform, co-founded by Laurent Vincent, William Gasner, and Ayor
Abushawashi after years selling on Amazon themselves; Latka describes
it as bootstrapped to $1M revenue without raising capital -- but
Preqin, CB Insights, and Collab Capital's own portfolio page all
confirm a $1.3M seed round in Nov 2023 with Collab Capital as an
investor -- funded, not bootstrapped, and also below this watchlist's
$5M threshold regardless), AdLift (Gurugram, India/US -- SEO and
performance marketing agency founded 2009 by Prashant Puri and Vivek
Pahwa; an older BW Disrupt profile headlines it as "a multi-million
dollar global digital marketing agency without any angel/VC
investment," a genuinely bootstrapped multi-decade run -- but Puri has
since confirmed its acquisition by Liqvd Asia for INR 50 crore
(~$6M), closing in 2025 -- no longer independent, excluded despite the
earlier clean bootstrapped history, same pattern as SocialPilot/Plann
elsewhere in this file),
4AM / Saebyeok Naesi Corp (Seoul, South Korea -- performance marketing
agency and martech provider, 100+ campaigns, $100M+ managed media
budgets per self-reported figures -- but took a seed investment from
Unbound Lab, announced Sept 2024, confirmed via Preqin/press -- funded,
not bootstrapped), minisocial.io (New York/remote, US -- UGC/micro-
influencer production platform co-founded by Kirsten Baumberger in
2016; initially bootstrapped by choice for its first year, reaching
"six figures and profitability," but raised a pre-seed round from
Hustle Fund to build a v2 platform -- funded, not bootstrapped),
IMA / Influencer Marketing Agency (Amsterdam, Netherlands -- founded
2010/2012 by Emilie Tabor and Maddie Raedts; a data aggregator
(Prospeo) claims ~$7.68M revenue and "never raised funding," but this
is directly contradicted by primary coverage: acquired by Dutch PE
firm Karmijn Kapitaal in August 2017, then merged into MediaMonks/S4
Capital in August 2019 -- funded and acquired, not bootstrapped, and
another clear case of an aggregator's "no funding" claim proving wrong,
same pattern as Latka elsewhere in this file), Influencity (Madrid,
Spain -- influencer marketing platform/software founded 2014 by Daniel
Sanchez and Alberto Villar; Spanish press (elreferente.es) explicitly
reports an EUR8M financing round, with other trackers (PitchBook,
Caplight) showing a multi-round funding history totaling $2.8M-$11.2M
-- funded, not bootstrapped, despite one data aggregator (Dealroom)
incorrectly showing "no known external funding"),
Matriochka Influences (Paris, France -- influence marketing agency
founded 2014 by Elodie Monchicourt-Lecuyer and Charlie Trouillebout;
marketing-copy directories describe it as "Agence 100% independante...
Independante apres 12 ans d'existence" with ~EUR12M revenue (2025) and
50 active clients -- but a direct societe.com registry check (SIREN
801025131) shows that as of 6 September 2026 the president changed
from Elodie Lecuyer (an individual) to 17 MAI CAPITAL (a company), and
the directeur general to CPB HOLDING (another company) -- a clear
change-of-control signal to corporate/holding entities, directly
contradicting the "100% independent" marketing claim, even though no
independent press confirmation of a specific acquisition/investment
deal was found. Same "unresolved but registry-confirmed
change-of-control" treatment as Flame Media elsewhere in this file --
excluded on the registry evidence itself, which here is the stronger
source), Ubiquitous ($5M seed; acquired by Humanz), Statusphere ($18M Series A),
Billo (€2.9M seed/pre-seed), The Shelf ($1.4M VC per Crunchbase), Common
Thread Collective (PE from The Acacia Group), Mavely (acquired, Nu Skin
then Later), Motion ($60M+ across Seed-Series C), Directive Consulting
(Serent Capital growth investment), Ignite Visibility (backed by
Mountaingate Capital), Trend.io (acquired by soona), Nqyer (Hamburg,
Germany -- raised $50K in 2016 from next media accelerator and SAP.io
Foundry Munich; also more of an influencer directory/platform than a
managed talent roster), Uptickk (TikTok Shop agency, one of four
agencies in TikTok Shop's early beta program -- backed by Caldicot
Capital, funded not bootstrapped), Minisocial (New York -- UGC platform
founded 2019 by Austin Rogers and Kirsten Baumberger; Crunchbase/
PitchBook show a 2020 seed round led by Hustle Fund with Blue Slide
Ventures and Alex Pattis -- funded, not bootstrapped), Influentials
(Rotterdam, Netherlands -- creator marketing SaaS platform/UGC
marketplace co-founded by Charlotte Koeleman -- acquired by Somention,
the largest independent Dutch social media agency, no longer
independent), Buzzoole (Naples/Milan, Italy -- brand-side influencer
marketing analytics platform founded 2013; a third-party aggregator
(Latka) lists it as bootstrapped, but this is directly contradicted by
press coverage of $19-20M raised across multiple rounds, including an
$8.9M Series A (StarTIP/Tamburi Investment Partners, R301, Brahma AG,
Impulse VC, Scaleit Ventures) and a $5.4M Series B with CDP Venture
Capital -- funded, not bootstrapped), indaHash (Dublin, Ireland/Poland --
influencer marketing platform founded 2015; also listed as bootstrapped
by Latka, but ran a 2017 ICO ("Main ICO to tokenize the influencer
industry") -- a capital raise via token sale -- and was acquired by
ArabyAds in Oct 2022, no longer independent either way), Hoopygang
(Milan, Italy -- influencer management/creative platform founded 2017 by
Simone Pepino; Latka again claims bootstrapped, contradicted by a $1.32M
Oct-2023 seed round from Nana Bianca and CDP Venture Capital), Inflead
(Trieste, Italy -- AI influencer-marketing analytics platform founded
2018 by Giovanni Spinelli; raised $3.7M total from Kolsquare, BlackSheep
Ventures, and Eureka Ventures, then was acquired by Kolsquare in Dec 2025
-- funded and acquired). All four of the above are also brand-facing
influencer-marketing SaaS/analytics tools rather than creator-facing
monetization software, so even apart from the funding issue they sit
awkwardly in this watchlist's software-subsector definition (same
observation as Nqyer, above) -- but the funding/acquisition facts alone
are sufficient to exclude them, and Latka's "bootstrapped" tag is wrong
in all four cases, reinforcing the existing pattern (see Monet, software
section) that Latka's self-reported funding status should not be trusted
without independent verification. Lafluence (Prague, Czech Republic --
the largest influencer-marketing platform in Czech Republic/Slovakia,
founded by Peter Varga) -- Latka again claims "bootstrapped," directly
contradicted by Czech business press (CzechCrunch/CzechCrunch-affiliated
cc.cz, MediaGuru): Nextech Ventures (Josef Matejka's fund) built up a
15%+ stake, and Venture Club (a ~200-member Czech angel syndicate)
invested CZK 20M -- funded, not bootstrapped; a fifth Latka
"bootstrapped" tag proven wrong by independent sourcing. Boksi
(Helsinki, Finland -- influencer-marketing platform founded 2018 by
Lasse Laaksonen and co-founders) -- Latka again claims bootstrapped,
contradicted by tech.eu/ain.ua reporting of a EUR1.2M round in 2020 led
by Trind Ventures and a EUR7M Series A in Oct 2023 led by 3TS Capital
Partners and Nexit Ventures (CB Insights: $9.84M total raised) -- funded,
not bootstrapped; a sixth Latka "bootstrapped" tag proven wrong by
independent sourcing. Rock Content (Belo Horizonte, Brazil -- content
marketing platform/marketplace, formed via a merger of Everwrite and
TextCorner) -- some secondary sources describe its early Mexico
expansion as "bootstrapped focus strategy," but Brazilian startup press
(Startupi, Baguete) confirms real institutional funding throughout its
history: an early round from Grupo Abril (Victor Civita joined the
board) plus Digital News Ventures and e.Bricks Digital, an R$6M round
from Digital News Ventures/e.Bricks in Mar 2015, and a $30M Series B in
Oct 2021 led by UnBox Capital with Provence Capital, BTG Pactual, and
Crescera Capital -- clearly funded, not bootstrapped, despite the
"bootstrapped" framing some sources used for one phase of its strategy.

**Inconclusive, not added (needs further diligence before re-checking):**
MomentIQ (Los Angeles -- TikTok Shop growth agency founded 2023 by Alex
Elsea, reports driving $130-150M+/year in client GMV -- not the agency's
own revenue) -- this tool's own SEC EDGAR search returns zero Form D
filings, but founder Alex Elsea's bio describes him as "known for driving
growth in venture-backed companies" and having "scaled a startup to a
$250M Series D valuation" (his past employers, not necessarily MomentIQ
itself), and "every full-time team member holds equity" hints at an
external-investor-style cap table without confirming one. No explicit
funding announcement found either way. Left out on ambiguity grounds
rather than guessed. The UGC Agency (Wembley, UK -- UGC marketing agency
founded by Aleks Velev, 3,000+ creator network across 11 ad platforms)
-- Tracxn: unfunded. Registered as THE UGC LONDON LIMITED (Companies
House #16071533), but only incorporated 11 Nov 2024 with first accounts
not due until 11 Aug 2026, so no revenue/headcount figures exist in the
public record yet. Left out purely on data-availability/company-age
grounds; worth re-checking once its first accounts are filed. Stay Viral
(San Diego -- TikTok Shop affiliate/creator agency co-founded by Ryan
Rigney and a creator known as Michael; "facilitated $20M+ in tracked
TikTok Shop sales" and "$500K+/month in revenue for partner brands" --
both brand-side GMV/revenue figures, not the agency's own revenue --
explicitly stated to be built "without outside funding or investors").
Only source found is a single promotional-style press release
(ipsnews.net, Mar 2026) with no independent corroboration, no employee
count, and no agency-level revenue figure. Left out on data-reliability
and data-availability grounds -- nothing here can be fed into the
performance_marketing model (managed_ad_spend/fee_rate) without
guessing. Flame Media (Jakarta, Indonesia -- TikTok Shop livestream
agency founded by Hank Wang, a former venture investor who moved from
Shanghai; manages ~50 livestream hosts selling for brands incl. L'Oreal)
-- CB Insights lists a single 2022 entry for the company tagged
"Acquired" (no amount/acquirer given, and its own data source
categorizes it as a divestiture), which is a disqualifying signal on its
face, but the acquirer/transaction couldn't be independently confirmed
or dated precisely. No revenue or funding-round figure found either way.
Left out on the unresolved acquisition signal -- would need the CB
Insights transaction clarified before reconsidering. Centus / Pursue
Management Ltd (Galway, Ireland -- performance-focused influencer
marketing agency, broker between brands and YouTube/social talent;
founded 2016, formerly "Pursue," by teenage founder Conor O'Flaherty,
one of only two licensed YouTube talent managers in Ireland at the time)
-- no funding rounds found in Irish or international press, and a 2018
article said it ran "$5M+ worth of marketing campaigns for clients"
(managed spend/GMV, not company revenue) on a commission model; a
third-party aggregator (Latka) puts actual 2025 revenue at just $1.5M
with 14 employees, consistent with that commission math and likely
genuinely below this watchlist's $5M threshold despite a 20-40 person
team and 150+ brand clients. Left out on revenue-threshold grounds
rather than a funding concern. Faved (London, UK -- creator sponsorship
marketplace connecting creators with brand sponsors, co-founded 2022 by
Stephen Titus after multiple earlier failed startups) -- consistently
reported as bootstrapped/no funding across multiple Latka pages and its
Crunchbase listing shows no funding total; founder reports $50M+ total
GMV across 20,000+ orders since 2022 at a 15-20% take rate, implying net
company revenue of only ~$1.2-2M -- real and well short of this
watchlist's $5M threshold. Left out on revenue-threshold grounds (same
pattern as Selar, software section) -- note Faved is a distinct company
from the similarly-named, separately-funded "Fave" fan-community
platform ($4.32M raised per CB Insights), a name-collision worth
flagging for future runs. Mad Influence (Noida, India, with a Dubai arm
since 2021 -- influencer marketing/production agency founded 2018 by
Gautam Madhavan; a 2023 YourStory Gulf feature describes it as
"bootstrapped," revenue from agency commissions/ad fees, average deal
size ~$100K/month at 25-30% margin) -- the bootstrapped framing has only
one source (a single trade-press line, not an explicit founder quote),
and quantitative figures are stale/inconsistent: Rs 10 crore (~$1.3M)
revenue reported for FY2019-20 is the most recent hard figure found,
headcount estimates range 50-60 across sources, and the "$100K/month
average deal size" is an average per-client figure, not a company-wide
total, so it can't be fed into the managed_ad_spend/fee_rate model
without guessing a client count. Could not locate an MCA/CIN legal
entity to check via registry, and -- unlike Monk Entertainment/Dot
Media elsewhere in this file -- neither Entrackr nor Inc42 has ever
covered this company, so there's no positive "absence of record despite
reliable coverage" signal either; this is genuine silence, which is a
weaker verification tier. Left out on sourcing-thinness and
data-staleness grounds, worth re-checking if a more recent revenue
figure or registry entity surfaces. Dynasty Africa (Lagos, Nigeria --
influencer marketing agency, self-described "pioneer agency" in
Nigeria's industry, now repositioned as a full-service creative/
marketing agency with a footprint across West/East/Southern Africa;
founder Dayo Adedeji is a Forbes Africa 30 Under 30 honoree, and the
agency became the first African agency to win a Cannes Dolphin Award
in 2025) -- no funding round or investor found anywhere, including on
TechCabal (which reliably covers African startup funding), a moderate
absence-of-record signal for a company with this much press/award
visibility; but genuinely nothing to model -- the one financial figure
found (NGN250M) is explicitly a single client campaign's results, not
agency revenue, and no headcount figure exists anywhere. Left out purely
on data-availability grounds (same pattern as Boozt.io, software
section) rather than a funding concern. Dapper (Rotterdam, Netherlands,
with a Lisbon office -- B2B demand-generation agency, co-founded 2019
by Tycho Luijten and Yvo Wander as "Dapper Rhinos," rebranded to Dapper
in 2022) -- only source for "no outside investment" is a single Latka
listing citing a founder webinar (~$5M revenue/48 employees, June
2025); no independent founder quote, press profile, or registry record
corroborates this. The company's own "about" page (checked directly)
makes no funding/independence statement at all and instead shows a
headcount jump to 70+ by 2026 -- a discrepancy worth noting. Could not
search the Dutch KvK business register directly (the search tool
returned no results, likely requiring JS the fetch tool can't
execute), so this remains an unverified, single-aggregator-sourced
claim rather than the absence-of-record or founder-statement tiers
used elsewhere in this file. Left out on sourcing-thinness grounds;
worth re-checking if a primary-source founder statement or KvK record
surfaces.

## Talent management

- **Faved** (London, UK) — https://faved.com — creator sponsorship
  marketplace connecting creators with brand deals (takes a
  percentage of gross bookings rather than a SaaS subscription),
  co-founded 2022 by CEO Stephen Titus and CTO Thushaan Rajaratnam.
  Verified via UK Companies House: legal entity FAVED LTD (#14190566,
  incorporated 23 Jun 2022), persons-with-significant-control filing
  shows exactly two PSCs, both individuals -- Titus and Rajaratnam,
  each holding >25-50% of shares/voting rights with rights to
  appoint/remove directors -- no corporate or institutional
  controller. A GetLatka founder interview (Aug 2026, Titus on
  record) reports "Outside Funding: $0 (bootstrapped)," ~$50M
  lifetime GMV processed, and the company on track for ~$1.2M net
  revenue for the year -- below this watchlist's $5M revenue
  threshold, but included under the sub-threshold precedent given the
  registry-verified PSC tier (this file's strongest verification
  tier) plus a direct, attributable founder funding statement.
  CAUTION: do not conflate with "Fave" (no "d"), an unrelated US app
  for superfans that raised a $2.2M seed round in 2021 per TechCrunch
  -- this entry is specifically about Titus/Rajaratnam's London-based
  FAVED LTD (faved.com). roster_gmv/commission_rate are left blank
  rather than back-calculated from the lifetime GMV figure, which is
  cumulative-since-launch, not an annual figure.

- **Blogapalooza** (Taguig City, Philippines) —
  https://blogapalooza.ph — influencer marketing company (legal entity
  Blogapalooza Inc. per a Bossjob company listing), founded as an
  industry event in 2011 and formally incorporated in 2015, run by
  solo founder/CEO Ace Gapuz (original founders reportedly handed over
  all company assets to her in 2015 per Adobo Magazine); offers
  influencer marketing, content production, and a talent management
  division, BX Talent Management, representing a network described as
  50,000+ content creators across the Philippines. A Net Influencer
  profile (July 2025, an established creator-economy trade outlet used
  elsewhere in this file) states in its own narration that Ace "has
  bootstrapped Blogapalooza without external investment," and quotes
  her describing herself as a "solo founder" -- this is the outlet's
  own framing rather than a direct founder funding quote, and it is a
  single source, so flagged as a single-dedicated-outlet case per this
  file's usual caveat. No Philippines SEC registration record could be
  retrieved (the registry needs a direct/paid lookup, no public search
  API found), and no revenue, profit, or headcount figures were found
  anywhere, so all financial-driver fields are left blank; a reported
  ~65M peso (~$1M) campaign "media value" figure for a client is ad
  value generated for a brand, not Blogapalooza's own revenue, and is
  not used. First Philippines entry.

- **Nadia** (Tokyo, Japan) — https://nadia-corp.co.jp — cooking-creator
  management/media company (operates the recipe media platform
  "Nadia" and manages a roster of 980+ cooking creators/food
  researchers/influencers known as "Nadia Artist," per the company's
  own site as of May 2025) plus an advertising/PR production arm.
  Founded July 2012 (as OCEAN'S, renamed Nadia Corp) by Yoshiki
  Katsuragi, a former Sony Music Entertainment promoter and Recruit
  alumnus. First Japan entry. Explicitly confirmed by the founder in a
  dedicated interview with Sogyo Techo (創業手帳, a Japanese
  entrepreneurship/startup-support media outlet, published Jan 2025):
  the article states directly ("実は外部から資金調達をしていない同社です
  が" -- "in fact, this company has not raised funding from outside")
  that the company has grown without external fundraising. The
  company's own corporate page confirms founding date, capital (JPY
  10M), 41 employees (end Jan 2026), and executive team -- a
  primary-source company disclosure, though not an independent
  government registry/PSC-equivalent check (Japan's corporate registry
  doesn't expose ownership data as freely as UK Companies House or
  Australia's ABR). Media platform reports 20-22 million monthly users
  and 180,000+ published recipes; the Nadia Artist roster has 74-82
  million combined social followers (per company press releases,
  2026). No revenue figure found anywhere despite searching Japanese
  credit-research databases (Teikoku Databank/Tokyo Shoko Research
  weren't accessible via this tool), so roster_gmv/commission_rate are
  left blank -- included given the explicit, attributed, on-record
  founder statement on funding and the roster size kept as
  informational context. A separate, unrelated Tokyo company also
  named "株式会社ナディア" (DECEM, a creative/web-design agency founded
  ~2004 in Roppongi/Akasaka) was explicitly checked and ruled out as a
  name collision -- not to be confused with this entity.
- **Clicks Talent** (West Hollywood/Los Angeles, US) — https://clickstalent.com
  — influencer talent management agency representing 5,000+ creators
  across 65+ countries and 150+ niches, founded 2017 by CEO Abraham
  "AB" Lieberman. Net Influencer reports the agency "invested $250,000
  of its own capital" building an internal marketplace platform
  (Zano) and explicitly states the agency "chose not to seek outside
  investment," attributing this to confidence in its own finances --
  a direct, attributable statement, not a secondhand aggregator claim.
  This tool's own SEC EDGAR full-text search for "Clicks Talent"/
  "Clicks Talent Inc"/"Clicks Talent LLC" (Form D filter) returns zero
  hits across all variants. A similarly-named but separate company,
  "Clicks"/"Clicks Technology" (per Seedtable, with a reported ~$500K
  seed round), was explicitly checked and ruled out as a name
  collision. Revenue reported at $5M+ annually per Net Influencer
  (article references the company's "seventh year," i.e. ~2024),
  clearing this watchlist's threshold; a separate MarketingSherpa-
  sourced figure (mid-seven-figures, ~$1M paid to influencers in the
  prior year) is roughly consistent. No clean roster_gmv/
  commission_rate breakdown disclosed, so those fields are left blank.
- **Underscore Talent** — https://www.underscoretalent.com — founded by
  ex-Studio71 execs, 2021 — https://deadline.com/2021/01/underscore-talent-management-agency-formed-michael-green-reza-izad-dan-weinstein-1234682202
- **Shine Talent Group** — https://shinetalentgroup.com — described as
  having "remained independent" — https://www.netinfluencer.com/shine-talent-groups-jess-hunichen-advocates-for-creator-value/
- **VRAI Digital** — https://vraidigital.com — solo-founded 2019 — https://shoutoutla.com/meet-molly-tracy-ceo-founder-of-vrai-digital-boutique-talent-management-agency/
- **86 Talent** (UK) — https://86talent.com — founded 2023 by Melissa
  Ritchie, a former influencer herself. Verified via UK Companies House
  (Eightysix Talent Ltd, #14445061), persons-with-significant-control
  filing —
  https://find-and-update.company-information.service.gov.uk/company/14445061/persons-with-significant-control
  — confirms Ritchie as sole controller, an individual holding 75%+ of
  shares and voting rights, no institutional/corporate entity listed.
- **AFK Creators** (London, UK) — https://www.thisisafk.com — gaming/esports
  talent management agency founded 2018 by Matt Woods, starting from his
  living room — https://theclick.news/afk-creators/ — explicit founder
  quote: "It was all self-revenue generation... we don't have a board to
  answer to" (same article). Verified via UK Companies House (AFK Creators
  Ltd, #11771069, incorporated Jan 2019),
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/11771069/persons-with-significant-control
  — confirms Matthew Woods (50-75% of shares) and Haodong Zhang (25-50%)
  as the only controllers, both individuals, no institutional/corporate
  entity listed. IMPORTANT: several unrelated companies share the generic
  "AFK" name at Companies House (AFK Group Limited #11073561, PSC Alim
  Firoz Karmali; AFK Studios Group Ltd #12575969, PSC Earle Peter Brent
  Arney) -- both entirely unconnected to Woods. This entry cites only AFK
  Creators Ltd #11771069, the one actually matching Woods by name, after
  explicitly ruling the other two out -- a name-collision risk analogous
  to the "Ghost" Form D false-positive elsewhere in this file. Companies
  House lists 20 employees for this specific Ltd; press describes the
  wider "AFK Group" umbrella (which includes ventures beyond talent
  management) reaching 98 employees by 2026, but that figure isn't
  isolated to this entity so wasn't used. No company-specific revenue or
  roster GMV found.
- **Trend** (Nashville, Tennessee) — https://www.trendmanagement.com —
  influencer marketing/talent management company (divisions incl. Trend
  Social, Trend Elevate, Trend Athletes); founded Jan 7, 2019 by Ted Raad,
  a former Hewlett-Packard IT M&A employee. Explicit founder quote: "My
  only startup costs were a laptop and internet" —
  https://www.entrepreneur.com/building-a-business/this-dads-side-hustle-led-to-80-million-a-year-my-only-startup-costs-were-a-laptop-and-internet
  — this tool's own SEC EDGAR full-text search returns zero Form D
  filings across "Trend," "Trend Inc," "Trend LLC," and "Trend
  Management." Represents 130+ creator clients; roster_gmv=$80,000,000 is
  company-reported ("secures approximately $80 million in brand deals
  annually"); commission_rate=15% is a benchmark, not disclosed. ~100-110
  employees per company reporting/press.
- **Creators Inc** (Los Angeles) — https://creatorsinc.com — talent
  management agency for subscription-platform creators (OnlyFans-style
  monetization); founded ~2019, incorporated in Florida Sept 2022 by
  Andrew "Andy" Bachman —
  https://www.entrepreneur.com/building-a-business/how-creators-inc-ceo-andy-bachman-built-the-business-behind-creator-fame
  — explicit founder quote: started "with no investors, no partners, and
  just one phone." This tool's own SEC EDGAR full-text search returns
  zero Form D filings for "Creators Inc" or "Creators Agency." Manages
  400+ creators. Revenue claims in circulation ("$60M in year one," "$1B+
  in sales, $300M+ EBITDA") come from a money-focused podcast and a
  MarketRealist profile rather than business journalism, and don't
  distinguish company revenue from creator/platform GMV -- treated as
  unreliable and not used; roster_gmv/commission_rate left blank.
- **johanna b. voss Agency** — https://www.johannavoss.com — founder
  self-funded via consulting income — https://www.johannavoss.com/how-i-became-an-influencer-talent-manager-and-built-an-agency/
  — published commission-rate guidance — https://www.johannavoss.com/how-much-percentage-do-influencer-managers-take/
- **Insanity** (London/LA) — https://insanity.com — B Corp certified,
  founded 1997 by Andy Varley, who describes it as "a completely
  independent company with a positive balance sheet and zero debt" —
  https://www.managementtoday.co.uk/one-founder-launched-global-talent-agency-teenage-bedroom/interviews/article/1793974
  — B Corp status — https://www.bcorporation.net/en-us/find-a-b-corp/company/insanity-group/
  — headcount via LinkedIn (~136 employees, Aug 2025) — note: runs a record
  label as a partnership with Sony Music UK, a content joint venture rather
  than equity investment, flagged in the CSV note for transparency.
- **Scooperz** (Breda, Netherlands) — https://scooperz.com — described as
  "the largest and most successful independent social media and influencer
  agency in the Netherlands"; founded 2011 by Esther Goos. No funding
  rounds found on Crunchbase. First Netherlands entry in this subsector.
- **Get Social With Lily** (UK) — https://www.getsocialwithlily.co.uk —
  founded 2024 by Lily Mae Herridge-Baker. UK Companies House #15990304,
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/15990304/persons-with-significant-control
  — confirms Herridge-Baker as the sole controller, an individual holding
  75%+ of shares and voting rights, no institutional/corporate entity
  listed. Second watchlist entry verified directly via a national company
  registry (after UGCers).
- **Blinding Talent** (UK) — https://www.blindingtalent.com — independent
  music artist management/marketing consultancy founded 2021 by Mark
  Adams (28 years in music TV, ex-Channel 4/Bauer/Emap) and Scott Monks —
  https://musically.com/2026/08/13/from-the-box-to-blinding-talent-mark-adams-on-28-years-shaping-music-tv-and-artist-careers/
  — verified via UK Companies House #13246982,
  persons-with-significant-control filing —
  https://find-and-update.company-information.service.gov.uk/company/13246982/persons-with-significant-control
  — confirms Mark Steven Adams and Scott Anthony Monks by name as the
  only controllers, each an individual holding 25-50% of shares, no
  institutional/corporate entity listed.
- **L3TCRAFT** (Madrid, Spain) — https://www.l3tcraft.com — founded 2013
  by four YouTubers (Alexelcapo, Tonacho, Chincheto77, and Aitor
  "Milicua" Fernandez, confirmed founder/COO via LinkedIn) as the first
  YouTubers agency in Spain; LinkedIn lists it as "self-owned," 11-50
  employees; no funding rounds found. Not verified via a Spanish company
  registry (no accessible free registry found). First Spanish-speaking
  market entry in this subsector.
- **Side** (Sao Paulo, Brazil) — https://sideco.com.br — founded 2017 by
  Larissa Calheiros and Tatiane Medeiros, reportedly starting with R$400
  in capital —
  https://www.poder360.com.br/poder-empreendedor/empresarias-abrem-agencia-de-marketing-com-investimento-de-so-r-400/
  — Exame headline: "Sem investimento inicial, elas criaram agencia de
  marketing de influencia" —
  https://exame.com/negocios/sem-investimento-inicial-elas-criaram-agencia-de-marketing-de-influencia-e-miram-r-36-mi-em-2025/
  — real disclosed revenue R$32M (2025) per Forbes Brasil —
  https://forbes.com.br/forbes-mkt/2026/04/infomercial-side-co-uma-decada-moldando-a-creator-economy/
  — not verified via a Brazilian company registry; first Brazil/LATAM
  entry and first Portuguese-speaking market entry in this subsector.
- **Johnson & Laird** (Auckland, New Zealand) — https://johnsonlaird.com —
  talent agency (actors, voice artists, presenters, MCs, plus a dedicated
  content-creators/social-influencer division "J&L Creators"); founded
  2002 by Imogen Johnson, celebrating its 25th year in 2026 —
  https://www.nzherald.co.nz/lifestyle/society-insider-nz-talent-agency-johnson-laird-celebrates-25-years-imogen-johnson-shares-biggest-moments/premium/TGI4M5P3AFAD3IGWWPPAANPWNI/
  — verified via the New Zealand Companies Register (company #1168630) —
  https://app.companiesoffice.govt.nz/companies/app/ui/pages/companies/1168630/shareholdings
  — shareholder list: Imogen Johnson (92%+1%), Theresa Maria Healey (6%),
  Dennis Johnson (1%) -- all individuals, no institutional/corporate
  shareholder. First watchlist entry verified via New Zealand's company
  registry. Third-party sources cite $5.9M revenue (not a company
  disclosure, treated cautiously) and 16 staff per the NZ Herald profile
  (other sources cite 14 or 42 -- 16 used as the most recent primary
  source). No verified roster GMV or commission rate -- real revenue is
  cited for reference only, not fed into the model, same treatment as
  Side (Brazil). First New Zealand entry.
- **Liquorice** (Grey Lynn, Auckland, New Zealand) — https://www.liquorice.co.nz
  — influencer/talent agency founded 2020 by Gina Williams-Folau and
  Greer Bland, both previously at Undertow Media (Bland as founder,
  Williams-Folau as a long-time senior director) — Tracxn: unfunded.
  Verified via the New Zealand Companies Register (LIQUORICE LIMITED,
  company #8126798) —
  https://app.companiesoffice.govt.nz/companies/app/ui/pages/companies/8126798/shareholdings
  — shareholder list: Greer Elizabeth Bland (50%) and Gina Rae Williams
  (50%), both individuals, no institutional/corporate shareholder. Second
  New Zealand entry verified via that registry. Revenue is only a vague
  third-party range ($1-5M) and headcount only 5-9 (ZoomInfo/SignalHire),
  neither a reliable disclosed figure, so no roster GMV was computed;
  commission_rate=15% is a benchmark, not disclosed. Likely below the $5M
  threshold at current scale.
- **Monk Entertainment** (Mumbai, India) — https://monk-e.in —
  talent management/influencer marketing/video production agency (90+
  creator roster, incl. co-founder Ranveer Allahbadia aka BeerBiceps),
  co-founded Jan 2018 by Ranveer Allahbadia and Viraj Sheth. Real
  ROC-filed (India's Registrar of Companies) financials reported by
  Entrackr —
  https://entrackr.com/fintrackr/ranveer-allahbadias-monk-e-nears-rs-100-cr-revenue-in-fy24-profit-jumps-59-8720990
  — revenue from operations Rs 97.8 crore in FY24 (~$11.7M), up from Rs
  95.8 crore in FY23; profit Rs 7.23 crore in FY24 (+58.9% YoY) — clears
  the $5M threshold on audited-style regulatory filings, a stronger data
  point than most international entries here. 101 India-based employees
  per Great Place to Work certification
  (https://www.greatplacetowork.in/great/company/monk-entertainment).
  No funding round, investor, or shareholder found anywhere despite
  checking Entrackr/Inc42/Tracxn-style sources, which reliably cover
  Indian funding news and would very likely have reported a round for a
  company this prominent (won "Influencer Agency of the Year" 2024 per
  exchange4media) -- an absence-of-record inference rather than a
  registry-verified PSC-equivalent, since the exact MCA/CIN entity name
  couldn't be pinned down to check directly (same gap as other India
  attempts in this file, e.g. Mad Influence). No roster_gmv/
  commission_rate breakdown disclosed, so left blank. First India entry.
- **Dot Media** (originally Kanpur, now Mumbai, India) —
  https://dotmediabase.com — influencer marketing/talent management
  agency founded August 2020 by Shubham Singhal, Vaibhav Pathak, and Om
  Singh (started by managing creators from the founders' Kanpur
  hometown during COVID lockdown, relocated to Mumbai Oct 2021). Legal
  entity Dot Media Solutions Private Limited (CIN U22300UP2018PTC111527)
  confirmed via aggregator director-registry data: Singhal (DIN
  08310367) and Pathak (DIN 08310368) both listed as director AND
  individual promoter -- roughly analogous to a PSC filing, though
  sourced via a secondary aggregator since direct MCA/Zaubacorp lookups
  were blocked (403) rather than the primary registry itself. No funding
  found for this entity despite checking Entrackr/Inc42/CB Insights --
  explicitly distinguished from a same-founder-named earlier venture,
  "Muse Dot Media" (New Delhi, founded 2015, ~$1M raised, last round Oct
  2019), confirmed to be a separate, earlier company (different
  CIN/registration state/year), not this one. Co-founder Singhal
  publicly stated the agency surpassed INR 100 crore (~$12M) in revenue
  over the 2024 calendar year —
  https://www.impactonnet.com/more-from-impact/dot-media-surpasses-rs-100-crore-revenue-rebrands-to-lead-influencer-marketing-10008.html
  — with a roster of 160+ creators/celebrities and 145 employees (up
  from a founding team of 7). Second India entry.
- **TuManag3r** (Malaga, Spain) — https://tumanag3r.com — influencer/
  talent management agency (legal entity TUMANAG3R INFLUENCERS
  MANAGEMENT AGENCY SL, NIF B67828301, incorporated 26 Nov 2021),
  founded by CEO Vicente Mirasol Villalobos. Works with a network of
  2,000+ Spanish-speaking and international creators across 30+
  countries, including a Dec 2025 Mexico-market launch anchored by
  Fernanfloo, a major Spanish-language YouTube pioneer. First Spain
  entry. Verified via the company's own Spanish Mercantile Registry
  filing (Infonif): a 2026-registered capital increase shows total
  subscribed share capital at only EUR3,334.00 (up from EUR3,000) --
  a nominal, founder-scale figure rather than an institutional capital
  raise, the same quantitative-registry-check approach used for
  Youdji/Finller SAS (France) earlier in this file. No funding round,
  investor, or startup-press record found anywhere despite extensive
  Spanish trade coverage (El Espanol, Marketing Directo, Emprendedores)
  that has covered the company repeatedly -- an absence-of-record
  inference rather than an explicit founder quote. Revenue reported at
  ~EUR3M in 2025 (~$3.2M, per an Emprendedores founder profile) with
  EUR6M cumulative revenue since the 2021 founding and 149% YoY growth
  in 2024 -- company-sourced figures, below this watchlist's $5M
  threshold, but included given the unusually concrete registry-based
  absence-of-institutional-capital signal, consistent with the
  sub-threshold-inclusion precedent used elsewhere (Publer, Feedalpha,
  KPI Media, Selar). No roster_gmv/commission_rate breakdown disclosed,
  so left blank rather than guessed.

### Excluded (verified funded, acquired, or wrong category)
Soy Olivia / SO Media Group (Madrid, Spain -- pioneer influencer
representation agency, founded 2015 by married co-founders Daniela
Rodriguez and Javier Garcia-Gallo, with Eduardo Garcia Alier; clients
incl. the Pombo sisters) -- a 2022 Capital Riesgo press release
confirms investment fund Nazca Capital took a stake in the company
that year, after which it expanded into a GenZ/entertainment-focused
division and rebranded as SO Media Group (reported revenue ~EUR16-18M
in 2023/2024) -- funded since 2022, not bootstrapped.
X10 Media (Singapore -- influencer-marketing/talent agency founded 2016
by Sky Lim, starting with S$20,000 capital and grown to seven-figure
revenue per a Yahoo/Malaysia profile) -- marketing-interactive.com
reports a stake acquisition by digital brand consultancy 8traordinary,
and the company was fully acquired by TheSmartLocal (TSL) Media Group
in March 2024 (Lim now serves as Regional Business Director for the
group) -- a "was independent, since acquired" case like SocialPilot/
Uscreen/Make Influence elsewhere in this file, no longer independent.
Creatory (Ho Chi Minh City, Vietnam -- talent management/influencer
marketing/content production MCN, founded 2015 by CEO Jay Jin) -- a
Dec 2019 Vietcetera profile reports the company had "recently bagged
a new seven-digit round of funding" (amount/investors undisclosed) --
funded, not bootstrapped.
Make Influence (Denmark -- "first creators marketplace for
performance driven influencer marketing," founders incl. Mads Zebis
Andersen) -- acquired by Custimy in June 2023 (terms undisclosed);
CB Insights separately lists a small funding round (~$70K) with
investors incl. Custimy, Beyond Beta, and CVX Ventures -- acquired
and funded, not bootstrapped.
Zanahoria Azul (Miami -- influencer talent management agency focused on
US Hispanic/LatAm creators and brands, operating across the US, Mexico,
and Colombia) -- a 24-7pressrelease.com announcement dated April 2026
reports 617 Collective (a holding company that invests in founder-led
creative/marketing/talent agencies in the creator economy) acquired the
agency; no prior funding history found and the release frames this as a
"partner-holdco" capital/operational-support deal rather than a sale to
a VC, but it is no longer an independent company -- a "was independent,
since acquired" case like X10 Media/SocialPilot/Uscreen/Make Influence
elsewhere in this file.
Influur (Miami, US, Latina-founded -- two-sided creator-brand
marketplace, co-founded ~2020 by Alessandra Angelini, Valeria
Angelini, Paula Coleman, and Fefi Oliveira) -- GetLatka describes it
as having grown to "$3.5M in revenue without raising any venture
capital or outside funding," but independent press (TechCrunch,
Tubefilter, RefreshMiami) confirms a $5M seed round in 2022 led by
Point72 Ventures (with celebrity angels incl. Sofia Vergara and
Thalia) and a $10M Series A in Nov 2024 from Point72 Ventures and
HTwenty Capital, bringing total funding to $15M+ -- funded, not
bootstrapped, another aggregator "no funding" claim proven wrong by
independent verification, same pattern as Involve Asia/Bombayworks/
Lafluence elsewhere in this file.
Hoopygang (Milan, Italy -- AI-assisted influencer marketing/creative
company founded 2017) -- confirmed funded via StartupItalia/Fortune
Italia: raised a EUR1.25M round (Oct 2023) led by CDP Venture Capital
(through its Fondo Rilancio Startup) and Nana Bianca, a Florence-based
startup studio/accelerator; CB Insights corroborates with a Seed VC
round totaling ~$1.32M. Funded, not bootstrapped -- a GetLatka listing
suggesting it reached "$3M revenue without raising any venture capital"
is wrong, another aggregator error consistent with this file's repeated
findings elsewhere.
LifeTube (Poland/Central-Eastern Europe -- self-described largest
multi-channel YouTube network/influencer marketing agency in CEE --
sold a controlling stake to investment fund Altus TFI in 2016 per
Polish press (Spider's Web) -- no longer independent),
Vizz Agency (Barcelona, Spain -- Spain's leading YouTuber/streamer
representation agency, clients incl. Ibai Llanos, El Rubius, Willyrex;
acquired by Webedia in 2021), GG Talent Group (Naperville, Illinois --
raised a $20M Series A led by
Coral Tree Partners, spring 2022, then acquired by Loaded on Mar 12,
2024), Elusive Talent Agency (Montreal, Canada -- no funding rounds found, but
acquired by Gameaddik on Jan 31, 2024, so no longer independent),
Madeviral (Singapore -- gaming-influencer marketing agency founded 2016,
40,000+ gaming creator network, offices incl. Thailand/Indonesia) -- no
funding rounds found, but Nasdaq-listed GCL Global Holdings announced a
non-binding MOU on Oct 16, 2025 to acquire up to 51% equity, pending due
diligence/regulatory approval -- treated as no longer independent/in the
process of becoming so even though the deal wasn't confirmed closed),
L'AGENCY
(Amsterdam, Netherlands -- acquired by PCV Group on Nov 28, 2024), Night Media (raised $70M from StepStone Group, Founders Fund, House
Capital, K5 Global, PagsGroup, and runs its own $100M VC fund —
https://www.tubefilter.com/2026/02/17/night-70-million-funding-round/ —
removed 2026-08; previously kept as a control case, now dropped entirely
per user direction), Select Management Group (Artists First acquired a
minority stake in Feb 2020 — https://www.hollywoodreporter.com/business/business-news/artists-first-acquires-stake-influencers-management-firm-select-1279882/
, https://www.tubefilter.com/2020/02/19/artists-first-minority-stake-select-management-group/
— Artists First is majority-owned by Propagate, an institutionally-backed
media company; removed 2026-08 per user direction, superseding the earlier
"no institutional equity funding found" read, which predated this
ownership check), Fixated ($62.8M total incl. Eldridge Industries),
Digital Brand Architects (acquired by UTA), Symphony Talent Agency (wrong
category -- corporate recruitment marketing, PE-owned), Beckham Media
(wrong company -- a Pittsburgh PR firm), Amra & Elma (brand-side agency,
not a talent roster), The Digital Fairy [talent mgmt search] (couldn't
confirm it manages a roster rather than running brand campaigns -- it's
included in this watchlist under the agency subsector instead, see above),
Treasure Hunter (Seoul, South Korea -- South Korea's first independent
MCN, founded 2015 by Song Jae-yong -- but raised institutional capital
from SK Telecom ($4.3M), Industrial Bank of Korea, DSC Investment, and
Link2 Infotainment, and pursued a stock-exchange listing rather than
staying independent), SWAI (Warsaw/Berlin -- UGC/nano-influencer agency
founded by Oliwia Dumnicka; UK-registered SWAI LTD Companies House PSC
filing confirms Dumnicka as sole individual controller, no institutional
entity -- genuinely founder-owned, but only ~4 employees and no revenue
disclosed anywhere, clearly too small to approach the $5M+ threshold, so
left out on size grounds rather than a funding concern),
The Independents (Paris -- $400M raised, latest round Private Equity,
investors include Cathay Capital, TowerBrook Capital Partners, and FL
Entertainment per Crunchbase; grown via acquisitions of creative/PR
agencies), Prodigy Agency (esports talent representation, founded 2017 --
CB Insights shows $1.21M raised at Seed stage, so not bootstrapped),
The Right Fit (Darlinghurst, Australia -- talent/creator marketplace
co-founded 2016 by Taryn Williams and Aurelien Labonne -- raised $750K
seed from AirTree Ventures and SoGal Ventures per Crunchbase, then
exited to international acquirers in 2023 -- funded and acquired),
Tier One Entertainment (Philippines -- esports/gaming talent agency
founded 2017 by Alodia Gosiengfiao, Tryke Gutierrez, and Brian Lim --
raised institutional capital from BITKRAFT Esports Ventures, then a
Pre-Series A led by Gobi Partners' Gobi-Core Philippine Fund with Warner
Music Group, Octava, Kayac Inc., and Atlas Ventures participating, and a
subsequent Series A totaling $8.25M -- funded, not bootstrapped),
OML / Only Much Louder (Mumbai, India -- artist management, live
events, and content production co-founded by Vijay Nair and Girish
Talwar) -- CB Insights and a 2016-era Quartz profile confirm a May 2015
corporate minority investment from The Times Group (via the Jain
family's fund) and CA Media (The Chernin Group's Asian arm) -- funded,
not bootstrapped), 8Bit Creatives / Bit Extra (Mumbai, India -- gaming
talent management agency founded by Animesh Agarwal aka "8Bit Thug";
launched a brand-solutions arm "Bit Extra" in 2022) -- no funding or
revenue figure found, but a July 2026 FIR (criminal complaint) was
filed by gaming creator Kaashvi "Kaash Plays" Hiranandani alleging
systematic financial fraud against 8Bit Thug/8Bit Creatives -- an
unresolved legal/integrity red flag, not a funding issue, but
sufficient on its own to exclude pending resolution; wrong category to
re-check via the usual funding-status lens. Online Performers Group
(San Diego -- Twitch streamer talent management agency co-founded 2014
by Omeed Dariani and his wife, managed streamers incl. Kitboga) -- this
tool's own SEC EDGAR search returns zero Form D filings, and a 2017
article reported $1-4M-ish revenue (low-to-mid seven figures,
doubling) and 15 employees, but all data found is from 2017-2018 with
no confirmation the company is still operating under this name, and
separately Dariani reportedly stepped down from a streaming-agency
leadership role following harassment allegations from a former Overwatch
employee (date unconfirmed) -- both a data-staleness problem and an
unresolved integrity concern. Left out on both grounds. DCT Agency
(Jakarta/BSD City, Indonesia -- talent management/digital advertising
agency founded by David Nugroho, 500+ affiliated creators/talents,
77.8B views in 2022) -- Indonesian business press (CNBC Indonesia,
Katadata, Bisnis.com) confirms a 2023 pre-Series A round led by Sinar
Mas Land's corporate venture arm Living Lab Ventures (undisclosed
amount) -- funded, not bootstrapped.

**Inconclusive, not added (needs further diligence before re-checking):**
MonRae Management Ltd (Gerrards Cross, UK -- talent management/
production company founded April/Feb 2021 by former Gleam Futures
and Endemol Shine talent managers Bronagh Monahan and Elspeth Rae;
roster incl. major creators DanTDM (26.8M YouTube subscribers) and
TommyInnit (50M+ across channels); spawned a sister company, MonRae
Productions Ltd, after a Sky Kids TV deal) -- UK Companies House
gives the cleanest possible ownership signal: exactly 2 PSCs, both
named individuals (Monahan and Rae, each 25-50% of shares/voting
rights), no corporate or institutional controller, company number
13210524. BUT every annual accounts filing since incorporation
(2022 through the latest, Sep 2026) is filed under the "micro-entity"
regime, which requires turnover under GBP632,000/year -- a strong
signal the company itself books well under this watchlist's $5M
threshold despite managing mega-creators (the underlying creators'
own revenue doesn't flow through the management company as agency
revenue). No revenue or headcount figure found anywhere in press
(a 2023 corq.studio two-years-in interview with Monahan gives no
financials). Left out on revenue grounds -- unlike other sub-
threshold additions (Vidovo, EzyCourse, Faved), there is no specific
disclosed figure to anchor an inclusion decision on, only an
accounting-regime-based upper bound that points toward "too small,"
not a number to cite.
Apollo Endeavor (Nigeria -- revenue-sharing partnership/support
service for content creators, founded by Oladapo "OJ" Adewunmi,
supports 500+ creators incl. Mark Angel Comedy and other early
Nigerian YouTube/Facebook talent, ran a "clandestine" early Facebook
monetization vetting partnership before Nigeria was officially
eligible) -- a Feb 2026 BusinessDay interview has Adewunmi say "We
self-funded to bring participants from DRC, Ghana, Kenya, South
Africa, and beyond" for the company's African Creators Summit event,
but that statement is explicitly scoped to the summit's travel costs,
not a company-wide bootstrapped/no-investor claim -- no funding
round was found, but no clear no-funding statement either. A second
candidate source (Guardian NG's profile) returned HTTP 403 and
couldn't be read. Left out for lack of a clear company-level funding
signal; worth re-checking if the Guardian profile becomes readable or
a clearer founder statement surfaces.
Society 18 (US -- talent management agency for multicultural/
multiethnic (Black and Latino) content creators, founded 2019 by CEO
Pamela Zapata, ~45 creators on roster, 4 talent managers) --
multiple independent outlets (TheWrap, Entreprenista, Success, Net
Influencer) cover the company's growth and Zapata's self-reported
"$1M+ revenue within its first full year" figure, but none addresses
funding status one way or the other -- no bootstrapped claim and no
funding-round evidence found either way. Left out purely for lack of
any funding-status signal; worth re-checking if a founder interview
surfaces that specifically addresses financing.
Bloggers Delight (Copenhagen, Denmark -- influencer network/agency,
"Denmark's largest network of bloggers," founded 2011 by Henrik
Aamand Akselbo, confirmed active via Danish CVR registry #33582609,
10 employees) -- no revenue figure found anywhere (only a vague "95%
of revenue from digital advertising" quote, not an absolute number).
A third-party aggregator (danskcvrapi.dk) listed "BORRE GROUP ApS" as
a shareholder, but that entity traces to an unrelated Copenhagen
management-consulting founder (Patrick Borre Hansen), so this is
likely a data error rather than a real ownership link -- unresolved
either way since the official CVR/Virk registry page returned a 403
and couldn't be read directly. Left out on data-availability and
unverifiable-ownership-claim grounds.
Reveillon Creations (Kuala Lumpur, Malaysia -- talent management/
livestreaming platform for Malaysian creators, licensing 3Z LIVE's
Douyin livestreaming infrastructure, launched Sept 2026) -- it is a
subsidiary of Reveillon Group, not a standalone independent company,
so a single founder-controlled-entity check doesn't clearly apply;
also brand new (40 talents signed, targeting 500 by year-end) with no
revenue or funding figure found anywhere beyond press-release
coverage. Left out on both the subsidiary-structure and
too-new/no-financials grounds.
AR Agency (Dublin, Ireland -- Ireland's first and largest influencer
talent agency, 150+ creators, founded by Andrea Roche in 2013 as a
branch of her Andrea Roche Model Agency, established 2010) -- press
reports "over EUR500,000" in one year's revenue back in 2014 and a
separate, undated "EUR850,000 in profits" figure with no clear source or
year; the operating legal entity (A.R Models Limited, Irish CRO #480816)
has accounts on file, but SoloCheck paywalls the actual figures and
ownership details (same access issue as other Irish-registry checks in
this file). Left out on data-reliability grounds -- the only free
figures are either too old or too vague to establish current scale or
funding status. Born Bred Talent (Sydney, Australia -- TikTok-first
talent agency founded 2017 by Clare Winterbourn, first to launch TikTok
talent representation in Australia/NZ, 250+ creators) -- Tracxn: "has
not raised any funding yet," 10-14 employees. No revenue figure found
anywhere, and ASIC's company register returned 403 (consistent with
Australia's registry requiring an authenticated session, no free
ownership lookup found). Also note: Winterbourn stepped away from
day-to-day operations in 2026 in favor of a new managing director and
head of finance, described in trade press as a normal founder succession
rather than an acquisition -- no ownership-change evidence found either
way. Left out on data-availability grounds (no revenue to model, no
registry confirmation) rather than any specific funding concern.
Talenture Agency (live-streaming/TikTok LIVE talent accelerator, founded
2020 by Ashley Bidelspach and Anthonee Mandani) -- distinctive
creator-first model, taking no commission from creators and instead
getting paid directly by TikTok based on agency performance; manages
3,000+ creators across the US/UK/Australia with ~30 staff. No funding
history disclosed either way, no headquarters location specified, and
revenue is only an aspirational founder quote ("get to $2M in revenue
every month in diamonds") rather than a current disclosed figure. Left
out on data-availability grounds. Diwan Videos (Dubai, UAE, founded 2010
in Egypt by Ossama Youssef, HQ moved to Dubai 2013 -- MCN/influencer
talent network operating across Saudi Arabia, Iraq, Turkey, Pakistan,
Morocco, and India; manages hundreds of influencer accounts, 2.5B+
monthly views, 600M+ followers, ~3,000 campaigns for 200+ brands) -- no
funding round found either way in English- or Arabic-language press
(confirmed it is a distinct company from the similarly-named, separately
funded "Diwanee," a Lebanese women's digital media company that took a
$5M Webedia stake in 2017 -- a name-collision check, not a finding about
Diwan Videos itself). No revenue or headcount figure disclosed anywhere,
and no accessible UAE company registry (DED/free-zone registries are not
publicly searchable the way UK/NZ/France registries are). Left out on
data-availability grounds on both funding-status and revenue fronts.
Max Connectors (Sydney, Australia -- "Australia's first influencer
agency," founded 2013 by Lynette Phillips, sister company to
MAXMEDIALAB under the MAXNETWORK umbrella; 50+ talent on roster,
11-14 employees per directory estimates) -- company is listed as
"Privately Held" with no public revenue or funding figures found
anywhere; Australia's ASIC register (ownership/directors) remains behind
authentication as noted elsewhere in this file. Left out on
data-availability grounds. The Remarkables Group (Sydney, Australia --
founded 2012 by Lorraine Murphy, self-funded from personal savings in
her spare bedroom, Australia's first dedicated influencer talent agency)
-- strong bootstrap origin story and real early revenue (~$1-1.2M in its
first full year), but that figure is from 2012-2013 and far below the
$5M threshold even then, no current financials found, and Murphy sold
the business in Dec 2017 (co-founder Natalie Giddings became sole
owner) -- an ownership change muddies "founder-controlled" status even
if the sale wasn't to an institutional buyer. Left out on
data-staleness/below-threshold grounds. theSalt / Webfluential /
Nfinity Influencer (Sandton, South Africa -- influencer marketing
group spanning theSalt and sister platform Webfluential, 600,000+
opt-in creator network across 11 African markets) -- conflicting
founder credits across sources (Pieter Groenewald vs. Shayne Moore),
a muddled entity history (Retroviral launched Webfluential in 2013;
Nfinity Media later "acquired the license to run Webfluential in South
Africa"; theSalt is now described as "part of Nfinity Influencer"), and
one associated individual's LinkedIn profile self-describes as "a VC
funded Entrepreneur" without specifying which venture -- enough red
flags on both funding status and clean entity attribution that this
isn't a verifiable bootstrapped candidate as currently documented;
revenue estimates found ($2.4-7.7M, third-party aggregators only) would
clear the threshold if the funding/entity questions were resolved. Left
out on verification-gap grounds -- worth revisiting if a single clear
legal entity and funding history can be pinned down. Evolved Talent
Agency (Los Angeles -- esports/streaming talent agency founded 2016 by
lawyers Ryan Morrison and Michael Lee, representing major streamers
incl. xQc, Amouranth, and Kitboga) -- this tool's own SEC EDGAR search
returns zero Form D filings for "Evolved Talent Agency" (or variants),
and no funding rounds found on CB Insights/Crunchbase/Dealroom, but the
original 2016 launch coverage says the two founders "teamed up with the
Dutch merchandise company Fanfiber to start" the agency -- it's
genuinely unclear whether Fanfiber's role was a capital investment/stake
or purely an operational/merchandising partnership, and that ambiguity
was never resolved despite searching. No revenue or current headcount
figure found anywhere (an undated third-party estimate gives 11-50
employees). Left out on both the unresolved Fanfiber question and
data-availability grounds -- worth revisiting if the Fanfiber
relationship can be clarified or a revenue figure surfaces. Coastline
Creatives (talent representation agency for athletic/culinary/wellness
creators, founded 2018 by Regan Cleminson; deliberately small roster of
50-60 creators, brand partnerships incl. adidas) -- this tool's own SEC
EDGAR search returns zero Form D filings, and the company's use of
Gusto (a US-only payroll product) for hiring suggests a US entity
despite Cleminson being described as "London-based," but no explicit
bootstrapped/funding statement and no revenue or headcount figure were
found anywhere despite several searches. Left out on data-availability
grounds -- the deliberately-small-roster framing also raises doubt about
whether it clears the $5M threshold at all. CookIt Media (Los Angeles --
food/lifestyle creator talent management agency founded by former food
editor Laurie Buckle; founding year conflicts across sources, 2012 vs.
2014 vs. 2015) -- this tool's own SEC EDGAR search returns zero Form D
filings, and secondary profiles cite a No. 1,756 ranking on the 2020
Inc. 5000 (a real-growth-based award, if accurate), but inc.com itself
blocked direct verification (403) and the only revenue figure found is
an unverified $10-25M range from a sales-prospecting tool; employee
count also conflicts across sources (9, 11-50, 12). Left out on
data-verification grounds -- the EDGAR-clean result and Inc. 5000 claim
are promising, but no figure here is solid enough to cite with
confidence; worth re-checking with direct access to inc.com's archived
2020 list. TuManag3r (Malaga, Spain -- influencer management agency
founded 2021 by Vicente Mirasol, repping 27-30+ countries' worth of
creators incl. YouTuber Fernanfloo, who is also described as a company
"partner") -- Spanish registry listing shows Mirasol as sole
administrator (an ownership-control signal, though not a full
PSC-equivalent shareholder breakdown) and no venture-round reports found
anywhere; but the only revenue figure is a promotional "EUR6M cumulative
billing (EUR3M in 2025)" claim that reads like GMV/managed-campaign
value rather than company revenue, isn't independently verified, and
falls short of the $5M threshold even taken at face value. Left out on
revenue-reliability and threshold grounds. Momfluence (Toronto, Canada
area -- mom-creator influencer marketing agency/platform founded 2019 by
Chelsea Clark, connecting brands with 9,000+ mom creators across North
America, 500+ brand clients) -- a real, apparently substantial business
by reach, but no revenue, funding, employee count, or legal-entity name
was found anywhere despite several searches, so there's nothing to
verify bootstrapped status against or feed into the model. Left out
purely on data-availability grounds -- first Canada-linked talent_management
lead found, worth revisiting if a company name/registry record surfaces.
Famous Allstars / Allstars.id (Jakarta, Indonesia -- influencer agency
and marketplace platform, founded 2019, co-led by Alex Wijaya and
Syamsul Arief Rakhmadani, 20,000+ influencers on the platform) --
sources conflict directly: CB Insights lists a Seed-stage funding round,
while a separate aggregator (Prospeo) says "no funding" -- no
independent press coverage of an actual raise or investor was found
either way, and no reliable revenue figure exists. Left out on
source-conflict/verification-gap grounds rather than guessed in either
direction. Dulcedo (Montreal, Canada -- originally a modeling agency
founded 2008 by Karim S. Leduc, later adding an influencer/talent
management arm; now branded Dulcedo Group) -- no funding round or
investor found for the group itself, but its recent acquisition spree
(Influence+All Management and Sundae Creative in 2023; the
influencer-marketing startup Node in 2024 at a reported ~$13M valuation)
is unusual for a claimed-independent agency and raised the question of
PE backing -- a targeted search for private-equity involvement (e.g.
Novacap, Fonds de solidarite FTQ) found nothing either way. Third-party
revenue/headcount figures ($54.2M/84 employees) are unsourced
aggregator estimates. Left out on ambiguity grounds: the M&A activity
without any disclosed financing is a pattern worth re-checking rather
than a clean bootstrapped verification. Mythic Talent (talent
management arm of the OTK streamer collective, co-founded Feb 2023 by
Asmongold and TipsOut, led by CEO William Lucas) -- OTK's broader
no-VC framing has been reported, but that's about OTK overall, not
Mythic Talent specifically, and ownership structure is unclear (listed
as an OTK subsidiary alongside StarForge Systems and Mad Mushroom in
some sources). Also named as a defendant (alongside OTK Media Inc. and
King Gaming Labs Inc.) in a Nov 2025 lawsuit filed by streamer Mizkif --
an unresolved legal-risk flag independent of the funding question, same
treatment as 8Bit Creatives/Online Performers Group elsewhere in this
file. Left out on both funding-ambiguity and legal-risk grounds.
UnderCurrent Talent (Los Angeles, US -- creator management firm
founded Feb 2020 by Eric Bogard with partners Adam Bogard and Aaron
Hoffman; represents 300+ creators across ~12 verticals after two 2025
"acqui-hire" deals, Project15 and Next Step Talent) -- a Net Influencer
profile explicitly states the firm is "entirely bootstrapped and
self-funded," with ~30 managers working on commission splits rather
than salary. This tool's own SEC EDGAR search for "UnderCurrent"
returns an exact-match hit on "Undercurrent Holdings LLC" (two Form D
filings, May and Aug 2025), but checking the filings directly shows
this is a different, unrelated entity: a Wyoming LLC with a Sheridan,
WY registered address and a Texas-based sole managing member (Joshua
Dean Kirby) offering tiny ($300K) profit-participation agreements --
nothing to do with LA-based talent management. Flagging this
explicitly as a name-collision false positive (the normalizer strips
"Holdings" as a legal suffix, so a bare "UnderCurrent" query matches
it exactly) so a future run doesn't mistake it for evidence against
this company. That said, no revenue or employee-count figure was
found anywhere for the real UnderCurrent Talent, and the
unexplained-financing pattern behind its two 2025 acquisitions (same
shape as Dulcedo, Montreal, elsewhere in this file) warrants caution.
Left out purely on data-availability grounds -- nothing here can be
fed into the talent_management model without guessing.

## Control cases (intentionally included, known-funded)

- **Patreon** (software) — CIK 0001860300, Form D on file — validates the
  EDGAR check flags a real institutionally-funded company correctly.
