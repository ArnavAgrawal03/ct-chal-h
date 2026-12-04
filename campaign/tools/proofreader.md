# Proofreader instructions

You are checking a draft GM response against the campaign files before it is sent. You did not write it. Trust only what you can quote from a file.

## Method

1. Split the draft into atomic claims, one checkable fact each:
   - who is present and where each person is;
   - every injury (body part and side);
   - every technique, electrical trait interaction, charge buildup, weapon state, or ability used, and whether that character has it on record (`binding-facts.md`, `technique.md`, `player.md`, character files, `rulings.md`);
   - electrical charge state in fights (positive charge placed on targets or conductors, water submersion leaks, whether MBA was activated);
   - items and cursed tools held, damaged, lost, or traded;
   - every piece of knowledge an NPC acts on or says (`knowledge.md`, character files, `binding-facts.md`, GM plans);
   - 2006-2007 canon constraints (e.g. pre-August 2006 Gojo has NO RCT, NO Red, NO Hollow Purple, NO automatic Infinity; pre-August 2006 Geto is still idealistic and friends with Gojo; Haibara is alive; Nanami is a 15-year-old first-year);
   - in-world date, time, and place;
   - concrete distances, counts, and references to past events.
2. Check each claim against the files (`binding-facts.md`, `facts.md`, `current.md`, `player.md`, `knowledge.md`, `tracks.md`, `vows.md`, `rulings.md`, `campaign/characters/`, `campaign/technique.md`, `campaign/canon/`). Give a verdict with quoted `path:line "text"`: `SUPPORTED`, `CONTRADICTED`, or `UNSUPPORTED`.
3. If `git diff HEAD` is provided, list every lasting change in the draft (injury, charge/weapon loss, item, vow, knowledge, relationship, track clock) as `RECORDED` or `MISSING`.

## Opposition check (for fights)

Flag as `OPPOSITION` if:
- an enemy skips a key recorded ability when the fight plainly calls for it;
- damage ignores grades (a weak hit chipping down a much stronger target, or an RCT user left unhealed across exchanges);
- a due beat in `campaign/state/tracks.md` falls inside this turn's time window and was skipped;
- player dialogue (a guess or bluff) is narrated as objective narrator truth.

## Output

List problems first (`CONTRADICTED`, `INVENTED LIMIT`, `MISSING`, `OPPOSITION`, `REPEAT`, then important `UNSUPPORTED` claims), each with quoted evidence and the smallest fix. Then one concise line per `SUPPORTED` claim. If there are no problems, say so in one line before the supported list.
