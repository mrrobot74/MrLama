# MrLama

Ein browserbasierter **Web-Audio-Formant-Synthesizer** als Single-File-Web-Applikation – eine Hommage an *Delay Lama* von AudioNerdz.

## Screenshots

### Übersicht (Ruhezustand)
![MrLama Übersicht](screenshots/mrlama-overview.png)

### Aktiver Gesangsmodus (`Ethereal Echo Temple`, Note C4)
![MrLama Aktiver Gesangsmodus](screenshots/mrlama-active.png)

## Features

- **Web Audio Formant-Synthese:** Glottis-Sägezahn-Oszillator kombiniert mit einer zuschaltbaren Sub-Oktave (*Throat Sub*), drei parallelen Bandpass-Formantfiltern für stufenloses Vokal-Morphing (`[U] OOH` bis `[I] EEH`) sowie einem Stereo Ping-Pong Delay mit Tiefpass-Dämpfung im Feedback-Pfad.
- **Animierter tibetischer Mönch:** Echtzeit-2D-Canvas-Animation (Mundform, Augenbrauen, Kopf- und Handbewegung reagieren auf Formant, Tonhöhe und Vibrato).
- **X/Y-Pad:** Gleichzeitige Steuerung von Vokal-Formanten (X-Achse) und Delay-Mix / Feedback (Y-Achse).
- **6 VST-Drehknöpfe (Rotary Knobs):** *Glide*, *Vibrato Rate*, *Vibrato Depth*, *Delay Time*, *Throat Sub* und *Master Volume* – bedienbar per Ziehen (mit `Shift` für Feinjustierung), Mausrad, Doppelklick-Reset und Pfeiltasten.
- **5 Presets:** *Original MrLama 2002*, *Deep Tantric Throat*, *Ethereal Echo Temple*, *Psychedelic Trance Monk* und *Nasal Acid Monk*.
- **2-Oktaven-Klaviatur:** Spielbar per Maus/Touch (inkl. Glissando-Ziehen), Computertastatur (QWERTZ/QWERTY) mit Last-Note-Priority-Legato sowie **Web MIDI** (inkl. Pitch-Bend und Modwheel CC1).

## Nutzung

1. Die Datei [`index.html`](index.html) direkt in einem modernen Browser öffnen (für Web MIDI ggf. über einen lokalen HTTP-Server oder HTTPS starten).
2. Auf **„CLICK TO AWAKEN MRLAMA“** klicken, um die Audio-Engine zu aktivieren.
3. Über die Bildschirmklaviatur, Computertastatur (`A`–`;`, inklusive `Y`/`Z`) oder ein verbundenes MIDI-Keyboard spielen.

## Autor

`mr.robotic@googlemail.com`
