# ant-counts

How often an ant was in each room of its board, for the 4,349 ants in the [Wander gallery](https://josh150.github.io/ant_catalog.html). The page [Ant visits in 3D](https://josh150.github.io/ant_3d.html) draws these counts. A room is a block of two by two squares: the one the ant stands on, the one it came from, and the two to the right of those.

`1e10/RRLLR.gz` is the ant with the rule RRLLR after 10¹⁰ moves from a blank board. `list.json` names every word and the lengths it has. Of two rules that are mirror images, only one was run.

Every ant has the run that its picture in the gallery shows. If the length of that run is one digit and zeros, its folder says so: `2e11` is 2 × 10¹¹ moves. Otherwise it is in `end`, and `list.json` has the length. For example, `end/LLRLLRR.gz` is that ant after 26,988 moves, when it was 1,500 squares from home and its run was stopped. These files hold every visit, however far out.

The other files are earlier points of the same runs. Most of them leave out what was more than about 200 squares from home, so if the visits in a file add up to clearly fewer than its moves, the ant went farther. The files for 10⁷ moves were saved up to 128 moves late, so theirs can add up to slightly more.

## Format

Each file is compressed with gzip. Unpacked, it has 12 bytes for each of its n rooms, all little-endian and sorted by y, then x:

1. n steps in x, as int16: the first x, then each difference from the one before.
2. n steps in y, the same way.
3. n visit counts as uint64, with their bytes set apart: the lowest byte of every count, then the next byte of every count, and so on.

A room is named by its northwest square, with x to the east and y to the south. Home is (0, 0). Only rooms with visits are listed.

The materials carry a qualified [MIT License](LICENSE). See [NOTICE](NOTICE) for AI provenance, scope and retained third-party terms.
