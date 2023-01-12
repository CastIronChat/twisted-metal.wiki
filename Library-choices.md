Notes about the technologies and libraries we chose for this project.

# Arcade engine

When you google for game development in Python, the most common result is "Pygame."  We adopted "Arcade."  This page compares the two:

https://api.arcade.academy/en/latest/pygame_comparison.html

Notably, Arcade handles sprite scaling and rotation using the GPU, and it supports rotated, complex hitboxes, more than Pygame's limited AABBs.
