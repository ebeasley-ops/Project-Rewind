# Project REWIND — The Lost Archives
Bureau of Historical Technology Recovery (BHTR)

This bundle adds three integrated digital stations to the existing six-mission classroom project. All data and prerecorded cassette audio are embedded in the HTML pages. The readers do not access or modify real disks, tapes or microfiche. No external API, login, cloud speech service, installation or build step is required.

## Upload to your existing GitHub Pages repository

1. Extract the ZIP into a new folder on your computer. **Do not upload the ZIP file itself.**
2. Back up your existing repository before replacing the homepage. Check which directory GitHub Pages currently publishes (the repository root or a docs folder).
3. Upload the contents of the extracted folder into that published directory, retaining the learning folder and its contents. Replace the old index.html and the older microfiche-reader.html with the versions from this bundle. The existing mission-recording-studio.html is included under the same filename.
4. Commit the files. .nojekyll is supplied; if your upload interface hides it, you can create an empty file named .nojekyll separately if needed.
5. Once your existing Pages site has redeployed, open the site address from repository Settings > Pages. The new homepage should link to the three archive readers and practice tools.
6. Add the actual HTTPS page URLs to Google Classroom as **links**, not as HTML file attachments or Drive previews. For example, if your Pages address is https://YOUR-USERNAME.github.io/project-rewind/, add:
   - https://YOUR-USERNAME.github.io/project-rewind/ (mission home)
   - https://YOUR-USERNAME.github.io/project-rewind/floppy-reader.html
   - https://YOUR-USERNAME.github.io/project-rewind/cassette-player.html
   - https://YOUR-USERNAME.github.io/project-rewind/microfiche-reader.html
   - https://YOUR-USERNAME.github.io/project-rewind/mission-recording-studio.html (recording assignment or teacher resource)
   Replace the placeholder with your actual site address. Do not replace existing unrelated pages or other classroom projects.

## Local offline use

Extract the complete bundle and open index.html in a current desktop browser. All three virtual stations and reference/practice pages are local, with cassette audio embedded. The recording studio requires a browser context that permits microphone access; use your HTTPS GitHub Pages site if microphone access is blocked from a local file.

## Student workflow

- Use the physical folder instructions to locate an archive ID, then load the appropriate virtual device. IDs are not offered in a dropdown, so students must use their evidence. Ordinary decoy artifacts remain plausible records.
- Disk terminal: insert, open a file, return to the directory, eject.
- Cassette player: load, choose the appropriate side, choose a track and press Play. Pause, rewind, stop or seek as needed. The transcript is available for accessibility or teacher-directed support. Download the selected MP3 if desired for future transfer to tape.
- Microfiche reader: load the archive, choose a frame, magnify and navigate the sheet. The earlier three archives remain and the Time Capsule archive has been added.
- Learning tools: existing cipher, binary, ASCII and Morse practice activities are included in the learning folder.
- Recording studio: use ready-made, write-your-own or Mad Libs scripts; record up to 30 seconds; preview and export WAV. Enter the approved extension yourself. The studio does not upload audio or automatically configure the telephone system.

## Teacher notes

- Cassette recordings use synthetic voices, with genuine short/long Morse timing. All nine embedded MP3 tracks are under 30 seconds. The player does not need microphone permission.
- The recorded Morse messages are deliberately not decoded by the player. The transcripts contain the raw dots and dashes. Voice messages include their spoken clues.
- The student-facing site contains fictional puzzle data. It intentionally does not include printable teacher keys or configured telephone extensions. Static website source contains the puzzle records, so this is a classroom activity, not a secure testing environment. Do not publish private records or student audio.
- Keep actual teacher answer keys and extension recordings private. If students are recording audio, use your school's approved policies and tools.
- Test device audio, microphone permission, playback, shared-reader IDs and the physical phone system before the activity. Shared computer browsers may preserve old recording-studio drafts in local storage.

## Validation

JavaScript syntax, archive ID/file/side/frame logic, local navigation links and all nine embedded MP3s were checked. The terminal and cassette UI state logic was tested using simulated browser elements; live browser rendering, microphone recording and audio output on school devices still need a quick classroom check. No GitHub repository was changed automatically.
