<img width=320px align=right src=https://user-images.githubusercontent.com/2285943/60858537-c1559800-a1dc-11e9-81c6-495bf4ea13f6.gif>

Hedera is a 3D ivy painting tool for Unity. Here's the general **workflow**:

1. **Paint** the initial ivy and seed some plants, like a small clump or a long strand of ivy.
2. _(optional)_ Run the **growth simulation**, where ivy "AI" will automatically try to explore and climb nearby colliders.
3. **Generate 3D mesh** based on your paint stroke and the growth simulation. You can tweak the generation settings to try different styles of ivy, while keeping the same core ivy structure.
4. _(optional)_ Merge multiple ivy plants or export the ivy to .OBJ

## quickstart
1. download the .unitypackage and import it into your Unity project
2. in menu bar, go to ``Hedera > Open HederaExampleScene.unity``
    a. in the example scene, select an ivy game object, click ``Start Painting``, and paint in scene view
    b. once you're comfortable, try creating your own Ivy Profiles ``(Hedera > Create > Create New Ivy Profile...)`` and customize the settings

## tech support / troubleshooting
if ivy painting runs very slowly in the editor, you can try to speed it up:
- only paint one stroke at a time
- turn off ``Make Mesh During Painting During Growth``, and manually generate the meshes after growth simulation is done
- increase ``Ivy Step Distance``, ``Ivy Leaf Size``, or ``Simplify %``
- decrease ``Min Length / Max Length``, ``Max Branches``, ``Smooth #``, or ``Leaf Density``

to file a bug report, create an [Issue](https://github.com/radiatoryang/hedera/issues) and include:
- your operating system and Unity Editor version
- what you were trying to do / how to reproduce the bug
- the bad thing(s) that happen, any console messages or editor logs or screenshots

## Hedera interface
Here's what the painting interface looks like. Most of the settings have very detailed tooltips in-editor.