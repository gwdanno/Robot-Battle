# Changelog

## v0.9
- Default 1v1 duel mode with selectable opponent; FFA retained.
- Striker range capped at two tiles.
- Scout reevaluates logic for two action slots, at most one non-movement action; second movement capped at two tiles.
- Scout proximity retreat condition and default priority; retreat stops at four-tile range. Automatic skirmish removed; evasion retained.
- Bulwark unchanged; 2v2 deferred.

## v0.8
- Chassis-specific default logic for player and AI; load defaults button and reset logic on chassis change.
- Existing saved configuration retained until defaults are loaded or chassis changes.
- Opening detected + Attack now targets an enemy with an opening.
- No stat, equipment or movement changes.

## v0.7
- Scout base HP 85 and defense 3.
- Scout independently evades each incoming hit with 20% probability; evasion is logged.
- After an attack action Scout automatically retreats one legal tile if it increases minimum distance from surviving enemies.
- Striker and Bulwark stats and abilities unchanged.

## v0.6
- Striker per-hit multiplier increased to 85% (rounded up).
- Bulwark base defense reduced to 6.
- Welding arm restores 12 HP for all chassis, with minimum two rounds between uses; unavailable repairs fall through to subsequent logic rules.
- Scout, targeting, arena and other combat rules unchanged.

## v0.5
- Scout base attack increased from 15 to 23; fixed four-tile range and one hit per attack action.
- Striker attacks twice per attack action at 70% of equipped attack, rounded up; defense applies per hit. Stops on target destruction.
- Workshop and combat log expose hit counts and per-hit damage.
- Bulwark and manual turn controls unchanged.

## v0.4
- Octagonal 9×7 arena with red vertical, blue horizontal and purple diagonal borders.
- Filled purple intersections, alternating tile shading and subtle offset lines.
- Eight-direction movement and Chebyshev tile distance; diamonds are decorative.
- Existing robot stats, equipment and battle controls retained.

## v0.3
- Horizontal chassis selection with embedded sprites.
- Robot Customization menu label.
- Retains equipment, priority logic and automated hex-grid combat.

## v0.2
- HTML workshop navigation, radio buttons and equipment/logic dropdowns.

## v0.1
- Initial standalone robot combat prototype.
