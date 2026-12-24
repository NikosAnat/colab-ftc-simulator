# Design rules

The field is the colourful part. Everything around it stays quiet.

## Colour
Use the variables at the top of the `<style>`, never a new hex value. Each has a light and a dark value. Red and blue mean alliance, yellow means selected or main action, light red means a problem. Text contrast is at least 4.5:1.

## Type
Commissioner, embedded. Weights: 400 text, 600 labels, 700 titles. Scores use tabular numbers.

## Shape
Radius 8 px for controls, 12 px for panels. Hairlines between rows. Shadows only on things that float.

## Positions
- Top bar, one row: name, scoreboard in the middle, language and match buttons on the right.
- Views top left on the field, robot camera bottom right (top right on touch), messages bottom left. The HIVE and the robot stay uncovered.
- Six readings under the field: what a driver checks between shots.
- Side panel with 5 tabs, by how often they are used: match, driving, fouls, stats, setup. It can be hidden.
- Phones: sticks at the lower corners, four buttons between them and the edge.

## End of match
A comb frame rises from the hive with the winner's name, then the results board. The scene can be skipped, and does not play with reduced motion.

## Language
Text is written in Greek. English lives in the `EN` and `EN2` tables, and every new text needs a line there.
