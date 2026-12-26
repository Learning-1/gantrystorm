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

Use either fire button to start. On Quest, grip the joystick with either
hand, roll your wrist to steer, and pitch to change altitude. Fire with the
other trigger. Release the joystick to pause and regrip within 60 seconds
to resume. On desktop, use the arrow keys, Space to fire, and Esc to pause
or resume. The idle screen alternates every 20 seconds between a demo and
the top five scores. A completed run saves under your Altspace display name.

## Ship an update

Upload the full new version directory with its minified game and display
scripts, screen HTML, and both platform bundles. Verify those files are
served by Pages before changing `current.json`. Keep earlier directories
available for rollback. Everyone using the stable loader gets the selected
release on world entry. Anyone already in a world picks up the release when
they leave and rejoin. Placement IDs and the scores they identify carry
forward.
