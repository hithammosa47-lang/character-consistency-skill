# Character Consistency & Continuity Skill

**Author: Haitham Hashim Abdulrhman (هيثم هاشم عبد الرحمن)**

## Purpose
Keep the same character, wardrobe, props, style, and world state stable across every AI-generated video clip, and repair the smallest broken layer instead of regenerating whole scenes.

## Core truth
Video models have no memory between generations. Every clip is a fresh guess from the prompt and attached references. Consistency is engineered, not wished for: locked design + locked workflow + careful edit.

## 1. Identity pack (before any generation)
For each recurring character, build and save:
- **Identity card**: 5–8 invariant traits — age range, face shape, eyes, hair, skin tone, build, signature outfit, signature prop or mark. Under 55 words.
- **Locked description paragraph**: one paragraph, pasted word-for-word into every prompt. Never paraphrase, never abbreviate.
- **Reference set**: 3–6 images minimum (front neutral, three-quarter, side, full body); 10–20 for influencer-style work. Even light, plain background.
- **Outfit lock**: one default outfit with exact colors. Wardrobe changes are story moments, never casual variation.
- **Style lock line**: one fixed lighting/lens/style sentence pasted unchanged into every prompt.

Separate permanent identity from temporary scene state (wet, injured, holding an object, emotional expression). Identity never changes; state is tracked per scene.

## 2. Scene packet (before each clip)
- Attach the reference set every time. Never generate text-only for a recurring character.
- Approve a static keyframe first, then animate it (image-to-video). Describe only what moves, not the whole scene again.
- One main action per clip. Short clips (3–8s) beat long ones.
- Change one variable at a time: angle OR expression OR background OR lighting — never all four.
- Track state in a ledger: wardrobe, props and which hand holds them, wet/dry, location layout, time of day.

## 3. Chaining rules
- Last frame → next start frame is allowed for at most two hops. Beyond that, blur and color drift compound and the face melts.
- Always re-anchor to the original reference set, never to a previously generated frame as the new truth.
- Cut before drift: end the shot while identity still holds.

## 4. Test batch before full production
Generate 3–5 hardest shots first (wide, close-up, side angle, one with movement). Compare identity markers side by side against the reference. Fix the pack before spending credits on the full sequence.

## 5. Continuity check after every clip
Check, in order: face identity, hair, outfit colors, props and hand, background layout, lighting, style level, text/signage artifacts, hands/fingers, mouth visibility.
Record verdict per layer: pass / repair / reject.

## 6. Targeted repair
Identify the broken layer first (identity, state, style, world, camera). Repair only that layer:
- Identity drift → re-anchor references, tighten locked paragraph, smaller motion.
- Wardrobe/state error → fix state ledger entry, regenerate that clip only.
- Text/logo artifact → remove in post; add official text in editing, never trust generated text, especially Arabic.
- Prop/hand swap → specify hand explicitly in prompt and state ledger.
Regenerate the whole scene only when multiple layers break together.

## 7. Hard rules
- No text-only generation for recurring characters.
- Locked paragraph verbatim, every prompt, no exceptions.
- References attached every generation; if a platform will not accept them, stop and report instead of proceeding.
- Small motion, short clips, one action.
- Generate several takes when budget allows; keep the closest to reference.
- Save the identity pack with the project so the character can be recreated months later.

## Honest limits
No skill makes a model do what it cannot do. Perfect lip sync, readable text, and complex physics remain hard everywhere. This skill reduces drift and wasted credits; it does not guarantee 100% identity.
