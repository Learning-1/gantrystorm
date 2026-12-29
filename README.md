# Gantrystorm for Altspace

Gantrystorm is a first-person arcade game by DJ Marcus J. The stable loader is
[loader.js](https://learning-1.github.io/gantrystorm/loader.js).

## Install a test cabinet

Add the following placement to the body of your private Altspace world's
`Assets/WebRoot/index.html`. Assign a unique 32-character hexadecimal
`instance` ID to every cabinet and keep each ID after installation.
Position is in metres and rotation is in degrees.

```html
<bs-snippet name="gantrystorm" title="Gantrystorm"
    script="https://learning-1.github.io/gantrystorm/loader.js"
    instance="a21d86adf47e456aa9b7921eb16581c1"
    position="0 0 0" rotation="0 0 0"></bs-snippet>
```

Each cabinet has its own scores for that world. One world license enables all
Gantrystorm cabinets in the world. The signed-in owner enters the activation
code at the cabinet when its trial expires.

## Play

Press either cabinet **FIRE** button to start. On Quest, use either thumbstick
to steer left or right. Push forward to descend one level or pull back to
climb one level. Return the stick to center between altitude changes. If both
sticks are moved, the first one keeps control until it returns to center.

Squeeze either trigger or press either cabinet **FIRE** button to shoot.
Press **A** or **X** to pause or resume, or **B** or **Y** to exit. Your avatar
stays in place during the run and can move again when you finish or exit.

On desktop, the arrow keys steer and change altitude. Space fires, Esc pauses
or resumes, and Backspace exits.

The idle screen alternates every 20 seconds between a demo and
the top five scores. A completed run saves under your Altspace display name.

## Ship an update

Upload the full new version directory with its minified game and display
scripts, screen HTML, and both platform bundles. Verify those files are
served by Pages before changing `current.json`. Keep earlier directories
available for rollback. Everyone using the stable loader gets the selected
release on world entry. Anyone already in a world picks up the release when
they leave and rejoin. Placement IDs and the scores they identify carry
forward.
