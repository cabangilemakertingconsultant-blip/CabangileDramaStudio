# CABANGILE ARA DRAMA CREATION STUDIO

A local browser-based drama workspace styled after the supplied reference screenshot.

## Files
- `index.html` — complete front-end studio.
- `ARA_CHARACTER_CONFIG_EXAMPLE.json` — example ARA 3D Gen character configuration (character-builder format only).
- `START_HERE.txt` — Android/Termux launch instructions.

## Android / Termux launch
```sh
cd ~/CabangileDramaStudio_V4/ara_drama_creation_studio
python -m http.server 8768
```
Open `http://127.0.0.1:8768` in Chrome.

To use this downloaded package, unzip it into:
`~/CabangileDramaStudio_V4/ara_drama_creation_studio`

## Current working features
- Three.js 3D viewport and orbit/zoom controls.
- Local import for GLB, glTF, FBX and VRM files.
- Animation clip playback when clips are present in the imported model.
- Character selection, dialogue entry, browser speech synthesis.
- Facial-expression assignment when the model exposes compatible morph targets.
- Gesture cue assignment using available animation clip names.
- Five-track timeline with dialogue, face, gesture, camera and audio cues.
- Microphone recording / audio file import.
- Scene JSON save.
- WebM recording of the 3D viewport.

## Important limitations
1. This project is not the proprietary ARA runtime. The supplied ARA guide documents character-builder JSON and export capabilities, not a Studio runtime/API. No undocumented ARA endpoints are fabricated.
2. Character import does not automatically retarget arbitrary animation libraries. The model must contain compatible clips or be prepared/retargeted in a compatible animation tool.
3. Facial expressions only affect compatible facial morph targets. A model with no face blend shapes will show the expression cue in the timeline but cannot visibly change its face. True phoneme lip-sync requires exported speech shapes or a compatible facial rig.
4. Export currently records the 3D viewport as WebM, not a fully edited MP4 with independently mixed audio tracks. Use a video editor to convert WebM to MP4 and finish audio mix.
5. External CDN modules require an internet connection on first page load. The studio itself runs locally.

## Recommended character export settings
For characters created in ARA 3D Gen, prefer a rigged export. The supplied guide describes:
- `rig: "game"` as a 65-bone Mixamo-named rig.
- `rig: "game_lite"` as a 25-bone rig without fingers.
- `rig: "full"` as a 163-bone rig including the face.
- `faceBones: true` to add jaw and eye bones.
- `faceShapes: true` to export facial blend shapes.
- `speechShapes: true` with face shapes to include mouth shapes for lip-sync.
- `animations: true` to include animation clips.

These are character-builder settings, not film/timeline settings.
