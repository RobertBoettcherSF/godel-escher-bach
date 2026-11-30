# Release history

## Summary by chapter (formerly in the README)

v0.1 opens the MIU blocks. M, I and U are coloured blocks. Four picture-buttons apply the rules. The count of I blocks is never a multiple of 3, so MU stays out of reach. The rules are Ada, compiled to `miu.wasm`.

v0.2 opens the endless steps. A runner closes half the remaining gap on every tap, and the steps are coloured blocks in one bar. That arithmetic is Ada, compiled to `steps.wasm`.

v0.4 turns figure and ground into a field of triangles that grow into birds. The curves, the morph and the taps live in Ada, compiled to `figure.wasm`. JavaScript only draws.

v0.5 opens recursion. Frames nest, a tree branches, and rabbit dots follow the counts. That state is Ada, compiled to `recursion.wasm`. v0.5.1 lets each story open another story, with no stop in sight. v0.5.2 lets the tree and the rabbits keep growing the same way. v0.5.4 keeps the whole tree in the frame as it grows. v0.5.5 evens the pale tips along both edges.

v0.6 opens the crab canon. The same line of letters and the same eight notes run forward and backward together. Reversal, the palindrome check and the mirrored pitches are Ada, compiled to `crab.wasm`. v0.6.1 shows only the letters of the current word, and Another moves to the next word and its tune together. v0.6.2 lets Play loop, and lights the note each voice is sounding. v0.6.3 shows that one line on both staves, read from opposite ends. v0.6.4 keeps both staves on that line after a tap.

v0.7 opens the ant fugue. Ants wander a field, food grows trails, and four voices enter on one short tune. The rules are Ada, compiled to `ant.wasm`. v0.7.1 lets the ants move in small steps, and the far view is the shape of the trails.


## v0.7.1

Ants wander, and the trails show the way home.

- About 150 ants move in small steps across the whole field. Each one is a tiny body of three parts, and a crumb shows when it carries food.
- A nest sits in the middle. Two foods are already there, and a tap adds more, drawn as a leaf and crumbs. Amber trails grow between the nest and the food, then fade.
- Groups are soft blobs on the ants. From far away the colony is one outline that follows the trails. No squares.

## v0.7

Ants, trails, and four voices.

- No ant knows the plan. Together the colony does. A tap drops food. Ants that carry food leave a trail, and the trail fades, so paths appear on their own.
- A slider steps from single ants, to soft groups, to one shape that follows the trails.
- Four voices enter one after another on the same short tune. Play loops, and the sounding note lights up.

## v0.6.4

Both staves stay on the one written line.

- After a tap, Another, or a language change, Ada copies that line into both staves, including while Play is running.
- The upper marker still walks left to right and the lower marker walks right to left.

## v0.6.3

One written line, read from both ends.

- Both staves show the same eight notes. The lower staff stays red, with an arrow pointing back.
- At each step the upper marker walks left to right and the lower marker walks right to left. The lower voice sounds the pitch at the other end, so the canon is unchanged. The markers cross in the middle, then wrap. Reduced motion jumps to those notes.
- A tap on either staff changes that one written note, and both staves show it.

## v0.6.2

Play keeps going, and the notes that are sounding light up.

- Play switches to Stop and repeats the canon until Stop, until the sound is turned off, or until the page is hidden.
- A soft bar and a glow walk the upper staff from left to right. The lower staff is that tune written backwards, so its marker walks the same step and lights the backward voice. The two meet on the middle step, then wrap. Reduced motion snaps to the current notes.
- Tapping a note, or Another, changes the tune while it is still playing.

## v0.6.1

The row matches the word, and the lower line is the tune backwards.

- Letter tiles are the word itself, centred. Slots after the word are not shown. A tap still cycles a letter.
- Another moves to the next word and the next melody together. Ada keeps one original tune for each starter word. The lower line is that tune in reverse, on the same steps of the staff.

## v0.6

The same line, forward and back.

- Letter tiles read from either end. A tap cycles a letter. Ada says whether the row is a palindrome, ignoring case, spaces and punctuation, and folding accented letters.
- Eight notes sit on two staves. Play sounds the line and its reverse together. A tap changes a pitch, and Ada updates the mirrored voice.
- Two crabs walk toward each other, pass, and swap ends. Reduced motion keeps them still.

## v0.5.5

The pale leaf tips run along both edges of the canopy.

## v0.5.4

The whole tree stays in the frame.

- Each tap adds one level to the whole tree. There is no zoom. Branches smaller than a pixel are left out, and the tips become a dusting of leaves. When a tap no longer changes the picture, a short note suggests Reset.
- Back removes one level. Reset returns to the trunk.

## v0.5.3

The tree keeps zooming.

- Each tap after the tenth zooms about one and a half times into the right-hand branch. Twigs become limbs, new twigs appear at the edge, and the base of the view is a green-brown limb. Back steps out. Reset returns to the trunk.

## v0.5.2

The tree and the rabbits keep going.

- A tap on the tree grows one more level. Past ten splits the view zooms into one branch and only the visible twigs are drawn. Reset returns to the trunk. Back steps out one level.
- A tap on the rabbits adds the next count, with no stop at 89. Big counts are groups of dots with a legend, and the full number sits under each pile.

## v0.5.1

Stories keep going.

- A tap on the picture, or Deeper, opens one more level. There is no stop in sight. The colours repeat, and a short counter shows how far in you are. Back returns one level at a time, and stops on the outside.
- The flower stem ends on the soil line, in the outer picture and in every picture inside it.

## v0.5

Stories, a tree, and rabbits.

- Frames sit inside frames. Deeper pushes one level and Back pops one. A stack at the side shows how far in you are. The tone rises on the way in and falls on the way out.
- A slider grows a balanced tree from a trunk to ten splits. Ada computes every branch.
- Next adds the next rabbit count, drawn as two coloured groups that make the new pile. It stops at 89. Reset clears the pile.
- The rules are Ada in `recursion.wasm`. The page only draws.

## v0.4

Triangles grow into birds.

- The picture opens as a field of equilateral triangles. Higher rows bend into interlocking birds: cream birds climb, dark birds dive.
- A slider sets every tile to the same stage, from flat triangles to full birds. Tap a bird and every bird of that colour pulses.
- The curves, the morph and the taps are Ada in `figure.wasm`. The page only draws the polygons. `miu.wasm` and `steps.wasm` are unchanged.

## v0.3.2

The bill, the wing, and a full frame.

- The beak is a curved upper mandible and a smaller lower one, with a thin mouth line. It joins the head, with a darker orange edge and a little shading, so it reads on a dark bird and on a pale one. The eye sits just behind the bill.
- The wing is three pointed feathers.
- The birds and fish meet across the frame. The ground is the fish layer’s own ink, so the mat is not a separate tan field.
- Ada still owns the layer, the inks, the taps and undo. Two swaps restore every ink. `miu.wasm` and `steps.wasm` are unchanged.

## v0.3.1

Figure and ground, drawn as animals.

- The block grid is gone. Each bird is one smooth outline, with a wing, tail, beak and eye. Each fish shares that belly as its back, and has a forked tail, a dorsal fin, a pectoral fin and an eye.
- Finding a gap animal lights a soft glow that follows that animal’s outline.
- Ada still owns the layer, the inks, the taps and undo. Two swaps restore every ink. `miu.wasm` and `steps.wasm` are unchanged.

## v0.3

Figure and ground.

- Original birds and fish share one picture. The pale gaps are animals too.
- A tap swaps which layer is ink. The shapes that just became the picture wiggle.
- A slider fades between the two views. “Tap a hidden one” is a find-the-gap game.
- The tile layout and the inks are Ada in `figure.wasm`.
- Undo, reset, and the same saved sound switch. F9 shows which animals are in front and the tap count.
- The gallery tile is open. The MIU puzzle and the endless steps are unchanged.

## v0.2

Endless steps.

- A runner and an original tortoise. Each step closes half the remaining gap, so the gap is 1/2ⁿ and never zero.
- The same steps are coloured blocks in one bar. Their sizes add up and stay below the whole bar.
- The fractions are Ada in `steps.wasm`. The page only draws and plays a rising tone.
- Auto, undo and reset. Sound still uses the saved preference. F9 shows the step count and the gap.
- The gallery tile is open. The MIU puzzle is unchanged.

## v0.1

First public page.

- Splash with a drawn triangular loop, gallery of eight chapters, MIU blocks playable.
- Rules, the I-count, history, undo and the tap-to-spot choice are Ada in `miu.wasm`.
- en-GB, de, es and fr. Sound and language are remembered. F9 debug overlay.
- Chapters 2–8 are marked soon and open a resting page.
- The native search checks every reachable string up to length 12.

The stamp on the pages is the line in `version.txt`.
