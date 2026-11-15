# KS-87: A Fractured Timeline

A dual-timeline psychological horror game set in a psychiatric hospital. This is our Final Year Project (Group F26SE010) for SESE4143 Software Re-engineering.

## Version 1.0 (asset pipeline prototype)

Version 1.0 contains the character models and animations for the game. Engine integration and gameplay are planned for Version 2.0.

## Asset pipeline

Every character goes through the same steps:

1. **Sketchfab**: download a licensed character model and modify in blender
2. **Blender**: open the model, remove unneeded objects, fix scale and orientation, check the textures, and export it as FBX.
3. **Mixamo**: upload the FBX, let the auto-rigger create the skeleton, choose an animation (Idle, Walk or Run), and download it as FBX.
4. **Repository**: store the .blend, .fbx and animation files in this repository.

## Tools and versions

| Tool | Version | Use |
|---|---|---|
| Blender | [add version] | Cleaning models and exporting FBX |
| Mixamo | Web service | Rigging and animation |
| Unreal Engine | 4.27 | Learned in v1.0, game build planned for v2.0 |
| Sketchfab | Web service | Source of licensed models |
| Jira | Cloud | Scrum planning  |

## Repository contents

| Item | What it is |
|---|---|
| Drweb.blend, Drweb.fbx | The Doctor |
| elenor.blend, elenor.fbx | Elenor |
| p86(normal).blend, p86(normal).fbx | Patient 86, normal form |
| P86(MUTED).fbx | Patient 86, mutant form |
| zaraabnormal.blend, zaraabnormal.fbx | ZARA |
| animations/drweb | Idle and Walk animations for the Doctor |
| previews | Preview screenshots of the characters |

## Animations

- The Doctor has Idle and Walk animations.
- ZRA and the P86 Mutant have Run animations.


## Known problems

- The P86 Mutant .blend file is over 100 MB, so it is not in this repository. Only its FBX file is stored here.
- Mixamo's auto-rigger could not process the ZRA model, so Mixamo animations cannot be applied to it directly.
- The Doctor has no Run animation yet.

## Team

- Khadija Arshad: assets and environment models
- Saad Bin Khalid: gameplay mechanics
- Saad Javed: narrative and sound

Supervisor: Dr. Imran Arshad Ch.
