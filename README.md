# Ads by Tushar — Claude Skills & Plugins (adsbytushar)

The Claude skills and plugins I use, build and create at **[Ads by Tushar](https://adsbytushar.com)** (adsbytushar) to run Google Ads, find leads and make social content for service-based and home businesses in the USA, UK and Europe.

Curated by **Touhidul Islam Tushar**, Google Ads specialist since 2019. Some skills here I built myself; others are made by other creators and I use them in my work.

- Website: [adsbytushar.com](https://adsbytushar.com)
- LinkedIn: [linkedin.com/in/adsbytushar](https://www.linkedin.com/in/adsbytushar)
- Instagram / X / Threads: @adsbytushar
- Book a free call: [zcal.co/ppctushar/freecall](https://zcal.co/ppctushar/freecall)

## Download everything in one file

**[Download adsbytushar.plugin](https://github.com/ktushar11111-ai/adsbytushar-claude-skills/raw/main/download/adsbytushar.plugin)** (same file as a zip: [adsbytushar.zip](https://github.com/ktushar11111-ai/adsbytushar-claude-skills/raw/main/download/adsbytushar.zip))

One plugin with all 132 skills: the 81 skills below plus every skill from the 5 plugins.

- **Claude app, skills only (works on any account with Skills on):** download [adsbytushar-all-skills.zip](https://github.com/ktushar11111-ai/adsbytushar-claude-skills/raw/main/download/adsbytushar-all-skills.zip) and upload it once in Settings → Capabilities → Skills. All 132 skills come in as one skill.
- **Claude app (desktop / claude.ai):** open Customize → Plugins → upload the file, or drop it into a Claude chat and press Install.
- **Claude Code:** unzip it and run `claude --plugin-dir ./adsbytushar`, or use the one-command install below.

## Install

### Claude Code (one command)

Add this repo as a plugin marketplace:

```
/plugin marketplace add ktushar11111-ai/adsbytushar-claude-skills
```

Then install what you want:

```
/plugin install adsbytushar-skills@adsbytushar     # all 81 skills
/plugin install adcopilot@adsbytushar
/plugin install linkedin-agent@adsbytushar
/plugin install instagram-agent@adsbytushar
/plugin install youtube-agent@adsbytushar
/plugin install marketing@adsbytushar
```

Or run `/plugin` and pick from the list.

### Claude app (claude.ai / desktop)

1. Download this repo: **Code → Download ZIP**, then unzip it.
2. Pick a skill folder from `skills/` (for example `skills/google-ads-audit`) and zip that one folder.
3. In Claude go to **Settings → Capabilities → Skills → Upload skill** and upload the zip.

Repeat for each skill you want.

## Plugins

| Plugin | Version | Author | Skills |
|---|---|---|---|
| [adcopilot](plugins/adcopilot) | 0.2.13 | Atromx Intelligence ([source](https://github.com/AtromxIntelligence/adcopilot-claude-plugin)) | 8 |
| [instagram-agent](plugins/instagram-agent) | 1.0.0 | Jake Schincariol ([source](https://github.com/Jakeschincariol/instagram-agent-skill)) | 13 |
| [linkedin-agent](plugins/linkedin-agent) | 1.1.0 | Avi Grondin ([source](https://github.com/avi691/linkedin-agent-skill)) | 11 |
| [marketing](plugins/marketing) | 1.2.0 | Anthropic | 8 |
| [youtube-agent](plugins/youtube-agent) | 1.0.0 | Jake Schincariol ([source](https://github.com/Jakeschincariol/youtube-agent-skill)) | 11 |

## Skills

| Skill | What it does |
|---|---|
| [ab-hook-tester](skills/ab-hook-tester) | Generates two genuinely distinct hook variants for the same reel so you can post-test which opening actually wins. Use when the user says \"… |
| [ads](skills/ads) | Multi-platform paid advertising audit and optimization skill. Analyzes Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, and Amazon… |
| [ads-budget](skills/ads-budget) | Budget allocation and bidding strategy review across all ad platforms. Evaluates spend distribution, bidding strategy appropriateness, scali… |
| [ads-competitor](skills/ads-competitor) | Competitor ad intelligence analysis across Google, Meta, LinkedIn, TikTok, Microsoft, and Apple Ads. Analyzes competitor ad copy, creative s… |
| [ads-generate](skills/ads-generate) | AI image generation for paid ad creatives. Reads campaign-brief.md and brand-profile.json to produce platform-sized ad images using banana-c… |
| [ads-google](skills/ads-google) | Google Ads deep analysis covering Search, Performance Max, AI Max, Display, YouTube, and Demand Gen campaigns. Evaluates 80 checks across co… |
| [ads-landing](skills/ads-landing) | Landing page quality assessment for paid advertising campaigns. Evaluates message match, page speed, mobile experience, trust signals, form … |
| [agent-reach](skills/agent-reach) | MUST USE when user wants to 调研/research/搜索/search/查/找/look up anything on the internet — e.g. 全网调研 X / 帮我调研一下 X / 查一下 X / 搜搜 X / 看看大家怎么评价 X … |
| [ai-brain](skills/ai-brain) | Give Claude a permanent, searchable long-term memory using an Obsidian vault as the store. At the end of a session, summarize what mattered … |
| [analytics-readout](skills/analytics-readout) | Reads your reel insights and explains in plain English what to make more of and what to stop — no jargon. Use when the user says \"explain m… |
| [audience-personas](skills/audience-personas) | Build evidence-led social audience personas from customer interviews, comments, reviews, or CRM notes. |
| [b-roll-shot-list](skills/b-roll-shot-list) | Turns a script into a shoot-ready shot list — every clip, angle and visual you need to film, in order. Use when the user says \"what do I ne… |
| [best-time-scheduler](skills/best-time-scheduler) | Recommends the posting times and weekly cadence that fit your audience's actual activity windows. Use when the user says \"when should I pos… |
| [bio-profile-optimizer](skills/bio-profile-optimizer) | Rewrites your bio, name field and pinned-reel order to convert profile visits into follows and clicks. Use when the user says \"rewrite my b… |
| [brandvoice](skills/brandvoice) | Build a living, governed brand voice through the Brand Therapy discipline — an eight-stage process that treats a brand as the relational spa… |
| [call](skills/call) | Voice calls with Claude about your coding projects via Vapi. Use when you want to phone Claude, start a voice conversation, dial in for a pr… |
| [campaign-brief](skills/campaign-brief) | Use when a social campaign needs a decision-ready brief before anyone writes posts, books creators, or spends budget. Trigger phrases includ… |
| [caption-and-hashtags](skills/caption-and-hashtags) | Write the caption, hashtag set, and first comment for a reel or post. Use when the user says \"caption\", \"hashtags\", \"write the descript… |
| [carousel-builder](skills/carousel-builder) | Turns one idea into a swipeable carousel — slide-by-slide copy, a slide 1 that stops the scroll, and a last slide worth saving. Use when the… |
| [caveman](skills/caveman) | > |
| [collab-outreach](skills/collab-outreach) | Drafts personalized pitches to creators and brands for collab reels, shoutouts and partnerships. Use when the user says \"pitch a collab\", … |
| [comment-mining](skills/comment-mining) | Reads your comments and DMs to surface the questions, objections and exact phrases your audience uses — and turns them into content ideas. U… |
| [comment-responder](skills/comment-responder) | Turn every comment into a lead on autopilot. Claude watches your new comments, posts a friendly public reply (never a link), and DMs the com… |
| [community-engagement-plan](skills/community-engagement-plan) | Use when a team needs a deliberate, human-led plan for participating in comments, communities, or audience conversations around an approved … |
| [competitor-positioning](skills/competitor-positioning) | Use when you need to compare supplied competitor messaging with your approved product facts and find a credible point of difference. Trigger… |
| [competitor-teardown](skills/competitor-teardown) | Reverse-engineers a rival account's best posts into the patterns, hooks, and posting cadence actually driving their growth. Use when the use… |
| [content](skills/content) | Write content |
| [content-audit](skills/content-audit) | Reviews your last 30 posts to find what is worth doubling down on, what is dead weight, and the gaps to fill. Use when the user says \"audit… |
| [content-calendar](skills/content-calendar) | Turn a batch of ideas (or your content pillars) into a 2-week reel posting calendar with hooks, formats, and a daily plan. Use when the user… |
| [content-factory](skills/content-factory) | The whole setup in one command — run the entire reel factory end to end. Claude takes a proven viral format, studies it frame by frame, writ… |
| [content-pillar-builder](skills/content-pillar-builder) | Defines the 3-5 themes your account posts against, so every reel ladders up to a clear position. Use when the user says \"what are my conten… |
| [content-repurposer](skills/content-repurposer) | Turn one long-form source (blog post, podcast, YouTube video, webinar, transcript) into a batch of short-form reel ideas and scripts. Use wh… |
| [content-research](skills/content-research) | Turn Claude into a content research machine for any niche. Point it at any creator or account and it pulls their posts, finds the exact ones… |
| [create-viral-content](skills/create-viral-content) | / |
| [dm-script-writer](skills/dm-script-writer) | Writes the DM flow that turns an inbound comment or lead-magnet request into a booked call or a sale. Use when the user says \"write my DM s… |
| [explainer-default](skills/explainer-default) | Make a clean 45–90 s product demo video for any software product, rendered from code to MP4 with music. Use for product demos, launch videos… |
| [explainer-engaging](skills/explainer-engaging) | Make a 10–30 s one-take explainer where one hero element travels through a product's workflow, rendered from code to MP4. Use for story-driv… |
| [explainer-high-energy](skills/explainer-high-energy) | Make a 12–20 s high-energy motion-graphics promo for any product, rendered from code to MP4 with synthesised music. Use for hype reels, teas… |
| [fiverr-gig-optimizer](skills/fiverr-gig-optimizer) | Generates a research-backed Fiverr gig catalog — titles, tags, 3-tier pricing, descriptions, thumbnail specs, and a phase-based launch plan … |
| [google-ads-ad-copy](skills/google-ads-ad-copy) | >- |
| [google-ads-analysis](skills/google-ads-analysis) | > |
| [google-ads-analyzer](skills/google-ads-analyzer) | Provides expert-level analysis and diagnosis for Google Ads campaigns. Use this skill to interpret performance data via GAQL, diagnose Quali… |
| [google-ads-audit](skills/google-ads-audit) | > |
| [google-ads-competitor-analysis](skills/google-ads-competitor-analysis) | >- |
| [google-ads-keyword-research](skills/google-ads-keyword-research) | >- |
| [google-ads-math](skills/google-ads-math) | > |
| [google-ads-mcp](skills/google-ads-mcp) | > |
| [google-ads-quality-score](skills/google-ads-quality-score) | >- |
| [google-ads-write](skills/google-ads-write) | > |
| [hot-lead-outreach](skills/hot-lead-outreach) | Find hot leads outside freelance marketplaces, track them in a Google Sheet, and convert them with personalized DMs, follow-ups and a call. … |
| [humanize-writing](skills/humanize-writing) | / |
| [humanizer](skills/humanizer) | / |
| [linkedin](skills/linkedin) | General-purpose LinkedIn automation – fetch profiles, search people and companies, send messages, manage connections, create posts, and more… |
| [linkedin-comment-drafter](skills/linkedin-comment-drafter) | Draft a LinkedIn comment on someone else's post from its URL. Use when the user pastes a post URL and asks to comment, engage, or be first c… |
| [linkedin-content-planner](skills/linkedin-content-planner) | Generate a 7-day LinkedIn content plan from a theme, audience, and pillars. Produces per-day post pillar, format, hook type, CTA, posting ti… |
| [linkedin-dm-skill](skills/linkedin-dm-skill) | Write personalized first LinkedIn DMs and follow-ups to home service business owners for Ads by Tushar, using 11 conversation-starter templa… |
| [linkedin-engager-analytics](skills/linkedin-engager-analytics) | Pull the people who liked or commented on any LinkedIn post and segment them by ICP fit (peer / aspirational / prospect / other). Produces a… |
| [linkedin-growth](skills/linkedin-growth) | Two-phase LinkedIn lead pipeline driven by linkedin-cli. Phase A imports leads from a search URL or filters, qualifies them against a config… |
| [linkedin-hook-extractor](skills/linkedin-hook-extractor) | Reverse-engineer the hook formula from a viral LinkedIn post URL. Returns which of the 16 canonical 2026 formulas it uses (anaphora, R.I.P.,… |
| [linkedin-post-writer](skills/linkedin-post-writer) | Draft a new LinkedIn post from scratch using one of 16 2026 hook formulas (anaphora, R.I.P., year-pivot, time-anchor, curiosity-gap, contrar… |
| [linkedin-profile-optimizer](skills/linkedin-profile-optimizer) | Audit and rewrite a LinkedIn profile end-to-end for 2026: headline, About 7-step, Featured, banner, photo, Experience metrics, Skills, custo… |
| [linkedin-reply-handler](skills/linkedin-reply-handler) | Draft a reply to a specific existing LinkedIn comment from its URL. Use when the user wants to reply to a comment on any post, or follow up … |
| [linkedin-thought-leadership](skills/linkedin-thought-leadership) | Use when a founder, operator, or subject-matter expert needs a credible LinkedIn point of view based on work they can genuinely explain. Tri… |
| [linkedin-thread-monitor](skills/linkedin-thread-monitor) | Track which of your LinkedIn comments earned author replies. Flags the 6-24h warm-reply window where thread momentum peaks, classifies threa… |
| [modern-seo](skills/modern-seo) | Run a full Modern SEO job on a site or page across SEO, AEO, GEO, AIO and SXO. Use when the user says modern SEO, search visibility, AI sear… |
| [motion-broll](skills/motion-broll) | Turn a talking-head video and its transcript into motion-graphic B-roll timed to the speaker's words, in a one-shape morphing style. Use for… |
| [motion-design](skills/motion-design) | Code-only motion design pipeline (HTML seek(t) + Playwright + ffmpeg) for launch films, promos, showreels, LinkedIn/X videos, meme clips, mu… |
| [object-separation](skills/object-separation) | Separate a person, product or hand from the background in a video on the user's own computer with SAM 2, outputting a green-highlighted vide… |
| [paid-ads](skills/paid-ads) | Ads strategy and everything |
| [reel-builder](skills/reel-builder) | Turn a teardown (or a rough idea) into a finished, ready-to-shoot reel. Claude writes the beat-by-beat script in your voice and lays out the… |
| [remotion-motion-graphics](skills/remotion-motion-graphics) | Create and edit professional motion graphics videos with Remotion (React): intros, logo animations, Reels/Shorts, promos, captions, B-roll e… |
| [social-content](skills/social-content) | > |
| [sound-effects](skills/sound-effects) | Add a measured sound pass (cue list, beat-checked cuts, real CC0 SFX, -16 LUFS mix) to a motion-graphics video. Use when someone wants sound… |
| [story-sequencer](skills/story-sequencer) | Plans a multi-frame Instagram Story arc with polls, questions and a clear tap-through to your reel or link. Use when the user says \"plan my… |
| [thread-writer](skills/thread-writer) | > |
| [ugc-creator-brief](skills/ugc-creator-brief) | Writes a clear brief for a creator or freelancer to film a reel for you — hook, beats, dos and don'ts. Use when the user says \"brief a crea… |
| [utm-campaign-plan](skills/utm-campaign-plan) | Use when a campaign needs a consistent, approved way to label links so the team can distinguish sources and make later reporting possible. T… |
| [viral-carousel](skills/viral-carousel) | Finds the carousels that actually went viral in your niche, fetches every slide, breaks down why each one worked, and builds your own carous… |
| [viral-hook-writer](skills/viral-hook-writer) | Write scroll-stopping hooks for a short-form video (the first 1-3 seconds). Use when the user says \"hook\", \"reel hook\", \"opening line\"… |
| [virality](skills/virality) | Plan, script and review short-form videos (Instagram Reels, TikTok, YouTube Shorts) so they actually get watched, with hooks that do somethi… |
| [x-thread-strategy](skills/x-thread-strategy) | Use when a real lesson, analysis, launch explanation, or resource needs a structured X thread rather than a single post. Trigger phrases inc… |

## Credits
Skills and plugins made by other creators belong to their original authors and keep their original licenses. Plugin authors and licenses are listed in each plugin's `plugin.json` and `LICENSE`. Anthropic's proprietary built-in skills are not included.
