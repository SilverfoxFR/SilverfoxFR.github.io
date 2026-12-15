# Background reactions

Add pack-specific background changes in `packs/background-reactions.json`, using
pack names as keys and uniform names with their target values as each pack's
value. For example, `"CV": { "uTransition": 1 }` drives the existing CV
background transition; leaving a pack resets its affected uniforms to their
initial values.

Reaction values can be numbers for float uniforms or arrays for `vec2`, `vec3`,
and `vec4` uniforms. To react to another value, declare and initialize that
uniform in `index.html` and use it in `shaders/bg.frag`.
