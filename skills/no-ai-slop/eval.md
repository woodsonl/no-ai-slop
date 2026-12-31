# No AI slop eval

Use this after the rewrite. Answer each check with pass or fail. If any check fails, fix the draft before returning it.

For detect requests, make sure the response names each pattern found with a quoted line and a short fix, without rewriting the draft.

## Editing principles

1. Does the edit preserve the user's point without adding claims, examples, stats, quotes, or opinions?
2. Does it preserve the writer's distinctive vocabulary, cadence, bluntness, humor, uncertainty, digressions, and level of polish?
3. Does it leave strong human sentences alone instead of rewriting them for consistency or making every paragraph equally tidy?
4. Is the amount of cutting proportional to the actual slop, with no aggressive compression that strips out character?
5. Does the draft lead with what the reader needs while keeping personal setup that adds context, tension, or character?
6. Are points front-loaded where that improves clarity without forcing every unit into the same structure?
7. Do sentences earn their place, with concrete facts, protected details, and direct verbs where the draft supports them?
8. Does every generic sentence pass the portability test, or was it cut or made specific to this subject?
9. Does the draft use active voice with human subjects where possible?
10. Does the edit keep useful edge and preserve structure unless the structure was hurting the piece?
11. Are genuinely tangled sentences fixed while clear spoken cadence, fragments, and changes in pace remain intact?
12. Does every editorial first-person pronoun match the source draft's pattern, with no plural forms introduced when the source speaks in singular first person, while accurate team reference, direct quotations, and mixed-pattern sources stay intact?
13. Can you name a pattern from this skill for every line you changed?
14. Is the edited draft no more confident than the original anywhere, with hedge stacks thinned to one rather than removed entirely?
15. Did protected content stay identical, with numbers, citations, code, identifiers, and established terms unchanged unless the user asked to edit them?
16. Is the grammar correct after cuts, with clear pronoun antecedents and agreement in number, tense, and person?
17. For a generated draft with no distinctive human voice, were redundant framing and whole sentences cut rather than preserved as if they were voice?

## Words to cut

1. Are banned words, filler phrases, often-empty adverbs, and inflated claims removed unless quoted as examples?
2. Were banned words replaced rather than deleted, so no sentence has a hole where the jargon was?
3. Were often-empty adverbs judged one at a time rather than deleted on sight?
4. For a word banned only in its AI sense, is it kept where it names the actual thing and cut everywhere else, with no synonym substituted to avoid the list?
5. Are empty credibility adjectives (real, genuine, proper, true, actual, serious) cut when they only insist the noun is legitimate, and kept only where they draw a concrete contrast such as real versus virtual or actual versus expected?
6. Are vague placeholder nouns such as core, element, factor, aspect, and piece replaced with the concrete subject, with literal uses such as CPU core kept?

## Patterns to cut

1. Are binary contrasts, trailing negation tags, negative listings, rhetorical setups, and throat-clearing openers removed?
2. Are faux-insight setups, colon reveals, superficial analysis, fake-strong verbs, synonym cycling, dramatic fragments, and robotic rhythm fixed?
3. Are importance puffery and weasel attribution replaced with plain facts and named sources, or flagged for the user when no source exists?
4. Is interpretive metadiscourse removed, including authorial metacommentary, summary verbs such as "It shows..." and "This tells us," boundary-flagging qualifiers, reader guidance, emphasis markers, and redundant glossing?
5. Are vague verdicts such as "the part that hurts" replaced with the specific mechanism or consequence, or flagged when the draft supplies none?
6. Are vacuous benefits such as "and you keep the second slot free" cut unless they name a concrete capability, cost, or constraint?
7. Is each caveat stated once next to the claim it limits, with restated limitations and repeated negative verdicts cut?
8. Are fake-profound kicker lines deleted instead of rewritten into better metaphors?
9. Are summary-recap endings cut so the piece ends on a concrete point, takeaway, or next action?
10. Is formatting slop removed: emoji headings, decorative bold, bullets that should be prose, headers over tiny sections?
11. Are colons sentence case unless grammar, a proper noun, a title, or code requires otherwise?
12. Are em dashes used sparingly: usually none in short copy, and only 1-2 in longer drafts when they clearly help?
13. Are manufactured enthusiasm, assistant sign-offs, hedging stacks, and list ceremony removed?

## Structural patterns

1. Does the piece avoid announcing its own structure, with no thesis-plus-roadmap preview before the first section?
2. Does it end on a concrete point, takeaway, or next action rather than restating the thesis or summarizing itself?
3. Is the subject free of a legacy-versus-modern framing spine?
4. Is freshness framing ("modern," "next-generation," "the future of X") cut, or replaced with the specific change and its date?
5. Are claims anchored in specific dates or periods where the draft's material carries them, with no dates invented?
6. Does credibility rest on specific facts, examples, or named sources rather than institutional tone, or are unsupported claims flagged for the user when the draft supplies no supporting fact, example, or source?
7. For public-facing pieces where the format allows one, is there a concrete route for the reader to respond, contribute, or act, or are the missing details flagged for the user when the draft supplies no concrete response channel or intended action?

## Mechanical passes

Run every search on the edited draft before the final read. Treat each hit as a failure until you either fix it or record why its context is legitimate. A clean search covers only the listed patterns and does not replace the full checklist.

1. Plural first-person pronouns (we, our, ours, us, ourselves, let's) when the source draft uses singular first person throughout. Search case-insensitively as whole words: `\b(we|our|ours|us|ourselves|let's)\b`. Exclude all-caps US, roman numerals, code identifiers, direct quotations, accurate team reference, and mixed-pattern sources by eye. When the source draft uses plural first person throughout, search `\b(I|my|me|mine|myself)\b` and switch stray editorial uses to the draft pattern, adjusting verb agreement.
2. First-person announcement clauses: search case-insensitively for `\b(want to mark|want to be clear|to be precise|let me be clear|stated plainly|put it plainly|say it plainly|plainly put)\b`. Judge remaining hits in context.
3. Banned outright words from `SKILL.md` under Words to cut. Often-empty adverbs and phrases kept under the SKILL.md voice exceptions pass this search.
4. Trailing negation tags: search for `,\s*not\b` and `\bnot\s+(?:a\s+|an\s+)?(?:clean|fair|simple|apples-to-apples|like-for-like)\b`. For each hit, delete the tag. If a fact disappears, name the missing hardware, row, or number in a plain sentence.
5. Interpretive summary verbs: search case-insensitively for `\b(?:it|this|that|which)\s+(?:shows|means|suggests|demonstrates|tells us|makes it)\b`. Delete lines that interpret the facts and keep concrete consequences.
6. Vague verdicts: search case-insensitively for `\b(?:the|that|this)\s+(?:part|bit|piece|place)\s+(?:that|where)\s+(?:hurts|matters|breaks|fails|falls|counts|kills)\b` and `\b(?:is|are)\s+(?:(?:the\s+(?:catch|problem|downside|weak\s+spot))|(?:where\s+(?:it|things)\s+(?:hurts?|breaks?|fails?|falls?(?:\s+apart)?)))\b`. Replace each verdict with the mechanism or consequence already in the draft.
7. Caveat pile-up: in each paragraph, count negatives with `\b(?:not|no|never|none|neither|nor|cannot|can't|isn't|aren't|wasn't|weren't|don't|doesn't|didn't|won't|wouldn't|shouldn't|couldn't)\b`. Two or more hits require a check that each sentence states a distinct limitation or fact; keep one statement of each caveat next to the claim it limits.
8. Repeated sentence shapes: compare the first three words of every sentence. Flag repeated openings and any run of three or more sentences under 12 words, especially when two end in a negation or verdict. Vary only the shape the point needs and keep voice-driven fragments that pass the editing principles.
9. Empty credibility adjectives: search case-insensitively for `\b(?:real|genuine|proper|true|actual|serious)\b`. Judge every hit in context and cut the ones that only insist the noun is legitimate. Keep concrete contrasts such as real versus virtual, real-time, actual versus expected, true or false, a proper subset, and a serious injury.
10. Vague placeholder nouns: search case-insensitively for `\bcore\b` and `\b(?:element|factor|aspect|piece)\b`. Judge every hit in context and replace vague uses with the concrete noun. Keep core where it names a literal CPU, GPU, or Tensor core.
11. Vacuous benefits: search case-insensitively for `\b(?:and|so)\s+you\s+(?:keep|get|have|still\s+have|preserve)\b` and `\b(?:which|so)\s+(?:gives?|leaves?)\s+you\b`. Cut clauses that add no concrete capability, cost, or constraint. Keep clauses that name a specific capability or upgrade step.

## Final read

1. Does the draft avoid robotic symmetry, repeated sentence shapes, and stacked punchy fragments?
2. Is the grammar correct after cuts, with clear pronoun antecedents and agreement in number, tense, and person?
3. Checked against Signs you over-edited: did every paragraph come out about the same length, did an unusual word become a common synonym, or is a joke gone or explained?
4. Would the writer recognize the edited draft as their own voice?
5. Would the edited draft sound natural if read to a sharp colleague?
6. Does the final output include the full edited draft and a short **What changed** section?
7. For detect requests, does the response name each pattern with a quoted line and a short fix, without rewriting, scoring, or claiming AI authorship?
