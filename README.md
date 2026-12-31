======================================================================
                              HELLFIRE S
                          The Another Story
                       PC Engine Super CD-ROM²

             English Translation by TruMisery + AI Assist
======================================================================

ABOUT THE GAME
--------------

Kaoru Togo and Yu Togitsu pilot Stunbeat fighters against an invading
force. Switch between forward, backward, vertical and diagonal fire
to tackle enemies approaching from different directions, alone or
with a second player.

Released in Japan on April 12, 1991, Hellfire S - The Another Story
adapts Toaplan's arcade shooter for the PC Engine CD-ROM². Published
by NEC Avenue, it adds a distinct story, voiced cinemas and a CD
soundtrack.


ABOUT THE TRANSLATION
---------------------

English translation release v1.0.

* Added English subtitles for 94 story and narration cues across
  the opening, story scenes, stage intermissions and ending dialogue.
* Reviewed character names and terminology, including Togo, Togitsu,
  Stunbeat, Yugol and the Einstein Crack.
* Added outlined subtitles that preserve the surrounding artwork
  and keep a 16-pixel TV-safe bottom margin.
* Improved subtitle timing, clearing and scene transitions.
* Added an optional invincibility code with confirmation chimes.
* Upgraded the game from CD-ROM² to Super CD-ROM² to provide the
  additional RAM needed by the English subtitle system.

The Japanese voices, original music, sound effects and all 22 CD
audio tracks are retained. There is no English dub. The pause-code
confirmation chimes provide the added audio feedback.

Track 01's out-of-game audio warning is left untranslated and has
no subtitles. Existing English title, menu and gameplay labels,
original artwork and the original staff roll are retained. Printed
packaging and the Japanese manual are outside this patch's scope.

English translation, localization review, project direction and
playtesting: TruMisery.
AI Support: OpenAI ChatGPT / Codex, for translation assistance,
implementation, debugging and verification.

This is an unofficial fan translation. The patch package contains
no game images or BIOS files.


WHAT YOU NEED
-------------

* Delta Patcher or a compatible xdelta3 patcher.
* A Super CD-ROM²-compatible setup with System Card 3.0 support.
  The original CD-ROM²/System Card 2 configuration is not supported.
* Your own unmodified Japanese Redump-style image of Hellfire S -
  The Another Story, disc code NAPR-1017, with one CUE and 24
  separate BIN files together in a folder.

Both data tracks must be patched: Track 02 AND Track 24. They use
raw MODE1/2352 format. Compare the complete original BIN files with
these checksums, including stored pregaps. These are not checksums
of extracted ISO data or of the entire disc.

Original Japanese data tracks:
  Hellfire S - The Another Story (Japan) (Track 02).bin
  Hellfire S - The Another Story (Japan) (Track 24).bin

  Track 02
    Size:   5,157,936 bytes
    CRC-32: 8E06CBD4
    MD5:    565B0F37C6E1D4046CA4BA362D56C125
    SHA-1:  3EF76CCA5CEB98E36377863212C731274F7E450E

  Track 24
    Size:   4,809,840 bytes
    CRC-32: 50A1B779
    MD5:    B84D892BF5C3530F7E94EDF523BEE1CB
    SHA-1:  E1D973486FE82560B4B3136BFBC364A6B3E7C323


HOW TO PATCH
------------

Use BOTH patch files:

  Hellfire S [PCESCD][English][TruMisery] (Track 02) v1.0.xdelta
  Hellfire S [PCESCD][English][TruMisery] (Track 24) v1.0.xdelta

1. Keep your original dump safe. Make a working copy of the entire
   folder, including all 24 BIN files and the CUE.

2. Check the original Track 02 and Track 24 BINs against the source
   checksums above. Apply the Track 02 patch to the clean Japanese
   Track 02 BIN and save the result into your working copy.

3. Apply the Track 24 patch to the clean Japanese Track 24 BIN and
   save that result into the same working copy. Each patch is used
   once, on its matching ORIGINAL track. Do not patch an older
   English build or the already-patched English release.

4. Keep each BIN filename consistent with its CUE FILE entry.
   Retaining the original filenames in the working copy is fine.
   If you rename any BINs, update their CUE references too.

5. Verify both patched tracks against the output checksums below.
   Track 24 grows to hold the translation data; retain the complete
   patched file.

6. Open the CUE in your emulator, copy the complete English folder
   to your device, or select the CUE in your disc-burning software.
   Keep all 24 BIN files beside it. Use Super CD-ROM²/System Card
   3.0 support and start from a fresh boot instead of loading a
   state from an unpatched or older build.

Only Tracks 02 and 24 change. Leave Tracks 01 and 03-23, track
order, INDEX positions and pregaps unchanged. Keep the separate
BIN/CUE layout. Neither patch applies to a CUE, merged image,
extracted ISO, CHD or audio track.

The ready-to-play English BIN/CUE set already contains both updates
and does not need these patches applied again.

Patched English data-track checksums:

  Track 02
    Size:   5,157,936 bytes
    CRC-32: 715CAC41
    MD5:    89BAE30413966D8FC9CA2DB1E277FB8D
    SHA-1:  40A31A93B050C457D0D8F1361480817B7E7B7679

  Track 24
    Size:   5,035,632 bytes
    CRC-32: 0BBDD0A4
    MD5:    6614C3F361A6B5BBF88103CE0BD6EDBD
    SHA-1:  6F29C3FFE72F1E3BFC7113171977156D0FF4C06F

Both release patches were applied to the original Japanese tracks.
The results match the current English release byte for byte. All
22 audio tracks remain byte-identical to the supplied Japanese image.

If verification fails, check that you used the correct original
track and matching patch. Confirm that every BIN belongs to the
same disc and that each filename matches its entry in the CUE.


OPTIONAL INVINCIBILITY CHEAT
----------------------------

During gameplay, press RUN to pause. On player one's controller,
tap the following directions in order. Release the D-pad between
taps, especially when repeating a direction.

        Up, Up, Up, Down, Down, Down, Left, Right, Left, Right

A rising three-note chime confirms invincibility is ON. Enter the
same sequence again while paused to turn it OFF; a falling chime
confirms this. Press RUN to resume. Both ships are protected in
two-player mode.

Holding a direction counts once. A wrong input or diagonal resets
the sequence. Invincibility starts OFF after a fresh boot/reset
and stays enabled across stages until switched off. It prevents
new collision damage but cannot undo a death already in progress.


TESTING AND KNOWN ISSUES
------------------------

A full playthrough was completed on real hardware. Project
playtesting covered these systems:

  * Analogue Duo + Turbo EverDrive Pro - Full playthrough
  * Geargrafx - Partial playthrough
  * CoreGrafx + Super HD System 3 Pro - Partial playthrough
  * Turbo Duo - Partial playthrough

Additional emulator checks covered the translated scenes, subtitle
timing and clearing, scene transitions, artwork preservation, disc
loading, and the invincibility toggle and confirmation chimes.

Some original sprite-limit flicker can still occur during busy
gameplay. Additional Super CD-ROM² RAM does not remove the console's
sprite limits. Original horizontal details in the cinematic
artwork have been retained.

If you find a problem, please include your system, disc revision,
stage or scene and the steps that led to it. A screenshot or short
video is especially helpful.


Thank you for playing!

TruMisery
