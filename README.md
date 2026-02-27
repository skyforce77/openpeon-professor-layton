# Professor Layton — Sound Pack (peon-ping)

## Status: 1/17 sounds sourced

### Where to find the missing sounds

#### Game SFX (jingles, buzzer, hint coin)
**The Sounds Resource** — has ripped SFX from all Layton DS/3DS games:
- [Curious Village SFX](https://www.sounds-resource.com/ds_dsi/proflaytcurivill/sound/2369/)
- [Diabolical Box SFX](https://www.sounds-resource.com/ds_dsi/proflaytondiabox/sound/2384/)
- [Unwound Future SFX](https://www.sounds-resource.com/ds_dsi/proflaytonunwound/sound/2430/)

Needs: `puzzle_encountered.mp3`, `hint_coin.mp3`, `wrong_answer.mp3`, `puzzle_time.mp3`, `no_hint_coins.mp3`

#### Voice lines (Layton & Luke)
**The Sounds Resource** — character voices:
- [Unwound Future — 21 character voices](https://www.sounds-resource.com/ds_dsi/proflaytonunwound/)
- [Last Specter — 19 character voices](https://www.sounds-resource.com/ds_dsi/pllastspecter/)

**Voicy** — user-uploaded clips:
- [Professor Layton soundboard (22 clips)](https://www.voicy.network/search/professor-layton-and-the-curious-village-sound-effects)

Needs: `every_puzzle_has_an_answer.mp3`, `critical_thinking.mp3`, `let_me_think.mp3`, `correct.mp3`, `true_gentleman.mp3`, `not_quite_right.mp3`, `try_again.mp3`, `hold_on.mp3`, `wait_luke.mp3`, `puzzling.mp3`, `the_adventure_begins.mp3`

### Sound file requirements
- Format: `.mp3` (preferred), `.wav`, or `.ogg`
- Duration: 1-5 seconds ideal
- Max 1 MB per file
- Place in `sounds/` directory

### How to add a sound
```bash
# Copy your downloaded file
cp ~/Downloads/my_sound.mp3 ~/.claude/hooks/peon-ping/packs/professor-layton/sounds/puzzle_encountered.mp3

# Verify the pack
cat ~/.claude/hooks/peon-ping/packs/professor-layton/openpeon.json | python3 -c "
import json, sys, os
m = json.load(sys.stdin)
base = os.path.expanduser('~/.claude/hooks/peon-ping/packs/professor-layton')
total = missing = 0
for cat, data in m['categories'].items():
    for s in data['sounds']:
        total += 1
        exists = os.path.exists(os.path.join(base, s['file']))
        if not exists: missing += 1
        mark = '✓' if exists else '✗'
        print(f'  {mark} {s[\"file\"]:45s} {s[\"label\"]}')
print(f'\n{total - missing}/{total} sounds ready')
"
```

### Mapping CESP → Layton

| Catégorie CESP     | Concept Layton                     | Sons                                        |
|--------------------|------------------------------------|---------------------------------------------|
| `session.start`    | Nouveau puzzle / aventure          | Jingle puzzle, "Every puzzle has an answer" |
| `task.acknowledge` | Réflexion / indice                 | Hint coin, "Critical thinking..."           |
| `task.complete`    | Puzzle résolu !                    | ✓ Jingle solved, "That's right!"            |
| `task.error`       | Mauvaise réponse                   | Buzzer, "Not quite right"                   |
| `input.required`   | Attention requise                  | "Hold on!", "Wait Luke!"                    |
| `resource.limit`   | Plus d'indices                     | "No hint coins", "Most puzzling"            |
