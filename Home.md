Mounting external drives in WSL: https://superuser.com/questions/1360276/cannot-access-external-drive-in-windows-10-linux-subsystem-bash

Initial idea for project: https://github.com/vkottler/workspace/issues/30.

# Resources

* https://kenney.nl/assets/input-prompts

# Macro Musings

## `help` and `harm`

I'm currently playing with this convention: enable action bars such that the "main" bar can only toggle between 1 and 2.

<img width="368" alt="image" src="https://github.com/user-attachments/assets/5f1c74ce-777b-49c7-a36b-037807d7d8e6">

Consider bar 2 the "help" bar and bar 1 the "harm" bar, pick a convenient keybind for swapping between them and allow soft targeting to take the wheel most of the time (in team fight frays).

When healing I find this helps my APM and thus throughput. Targeting is a huge challenge in World of Warcraft. I've found that putting less mental bandwidth towards targeting (especially in some kind of support role where optimal play involves dishing out abilities to all players in a match, not just teammates or enemies) makes the game a lot more fun.

**The point**: with a dedicated bar for "help" and "harm" it's often not necessary to maintain macros for these pairs because abilities can be placed on bars directly. This opens up additional character-specific macro slots.
 
## Binal Abilities

Abilities that can be used on both friendly and enemy targets. The below macros can be used to coerce whether a friendly or enemy target is preferred, and the `/cleartarget` clause ensures that soft targeting is in control after invoking these macros.

The conditional `/targetfriend` and `/targetenemy` ensures that a new target isn't erroneously selected.

**Question**: would it make sense to add `[harm]`/`[help]` conditionals to the `/cleartarget` clause? Unclear if this would even do anything, perhaps prevent clearing target if no enemy could even be targeted? (needs to be tested)

### Harm (Bar 1)

```
#showtooltip Penance
/targetenemy [help]
/cast [harm] Penance
/cleartarget
```

### Help (Bar 2)

```
#showtooltip Penance
/targetfriend [harm]
/cast [help] Penance
/cleartarget
```