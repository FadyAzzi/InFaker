<h1 align="center">InFaker</h1>

<p align="center">
  <strong>A deepfake studio for Windows, built for security testing and awareness, that makes everything on your own machine.</strong>
</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="telemetry" src="https://img.shields.io/badge/telemetry-none-555">
</p>

---

## What it is

A fake video call from the "CEO", a cloned voice asking finance to move money, a
photo of someone in a place they never were. People learn to spot these far
better when they have seen a convincing one made in front of them, ideally with
their own face or voice.

InFaker puts the whole toolkit in one window: swap a face in a photo or a video,
wear another face live in Zoom or Teams, bring a still photo to life, make a face
say new words, and change a voice live or in a recording. Each screen walks you
through numbered steps, and a single Quality choice replaces the usual wall of
engines and settings.

The part that matters most is where the work happens. **Everything runs on your
PC.** The photos, videos and voices you use are never uploaded, and there is no
account to create.

And everything InFaker makes is **labelled as AI-made**, invisibly, so a fake
made for a training session can always be identified later, by InFaker's own
Deepfake Check or by anything that reads the standard "made with AI" label.

---

## Download

Grab the latest **`InFakerInstaller.exe`** from the
[Releases page](https://github.com/FadyAzzi/InFaker/releases) or
[Direct Link](https://github.com/FadyAzzi/InFaker/releases/latest/download/InFakerInstaller.exe).

Run it and follow the wizard.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else.

Nothing else to install. The installer carries everything InFaker needs. The AI
models download the first time a feature needs them, each with its size and
licence shown first.

A graphics card makes a big difference. Any DirectX 12 card (NVIDIA, AMD, Intel
Arc) is used automatically, and NVIDIA cards can add the optional CUDA pack for
extra speed. Without a graphics card, photos still take a second or two, but
video exports are slow and the live features are not smooth enough for a call.
InFaker tells you what your PC can do at first start.

---

## Features

### Home

"What do you want to make?" Every feature in one sentence, with Photo Swap
marked as the place to start. The new face is chosen once and shared by every
screen.

### Photo Swap

Put the new face on the people in a photo. Click any face to give it a different
saved face, or to leave it unchanged. Every result is measured with face
recognition ("face 1 looks 86% like Ana") rather than just shown, and a
before / after slider lets you compare. Zoom and pan on every picture.

### Video Swap

The same for video, with the sound kept. Your choices follow each person through
the video. Trim, preview a single frame, then export to MP4, optionally changing
the voice on the soundtrack and writing an awareness copy in the same pass.

### Live Camera

Your webcam with a different face, as **InFaker Camera**, a virtual webcam that
Zoom, Teams, Discord, OBS and browsers can choose like any other. Blur or
replace the background, switch between saved faces mid-call, and use hotkeys
that work from any app:

- **Ctrl+Alt+S** face swap on / off
- **Ctrl+Alt+N** next saved face
- **Ctrl+Alt+B** background blur on / off

When you turn too far from the camera, InFaker shows your real face for that
moment instead of a smeared one.

### Photo Animator

A photo of a person, or an animal, copies your head movement, blinks and
expressions, live from your webcam or from a video. In a group photo, click the
person to animate. The **expression editor** changes a still photo directly:
smile, mouth, eyebrows, gaze and head turn.

### Lip Sync

Make a face in a video or a single photo say a new soundtrack, from a sound file
or recorded on the spot, with an optional voice change.

### Voice Changer

- **31 live effects** in five groups, from Deeper and Chipmunk to Radio / phone,
  Robot and Stadium, straight into calls through the free VB-CABLE virtual microphone.
  InFaker installs VB-CABLE when you ask.
- **AI voices** that sound like a real person. Make one from a recording, only
  with the speaker's consent ticked.
- **Record the changed voice** and save it as MP3, M4A or WAV.
- **Change the voice in a recording** or in a video's soundtrack.
- **Ctrl+Alt+V** turns it on and off from any app.
- **Your own presets**: make one with sliders and hear it live, then share it as
  a small, open JSON file:

```json
{
  "infaker_voice_preset": 1,
  "name": "Late-night radio host",
  "pitch": -3, "formant": 0.92, "reverb": 0.15, "drive": 0.1,
  "robot": false, "whisper": false, "radio": false,
  "echo": 0, "ring_hz": 0, "vibrato_hz": 0, "vibrato_depth": 0,
  "lowpass_hz": 0, "highpass_hz": 0
}
```

Every field except `name` is optional. InFaker checks every imported file:
unknown fields are ignored and values are held to safe ranges.

### Saved Faces and Batch

- **Saved Faces** - a face made from three to five photos of the same person is
  far more convincing than one. Saved faces are searchable and usable on every
  screen, and InFaker warns when the photos may be of different people.
- **Batch** - put the new face into many photos and videos at once.

### Deepfake Check

Drop in any picture or video and InFaker tells you whether it carries its labels:
the "made with AI" metadata and the invisible watermark.

### Awareness export

The original and the fake side by side, with what to look for. Made for
training sessions.

---

## Built-in safety and labels

These are always on and have no switch.

- **Explicit content is refused.** Three independent detectors check every
  photo, every part of a video and the live camera several times a second; two
  must agree.
- **Everything InFaker saves is labelled as AI-made**, invisibly: IPTC "made
  with AI" metadata and a watermark that survives JPEG recompression and
  resizing. The live camera's picture carries the watermark too. Nothing visible
  is added.
- **Voices copied from a recording need the speaker's consent**, ticked and
  stored with the voice.

Use the face or voice of a real person only with their consent. Read the Terms &
Conditions shown at first start.

---

## AI models

InFaker downloads each model the first time a feature needs it, checks it against
a pinned SHA-256 fingerprint, and keeps it so the feature works offline
afterwards. **Settings > Models** lists them by feature, with sizes and licences,
and can delete any to free the space.

| Models | Used for |
| --- | --- |
| Finding faces | Every face feature |
| Face swap engines | Photo Swap, Video Swap, Live Camera, Batch |
| Face sharpening | The Balanced and Best quality choices |
| Blending helpers | Keeping hands and glasses in front of the face |
| Background effects | Blur or replace the background on Live Camera |
| Nudity block | Every picture, always |
| Photo Animator | People, and animals |
| Lip Sync | Lip Sync |
| AI voice (OpenVoice V2, MIT) | AI voices - included in the installer |

The models are made by others and keep their own licences - several are for
non-commercial or research use only.

---

## Privacy

InFaker works on your machine and does not upload the photos, videos or voices
you use, or anything you make. It collects no telemetry.

Network requests happen only when you use a feature that needs one: a model
download the first time a feature needs it, the optional CUDA pack or VB-CABLE
when you ask, and the optional update check.

Your settings, saved faces and voices stay in your Windows account on this
machine. When you uninstall, InFaker offers to remove them, and to remove
VB-CABLE if InFaker installed it. Settings > Devices removes InFaker Camera and
VB-CABLE at any time.

---

## Author

**Fady Azzi**

Copyright © 2026 Fady Azzi. All rights reserved.

---

## NOTE

Some anti-virus products or EDRs might block the download of the exe file, as it
is not yet signed with a code-signing certificate. You can download the zip file
as a workaround.

Please download the latest exe or zip version from the "Releases" section on the
right, or use the direct links below.

Direct link to the exe is:
https://github.com/FadyAzzi/InFaker/releases/latest/download/InFakerInstaller.exe

Direct link to the zip is:
https://github.com/FadyAzzi/InFaker/releases/latest/download/InFakerInstaller.zip
