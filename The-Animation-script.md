# The Animation script

***
The animation script is used in all unity-based animations (so not in ledFace), and has 2 functions that are called upon every time a script runs:

* anim_begin(): finds out on what scene we are, calls the face script and tells it that an animation has started
* anim_end(): finds out on what scene we are, calls the face script and tells it that an animation has ended

This is needed so 'emotions' can't change during an animation, instead they have to wait until the animation is finished.