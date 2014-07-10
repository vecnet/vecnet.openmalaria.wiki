[Diggory] There should probably be enforcement that the arm substitution string starts
and ends with an @, and doesn't have confusing characters in the middle (e.g.
spaces). Just to avoid confusion.

[Alex] Created an issue for that [here](https://github.com/vecnet/vecnet.openmalaria/issues/1)

***

[Diggory] The script seems to be set up to handle exactly one list of combinations. I
seem to remember that from our last discussion, we resolved on having multiple
lists of combinations, but that a sweep could not be included in more than one
list. Can you do this?

***

[Diggory] I guess eventually we will also need to encode the XML or use some type of raw
strings. I came across TOML recently as something between JSON and YAML; could
be of interest: https://github.com/toml-lang/toml