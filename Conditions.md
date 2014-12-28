# Champion conditions

```lua
{
"burdened","cursed","dead","diseased","overloaded","paralyzed","petrified","poison",
"slow","starving","bear_form","haste","invisibility","level_up","rage","water_breathing",
"fire_shield","frost_shield","poison_shield","protective","_shield","shock_shield",
"chest_wound","feet_wound","head_wound","left_hand_wound","leg_wound","right_hand_wound"
}
```

Category | Name | Description | Default value | Notes
-------- | ---- | ----------- | ------------- | -----
Negative | burdened | Burdened: Movement speed is reduced and food consumption is increased. | - |
Negative | cursed | Cursed: You don't gain experience points. | - |
Negative | dead | Dead: You are dead. | - |
Negative | diseased | Diseased: No health generation. | 200-300 (random) | Value is seconds left.
Negative | overloaded | Overloaded: Can't move. | - |
Negative | paralyzed | Paralyzed: Can't attack or cast spells. | 15 | Value is seconds left.
Negative | petrified | Petrified: Can't attack or cast spells. | - |
Negative | poison | Poisoned: You take poison damage over time. | 120 | Value is seconds left.
Negative | slow | Slow: Cooldown times are doubled. | 50 | Value is seconds left.
Negative | starving | Starving: Resting does not recover health or energy. Attacks deal half damage. | - |
Positive | bear_form | Bear Form: Strength +50. Claw attacks deal devastating damage. Cannot use items in hands. | - | Lasts until energy depletes.
Positive | haste | Hastened: Cooldown times are halved. | 50 | Value is seconds left.
Positive | invisibility | Invisibility: Enemies can't see you. | 40 | Value is seconds left.
Positive | level_up | Level Up: You have unused skill points. | - |
Positive | rage | Rage: Strength +10 | 10 | Value is strength points. Decreases 0.125 points per second.
Positive | water_breathing | Water Breathing: You can breath under water. | 60 | Value is seconds left.
Shield | fire_shield | Fire Shield: Resist Fire +35 | 50 | Value is seconds left.
Shield | frost_shield | Frost Shield: Resist Cold +35 | 50 | Value is seconds left.
Shield | poison_shield | Poison Shield: Resist Poison +35 | 50 | Value is seconds left.
Shield | protective_shield | Magical Shield: Protection +25 | 50 | Value is seconds left.
Shield | shock_shield | Poison Shield: Resist Shock +35 | 50 | Value is seconds left.
Wound | chest_wound | Chest Injury: No health regeneration. | - |
Wound | feet_wound | Feet Injury: Reduced movement speed and maximum load. | - |
Wound | head_wound | Head Injury: Accuracy -50. Unable to cast spells. | - |
Wound | left_hand_wound | Hand Injury: Can't attack with the hand. Unable to block with a shield. | - |
Wound | leg_wound | Leg Injury: No energy regeneration. | - |
Wound | right_hand_wound | Hand Injury: Can't attack with the hand. Unable to block with a shield. | - |