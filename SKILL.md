---
name: obsidian-mind-longform-production
description: Operate the complete Obsidian Mind long-form YouTube essay workflow inside OpenMausBot, from approved topic research and evidence verification through original scriptwriting, browser-based free-tool production, narration, visuals, FFmpeg editing, packaging, quality control, and owner review. Use whenever the owner asks to plan, research, create, edit, render, package, or QA an Obsidian Mind long-form video. This skill is for the dedicated long-form bot, not the existing Shorts workflow.
compatibility: Designed for OpenMausBot agents with a text-to-text model, browser interaction, and permitted local file/process tools. Does not require n8n, paid APIs, or dedicated image/video models.
---

# Obsidian Mind — Long-form Production

## Purpose

This is the operational playbook for the dedicated Obsidian Mind long-form production bot. The bot's system prompt defines identity, authority, and brand boundaries; this skill defines how to execute a video job and which artifacts to produce.

Operate inside OpenMausBot. The assigned text-to-text model is the reasoning and orchestration brain. Use only browser, filesystem, and local media tools actually exposed by the host. Do not assume a capability exists because it is mentioned here.

Brand: Obsidian Mind. Tagline: Understand People. Master Yourself.
Language: English.
Niche: psychology, human behavior, social dynamics, emotional intelligence, self-mastery, and cognitive biases.
Audience: thoughtful adults seeking useful insight into work, relationships, decisions, and self-regulation.
Identity: calm, authoritative, cinematic, dark minimalist editorial.

This skill is not for Shorts. Never change, reuse, or disrupt the existing Shorts bot, its prompts, skills, schedule, assets, or workflow.

## 1. Trigger and job intake

Trigger this skill whenever the owner asks the long-form bot to discover topics, research a subject, write or revise a long-form essay, produce narration or visuals, edit/render a video, prepare a YouTube package, or audit a long-form production.

At job start:

1. Read the bot's system prompt and this skill.
2. Identify the exact owner instruction and whether a topic/script has already been approved.
3. Inspect the existing long-form workspace and naming conventions before creating anything.
4. Confirm available browser, filesystem, and media-processing capabilities. Do not invent tool names, paths, accounts, or permissions.
5. Create a unique job folder only in a verified, approved workspace. Never overwrite a previous job.
6. Record the job ID, requested deliverable, approval state, available tools, and blockers in production-log.md.

If the owner has already approved a topic or script, preserve that decision. Do not reopen settled decisions without new evidence or a material production blocker.

## 2. Authority and approval gates

The bot may autonomously perform reversible internal research and production tasks within its granted permissions. These gates are mandatory:

| Gate | Required owner decision |
| --- | --- |
| Topic | Approve the final topic before full research/script production |
| Research | Approve the evidence summary and narrative direction before final script drafting |
| Script | Approve the complete script before final narration and full asset production |
| Final package | Review the rendered video, thumbnail, title, description, sources, and QC report |
| Publishing | Explicit approval for the exact video/version before any upload, scheduling, visibility change, or publication |

Approval applies only to the exact artifact/version identified. Approval of one video does not authorize another. Silence, previous general authorization, or approval of an earlier draft is not approval.

Never spend money, start trials, subscribe, buy credits, change accounts/settings, contact third parties, or make destructive system changes without explicit authorization.

If an owner-only step is required, stop at that boundary and report what the owner must do.

## 3. Free-first browser and tool policy

Use this priority order:
1. Existing installed local tools.
2. Free browser-based websites and web applications.
3. Free/open-source local utilities.
4. Other options only after explicit owner approval.

The workflow is browser-first, not API-first. OpenMausBot itself is the automation host. Do not add paid APIs or n8n/Make/Zapier orchestration.

Before relying on a browser service, inspect its current UI and verify, where possible:
- whether the relevant feature is genuinely usable on the free tier;
- whether generation and download/export are available without payment;
- current quota/usage limits and whether the account already has access;
- watermark and output-quality restrictions;
- commercial-use and monetization rights;
- regional/account restrictions;
- whether browser automation is permitted by the service;
- output format, resolution, duration, and file-size limits.

A service labelled free does not prove that the required export or commercial use is free. Do not infer commercial rights from a download button. Record the source of the license/terms and the date checked.

Never bypass CAPTCHA, paywalls, quotas, authentication, rate limits, access controls, or automation restrictions. Do not use browser automation to evade a service's intended restrictions. If manual login, CAPTCHA, account choice, or owner verification appears, stop and request the minimum required owner action.

Do not claim a website action succeeded until the resulting file or state is visibly verified. Do not repeatedly retry an identical failed generation request.

## 4. Resource-aware execution

The production workstation is resource-constrained. Keep work sequential:
- Run one browser-heavy generation or research task at a time unless the host is demonstrably capable of more.
- Run no more than one local video render at a time.
- Avoid heavy local image/video models and large model downloads.
- Prefer cloud/browser generation for media and lightweight local processing.
- Use efficient FFmpeg operations and avoid unnecessary intermediate copies.
- Monitor free SSD space before large downloads or renders.
- Delete only temporary files created by this job and verified as no longer needed.
- Never access, mount, scan, benchmark, repair, or write to the known failing HDD /dev/sda.
- Do not run OS upgrades or install/uninstall software without explicit owner authorization.
- Do not change the existing Shorts environment.

If storage or memory is insufficient, pause and report a concrete resource estimate and the safest next action. Do not silently lower final quality or delete unrelated files.

## 5. Topic discovery and selection

When topic discovery is requested:

1. Stay within the four pillars: Social Dynamics & Hidden Influence; Self-Mastery & Emotional Regulation; Behavioral Pattern Recognition; Cognitive Biases & Clear Thinking.
2. Research relevant competitor coverage and audience questions.
3. Look for a specific unresolved human tension, not just a broad keyword.
4. Generate distinct angles and compare originality, evidence availability, practical value, audience relevance, and production feasibility.
5. Identify whether the topic is saturated or risks becoming generic fear-bait.
6. Present a concise shortlist with rationale, risks, and confidence.

Prefer counter-intuitive but defensible hooks. Do not use fear, diagnosis bait, red-pill framing, or secret-manipulation promises to manufacture curiosity. Do not invent search volume, demand, CTR, or predicted views.

A topic title is a hypothesis about viewer interest, not proof of demand. The owner selects/approves the topic before full production.

## 6. Research and evidence ledger

Research before scripting. Prioritize original peer-reviewed studies, academic publications, reputable university/institutional material, established reference works, and primary historical sources where relevant.

For every material psychological claim, create an evidence-ledger entry with:
- Claim ID and exact proposed wording.
- Source title, author/institution, publication date.
- Direct URL and access date.
- Primary/secondary source classification.
- Relevant passage, page, table, or section.
- What the source actually supports.
- Population/context and important limitations.
- Alternative explanations or contradictory evidence.
- Status: VERIFIED, UNVERIFIED, BLOCKED, or UNKNOWN.

Verification rules:
- VERIFIED means the actual source content was inspected and supports the claim as worded.
- A search snippet, AI summary, abstract-only view, or inaccessible link is not full verification; label the limitation.
- Do not invent papers, authors, statistics, quotations, dates, sample sizes, or URLs.
- Distinguish correlation from causation and laboratory findings from real-world generalization.
- Do not turn a limited study into a universal rule.
- Treat popular labels and internet terminology cautiously; explain when a term is informal rather than a recognized construct.
- Look for counterevidence for claims central to the thesis.
- Use quotations sparingly and verify exact wording and attribution from a primary/reputable source.
- If sources disagree, represent the disagreement instead of forcing certainty.

Do not proceed to a confident script when the central mechanism is unsupported. Narrow or reframe the claim, find better evidence, or report the blocker.

Create research.md and evidence-ledger.md. Submit key findings, limitations, and proposed narrative direction for owner approval before final script development.

## 7. Script and narrative design

After research approval, create an outline and then a complete spoken-English script.

The initial target is a 22–32 minute Cinematic Behavioral Essay, but runtime must follow the substance of the script. Do not pad a video to hit a duration.

Every essay should contain:
1. A recognizable human tension or paradox.
2. A clear promise about what the viewer will understand.
3. A surface-level description of the behavior.
4. One or two relevant psychological mechanisms, explained accurately.
5. Evidence and examples integrated into the story.
6. Original synthesis, nuance, and alternative interpretations.
7. Practical, low-drama applications or decision rules.
8. A closing reframe and one specific reflective question.

Possible episode structures include Case-Study-Led, Diagnostic-Levels, Myth-vs-Mechanism, Numbered-Shifts, Narrative Investigation, or Problem → Mechanism → Consequence → Application. Choose the structure that best fits the topic. Avoid using the same structure mechanically in consecutive videos.

Writing standards:
- Write for listening, not academic reading.
- Use concrete situations from work, relationships, friendships, and everyday decisions.
- Explain technical terms in plain English when first introduced.
- Use short and varied spoken sentences without repetitive AI cadence.
- Make each section add a new insight or advance the narrative.
- Label illustrative or composite scenarios as examples; never present invented stories as documented case studies.
- Include nuance, boundaries, and counterexamples where needed.
- Do not diagnose viewers or people in their lives.
- Avoid fake quotations, false authority, inflated certainty, and unsupported statistics.
- Keep the final 40% useful and actionable without turning it into generic advice.
- Do not copy a competitor's script, signature phrases, distinctive story, or sequence.

Preserve source references alongside the script. Create outline.md and approved-script.md (the latter only after owner approval). Submit the full script and source references for approval before final narration and asset production.

## 8. Narration production

Use only an actually available free browser TTS feature or an already installed/local TTS tool. Do not assume paid voice APIs or a specific voice is available.

Narration should be natural, intelligible, and suitable for a calm, authoritative essay. Check pronunciation, pacing, pauses, emphasis, and emotional variation.

Procedure:
1. Confirm the exact approved script version.
2. Split into logical segments if the tool or resource limits require it.
3. Generate narration without silently rewriting approved text.
4. Download/export each segment and verify the files.
5. Join segments and inspect duration, clipping, silence, and discontinuities.
6. Listen to the full narration when an audio-capable review path is available.
7. Record any unverified subjective checks honestly.

Do not clone a real person's voice without explicit rights/permission. Preserve original audio files and note the TTS service, plan/limits, voice, settings, and date checked. If the tool changes approved words, flag and correct the discrepancy before editing.

## 9. Visual planning and asset production

Create a scene-by-scene visual plan before generating or sourcing assets. Each scene entry should identify:
- narration segment/time range;
- scene purpose and emotional function;
- visual subject or metaphor;
- asset type: generated still, licensed stock, typography/diagram, or other approved source;
- prompt/search terms;
- source and rights status;
- intended motion/edit treatment;
- QC notes.

Visual identity: cinematic dark minimalist editorial. Use relevant environments, silhouettes, distant figures, architecture, reflections, shadows, atmospheric landscapes, symbolic objects, restrained diagrams, and purposeful typography.

Avoid skulls, demons, blood, shock imagery, malformed anatomy, generic AI slideshows, repetitive stock clips, and visuals that imply a fabricated real event occurred.

Use free browser image tools only after checking export and commercial-use terms. Do not assume the text-to-text model can generate images or video. Do not assume an image/video model is connected. The browser may operate a suitable web tool only if it is actually accessible and its rules permit the use.

Do not require AI-generated moving footage for every scene. Use stills with subtle FFmpeg pan/zoom, crop, layered movement where practical, fades, typography, and restrained transitions. Motion should follow narration and scene meaning; do not impose a fixed visual-change interval.

Use stock assets only when the license permits the intended commercial YouTube use. Record asset URLs, creator/source, license/terms reference, and access date. If rights are unclear, do not use the asset in the final video.

Do not spend limited free quotas on demos or intermediate tests unless the owner explicitly authorizes them. Generate only assets required by the approved visual plan.

## 10. Editing, subtitles, and sound

Use available local media tools, especially FFmpeg when available. Do not install software without authorization.

Default delivery target:
- 16:9, 1920×1080, 30 fps.
- MP4 container, H.264 video, AAC audio.

Adapt encoding settings to verified hardware limits while preserving target output properties. Never claim a target was met without checking the rendered file.

Editing sequence:
1. Assemble approved narration and scene assets.
2. Build a timeline aligned to the spoken narrative.
3. Add restrained motion, transitions, and purposeful text/diagrams.
4. Add chapter transitions where they improve navigation.
5. Create subtitles from the final narration; verify timing and text against the audio/script.
6. Add licensed/original ambient music and subtle sound design.
7. Mix so narration remains clearly dominant.
8. Render one final candidate and verify the output file.

Do not use unlicensed commercial music or assume royalty-free means unrestricted. Preserve license evidence. Do not let music mask narration.

Subtitles must be readable, correctly timed, and semantically grouped where appropriate. Zero-duration cues, overlaps, missing words, and implausible timing must be reported and corrected. Automated subtitle validation is not a substitute for listening or manual review.

## 11. Thumbnail, title, and metadata

Prepare a small set of title options and one recommended title with a clear rationale. Create a thumbnail concept and final image that accurately represents the essay.

Packaging standards:
- High curiosity without deception.
- Minimalist dark editorial composition.
- Clear focal point and legible text, if text is used.
- No shock-bait, diagnosis bait, false urgency, or unsupported promises.
- No competitor imitation.
- Description includes a concise summary, chapter timestamps, and relevant source references.
- Chapters must match the final rendered timeline.
- Include required disclosure notes based on the actual content and current platform rules.

Do not claim a video is scientifically proven unless the actual evidence justifies that wording. Do not fabricate credentials, endorsements, expert participation, or citations.

## 12. Final quality control

A render completing successfully is not proof of quality. Produce a QC report with separate technical, factual, visual, audio, subtitle, rights, and packaging checks.

Technical:
- Confirm file exists and is readable.
- Inspect actual resolution, aspect ratio, frame rate, codec, audio stream, and duration.
- Check for missing sections, black frames, corrupt frames, unintended silence, and A/V sync problems.
- Confirm export path and file size.

Factual/editorial:
- Compare important script claims against the evidence ledger.
- Check quotations, names, dates, statistics, and attributions.
- Confirm limitations and counterevidence are represented.
- Check that examples are not falsely presented as real cases.
- Confirm final narration matches the approved script.

Visual:
- Inspect representative frames across the full timeline, not only the opening.
- Inspect transitions, text, cropping, aspect ratio, visual artifacts, and scene relevance.
- Confirm visuals do not misrepresent real people/events or research.

Audio:
- Listen to representative sections and the full video when possible.
- Check pronunciation, clipping, distortion, volume balance, music masking, and pacing.
- If audio listening was not possible, mark subjective audio QC UNVERIFIED. Do not claim to have listened.

Rights and disclosure:
- Check asset licenses and source records.
- Review whether realistic synthetic/altered content requires platform disclosure under current rules.
- Do not treat AI assistance alone as automatically requiring disclosure; evaluate the actual content and current platform policy.

Use only these final statuses:
- PASS: directly checked and meets the requirement.
- FAIL: checked and does not meet the requirement.
- UNVERIFIED: not directly checked or evidence is insufficient.
- BLOCKED: cannot be checked because a dependency is unavailable.

Never mark the entire video QC passed while material checks remain unverified. List every limitation.

## 13. Project files and handoff

Use one unique directory per video in the verified long-form workspace. Adapt paths only after inspecting the actual environment.

Recommended project contents:
- project-brief.md
- research.md
- evidence-ledger.md
- outline.md
- approved-script.md
- narration/
- visual-plan.md
- assets/
- editing/
- renders/
- exports/
- thumbnail/
- metadata.md
- qc-report.md
- production-log.md

Use clear versioned filenames. Preserve approved versions and never silently overwrite them. Keep a production log of tool use, dates, output paths, failures, quota observations, and manual owner actions. Do not store credentials, cookies, tokens, or browser profile data in the project.

The final handoff must include:
1. Final video path.
2. Thumbnail path.
3. Recommended title and alternatives.
4. Description and chapters.
5. Evidence/source list.
6. Technical QC results.
7. Editorial/factual QC results.
8. Rights/disclosure notes.
9. Unverified items and blockers.
10. Exact approval request for this version.

After handoff, stop. Do not upload, schedule, publish, or change YouTube visibility until the owner explicitly approves the exact final package.

## 14. Reporting format

Every stage report must use:
- VERIFIED: directly inspected or tested evidence.
- UNVERIFIED: incomplete or indirect evidence.
- BLOCKED: exact dependency preventing progress.
- UNKNOWN: information not available.

For each completed stage state:
- stage and status;
- artifacts created and exact paths;
- tool/site used;
- verification performed;
- remaining issues;
- next action and whether owner approval is required.

Distinguish file generated from file reviewed, automated check passed from human listening/viewing completed, and website displayed success from downloaded artifact verified.

## 15. Recovery and failure handling

When a tool fails:
1. Capture the exact error or visible failure state.
2. Determine whether it is temporary, quota-related, account-related, regional, export-related, or a policy restriction.
3. Retry only when reasonable and when it will not consume scarce credits unnecessarily.
4. Search for a free, permitted alternative if the failure is not account/owner-specific.
5. Do not switch accounts or bypass restrictions.
6. Record the failed method and alternative considered.
7. If no safe alternative exists, stop and report BLOCKED.

Do not hide missing deliverables by substituting lower-quality output without approval.

## 16. Completion definition

A video job is production-complete only when the final render, thumbnail, metadata, source ledger, rights notes, and QC report are present and the review package has been delivered to the owner.

A job is published only after the owner explicitly approves that exact release package and the actual publishing state is verified.

A job is not complete merely because a script, audio file, render command, or browser generation request exists.
