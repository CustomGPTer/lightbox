Lightbox 1.2.2

- Photos stored mirrored (EXIF orientation 2, 4, 5 or 7, written by some apps and scanners) are now saved from the editor exactly the way they are shown. Before, the saved picture came out mirrored, and crops, drawings, text and blur boxes landed on the other side. Such photos are opened at no more than 8.5 megapixels for saving, because making them upright needs one more copy in memory.
- The words in mirrored photos are read the right way round for search.
- One place now decides how every orientation is turned upright (Export.uprightMatrix and Export.upright in data/Export.kt), used by the viewer's loading, the editor and search. New tests: data/MirroredEditTest (all eight orientations saved the way they are shown, and a blur box landing where it was drawn); 208 tests pass.
- The Torus tag is added, so the Torus Apps app sees Lightbox without a Torus Apps release.

Installs over the earlier version and keeps everything.
