Welcome to the GameCodeProduction wiki!

The repository currently contains several elements which our team did not ourselves create, simply included with the intention of providing information for markers and/or facilitating the building of the game code. This includes:

MSVC Project files configured to build from a local Allegro5 folder.
A complete folder of the Allegro5 libraries, for use with the above.
A CCCC folder containing the full code metrics based on the last version of the game.
HTML and LaTeX output folders for our doxygen documentation.

It should hopefully be obvious despite, but our team claims no ownership nor authorship of any libraries included in this repository. They are simply there to assist markers, and as a "secondary" build resource in case there are issues with our makefile and the school's install of Allegro (which we have thus-far encountered).

Therefore, there are two provided methods for building this game: you may either use the provided makefile with the lib2720 Allegro install on the school computers, or you may load your MSVC Project file into a compatible MSVC install and it should automatically build from there (the Project is already set up to use the provided Allegro5 folder in lib).