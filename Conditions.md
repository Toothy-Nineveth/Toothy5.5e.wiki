# Conditions Codex

---

## 📑 Table of Contents
- [Quick Notes & Conventions](#quick-notes--conventions)
- [Standard Conditions](#standard-conditions)
- [Movement & Positioning](#movement--positioning)
- [Environmental & Elemental](#environmental--elemental)
- [Special & Tactical Statuses](#special--tactical-statuses)

---

## Quick Notes & Conventions

- **Adv / Disadv** refer to Advantage and Disadvantage on rolls.
- Damage is written as `XdY DamageType` (example: `2d6 Fire`).
- **Weak:** Interacting with this damage type or effect escalates the condition, deals bonus damage, or helps remove it.
- **Vulnerable:** The creature takes increased damage from the listed damage type.
- Unless otherwise specified, conditions last **until removed, cured, or the encounter ends**.
- Environmental and elemental conditions are designed to interact with the **Press Turn** system and with one another.

---

## Standard Conditions

| Condition | Full Effect Description | Fix / Recovery |
| :--- | :--- | :--- |
| **Blinded** | The creature cannot see and automatically fails any ability check that requires sight. Attack rolls against the creature have Advantage, and the creature’s own attack rolls have Disadvantage. | Healing effects that restore senses, *Lesser Restoration*, or removal of the blinding source |
| **Charmed** | The creature cannot attack the charmer or target the charmer with harmful abilities or magical effects. The charmer has Advantage on all Charisma-based checks made to interact socially with the creature. **Weak:** Psychic damage or mind-affecting disruption. | *Stillness of Mind*, *Dispel Evil and Good*, breaking concentration, or removing the charmer |
| **Cursed** | The creature is afflicted by a persistent magical effect that imposes penalties defined by the curse (disadvantage on rolls, damage triggers, narrative limitations, etc.). **Weak:** Radiant damage. | *Remove Curse*, *Greater Restoration*, destroying or dispelling the source |
| **Dominated** | The creature is under magical control and must follow the mental commands of the controller. Typical commands include attacking allies, moving to specific locations, or refraining from certain actions. **Weak:** Psychic damage. | *Stillness of Mind*, *Dispel Evil and Good*, incapacitating or killing the controller |
| **Diseased** | The creature suffers from a supernatural or natural disease. Effects vary by disease and may include ability score reduction, recurring damage, exhaustion, or impaired healing. | Lay on Hands, *Lesser Restoration*, long rest with medical care |
| **Frightened** | The creature has Disadvantage on ability checks and attack rolls while the source of its fear is within line of sight. The creature cannot willingly move closer to the source of its fear. | *Stillness of Mind*, *Dispel Evil and Good*, eliminating or escaping the fear source |
| **Incapacitated** | The creature cannot take Actions or Reactions. Movement may still be possible depending on the source of the condition. | Typically ends when the source effect ends or is removed |
| **Paralyzed** | The creature is incapacitated and cannot move or speak. The creature automatically fails Strength and Dexterity saving throws. Attack rolls against the creature have Advantage, and any attack that hits from within melee range is a critical hit. | *Lesser Restoration*, greater healing |
| **Petrified** | The creature is transformed into solid stone. It is incapacitated, unaware of its surroundings, and does not age. All carried equipment is petrified as well. | *Greater Restoration*, *Wish* |
| **Poisoned** | The creature has Disadvantage on attack rolls and ability checks. The creature takes `2d6 Poison` damage at the start of each turn while poisoned. | Antidote, *Lesser Restoration* |
| **Polymorphed** | The creature is magically transformed into a beast form. Its game statistics are replaced by those of the new form, except for alignment and personality. | Ends when reduced to 0 HP in beast form or via *Greater Restoration* |

---

## Movement & Positioning

| Condition | Full Effect Description | Fix / Recovery / Synergy |
| :--- | :--- | :--- |
| **Prone** | The creature is knocked to the ground. The creature is denied an Action, Bonus Action, and Reaction. Its only movement option is to crawl at half speed. Melee attacks against the creature have Advantage, while ranged attacks against it have Disadvantage. | The creature stands up at the start of their next turn. **Weak:** Bludgeoning damage |
| **Dazed** | Has Disadvantage on Wisdom Saving throw Saving throws, can't take Reactions, and loses the Dexterity bonus to their Armour Class. | Healing or Help Bonus Action. |
| **Restrained** | The creature’s speed becomes 0, and it cannot benefit from bonuses to speed. Attack rolls against the creature have Advantage, and the creature’s own attack rolls have Disadvantage. | Help Action, breaking restraints, *Freedom of Movement* |
| **Grappled** | The creature’s speed becomes 0 while grappled. The condition ends if the grappler is incapacitated or if the creature escapes using an Action on their turn. | Athletics or Acrobatics to escape. **Weak:** Piercing damage |
| **Stunned** | The creature is incapacitated, cannot move, and can speak only falteringly. It automatically fails Strength and Dexterity saving throws, and attack rolls against it have Advantage. | *Greater Restoration*, powerful disruption |
| **Unconscious** | The creature drops whatever it is holding and falls prone. It is unaware of its surroundings, automatically fails Strength and Dexterity saving throws, and melee attacks against it are critical hits. | Taking damage, being shaken, healing, water |
| **Hamstrung** | The creature’s movement speed is reduced by half due to leg injury or similar impairment. Jump distances are also halved. | Magical healing or a DC 18 Medicine check. |
| **Maimed** | The creature is severely injured, reducing speed to 0 and causing automatic failure on Dexterity saving throws. | **Weak:** Poison. Magical healing or regeneration |
| **Momentum** | If a creature Dashes on two or more consecutive rounds, it gains +5 ft movement speed per round, stacking up to +15 ft. | Ends immediately if the creature does not Dash on their turn|

---

## Environmental & Elemental

| Condition | Full Effect Description | Vulnerabilities & Escalation | Fix / Recovery |
| :--- | :--- | :--- | :--- |
| **Wet** | The creature or area is soaked with water. Flames cannot take hold, and existing fire effects are suppressed. | **Vulnerable:** Lightning, Cold. Cannot be Burning. | Drying, heat, wind |
| **Burning** | The creature is on fire and takes `1d4 Fire` damage at the start of each turn. Multiple applications do not stack. | Ends immediately if Wet is applied. | Help action, potions, dropping prone |
| **Greased** | The creature or area is coated in oil or grease, increasing the chance of slipping or falling prone. | **Vulnerable:** Fire, which escalates the condition into *Scorched*. | Cleaning, time |
| **Scorched** | The creature suffers intense heat damage, taking `1d6 Fire` damage at the start of each turn. | Medium or Heavy armor becomes **Vulnerable:** Acid | Extinguishing flames, cooling magic |
| **Smothered** | The creature is engulfed in thick smoke or fog, impairing breathing and vision. | **Vulnerable:** Thunder, which disperses smoke | Wind, movement |
| **Chilled** | The creature’s muscles stiffen and reactions slow, reducing movement and Dexterity-based responses. | From Wet + Cold. **Vulnerable:** Force, Thunder, Bludgeoning | Heat, fire |
| **Jolted** | Electrical energy courses through metal armor or conductive surfaces. The creature takes `1d6 Lightning` damage at the start of each turn. | Additional Lightning damage escalates severity | Remove metal armor, grounding |

---

## Special & Tactical Statuses

| Condition | Full Effect Description |
| :--- | :--- |
| **Bleeding** | Open wounds cause continuous blood loss. The creature takes `1d4 Slashing` damage at the start of each turn and has Disadvantage on Constitution saving throws. **Weak:** Poison |
| **Gaping Wounds** | Severe injuries expose vital areas. Attacks against the creature deal an additional `1d4 Piercing` damage that ignores resistance. **Weak:** Poison, Acid |
| **Bloodied** | The creature is below 50% of its maximum hit points. Certain abilities may trigger or gain bonuses while the creature is bloodied. **Weak:** Poison |
| **Ambushed** | The creature is caught off guard. Attacks against it have Advantage, and it has Disadvantage on Strength and Dexterity checks until the condition ends. |
| **Arcane Acuity** | The creature’s magical focus intensifies, granting +1 to spell attack rolls and spell save DCs per turn, stacking up to +10. Taking damage reduces stacks by 2. |
| **Arcane Charge** | The creature’s spells are empowered against threatened targets, dealing +2 bonus spell damage. |
| **Arcane Hunger** | Unstable magic ravages the body. The creature has Disadvantage on Constitution saves, and all damage it takes is doubled. |
| **Arcane Synergy** | Weapon attacks deal additional damage equal to affected entity's Spell Casting Ability Modifier. |
| **Bloodless** | Severe blood loss weakens the creature, imposing a −1 penalty to all rolls and checks until recovery. |


### **Confused**
The creature’s thoughts fracture into chaotic impulses and distorted perceptions. It cannot take Reactions, automatically fails Concentration checks, and its sense of friend and foe becomes unreliable. At the start of each of its turns, roll **1d8** to determine its behavior for that turn.

| d8 | Behavior |
| :--: | :--- |
| **1** | **Violent Frenzy:** The creature immediately makes a melee or ranged attack against the nearest creature (ally or enemy, chosen with a coinflip if tied). If multiple attacks are available, it uses all of them. |
| **2** | **Self-Destructive Impulse:** The creature harms itself, taking `1d12 Psychic` damage and falling **Prone**. This damage ignores resistance. |
| **3** | **Panic Flight:** The creature uses all available movement to flee in a random direction, provoking opportunity attacks as normal. It cannot take Actions this turn. |
| **4** | **Hallucinatory Assault:** The creature uses its Action to attack an imaginary threat, expending resources (spell slots, ammunition, or abilities) as if the target were real. The action automatically misses. |
| **5** | **Paranoia:** Attacks against the creature have disadvantage, the creature loudly accuses nearby creatures of betrayal. |
| **6** | **Catatonia:** The creature is **Incapacitated** until the start of its next turn and drops whatever it is holding. |
| **7** | **Chaotic Clarity:** The creature may act normally this turn, but its movement provokes opportunity attacks even if it normally would not. The creature gains temporary HP equal to their proficiency modifier. |
| **8** | **Mind Break:** The creature immediately repeats the Confusion roll and applies both results. If this result is rolled again, the creature instead becomes **Stunned** until the end of its next turn. |