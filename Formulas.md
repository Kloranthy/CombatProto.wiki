# Formulas
## General Formula
    total = (((fixed + addModsForFixed) * multiModsForFixed) + ((variable + addModsForVariable) * multiModsForVariable) + addModsForTotal) * multiModsForTotal

The fixed portion is for stats that are the same regardless of the rolls and the modifiers that apply to them.
The variable portion is for the roll and the modifiers applied to it.

## Combat Formulas
### Hit Formula
The hit formula decides whether an attack made by an entity (the attacker) connects with the target (the defender).

The attacker portion of the formula is referred to as the Hit Score and represents the attacker's ability to land the attack. Like most things in this system, the Hit Score consists of a fixed portion and a variable portion.

    hitScore = (fixedHitScore + variableHitScore + addModsForTotalHitScore) * multiModsForTotalHitScore

The fixed portion of the Hit Score consists of the weapon's Base Hit Score and the modifiers applied to it.

    fixedHitScore = (baseHitScore + addModsForFixedHitScore) * multiModsForFixedHitScore

The variable portion of the Hit Score consists of the attacker's roll and the modifiers applied to it.

    variableHitScore = (roll + addModsForVariableHitScore) * multiModsForVariableHitScore

The dice used for the roll are determined by the attacker's training levels for the weapon's Weapon Type and Damage Type.

    roll = rollForWeaponTypeTrainLevel + bonusForWeaponTypeExpLevel + rollForDamageTypeTrainLevel + bonusForDamageTypeExpLevel

The defender portion of the hit formula is referred to as the Difficulty and represents how hard it is to land an attack on the defender.

    difficulty = (fixedDifficulty + variableDifficulty + addModsForTotalDifficulty) * multiModsForTotalDifficulty

The fixed portion of the Difficulty consists of the Base Difficulty and the modifiers applied to it and somewhat represents the size of the target.

    fixedDifficulty = (baseDifficulty + addModsForFixedDifficulty) * multiModsForFixedDifficulty

The variable portion of the Difficulty consists of the defender's roll and the modifiers applied to it.

    variableDifficulty = (roll + addModsForVariableDifficulty) * multiModsForVariableDifficulty

The dice used for the roll are determined by the defender's training level for evasion.

    roll = rollForEvasionTrainLevel + bonusForEvasionExperienceLevel

Whether the attack connects is determined by comparing the Hit Score with the Difficulty. If the Hit Score is greater than 1.5 * Difficulty, the attack is a critical hit. If the Hit Score is greater than the Difficulty, the attack is a hit. If the Hit Score is greater than 0.5 * Difficulty, the attack is a partial hit. Anything else is a miss.


### Damage Formula
Attacker

    damageDealt = (fixedDamageDealt + variableDamageDealt + addModsForTotalDamageDealt) * multiModsForTotalDamageDealt

    fixedDamageDealt = (baseDamageDealt + addModsForFixedDamageDealt) * multiModsForFixedDamageDealt

    variableDamageDealt = (roll + addModsForVariableDamageDealt) * multiModsForVariableDamageDealt

    roll = rollForWeaponTypeTrainLevel + bonusForWeaponTypeExpLevel + rollForDamageTypeTrainLevel + bonusForDamageTypeExpLevel

Defender

    damageReceived = damageDealt

    damageTaken = (damageReceived - damageNegation) * (1 - damageResistance)

Damage Resistance and Negation is based on Damage Type
Damage Taken is applied to the defender's Current Health and Current Pain