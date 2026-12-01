# Privacy Policy — Autocut Time Logger

**Effective Date:** December 1, 2026  
**Plugin Name:** Autocut Time Logger (UXP Plugin ID: `74b7f7d1`)  
**Platform:** Adobe Premiere Pro (25.6 and later)  
**Developer:** Joel Lucas Moura  
**Contact Email:** falecomjoellucas@gmail.com  

---

## 1. Overview

Autocut Time Logger ("the Plugin") is a local, offline utility panel for Adobe Premiere Pro developed by Joel Lucas Moura. Your privacy is fundamental to how the Plugin is built: **Autocut Time Logger does not collect, store, transmit, sell, or share any personal data, media files, transcripts, project information, or usage analytics.**

All processing happens 100% locally on your computer inside Adobe Premiere Pro's UXP sandbox.

---

## 2. Information We Do Not Collect

The Plugin does **not** collect or transmit:
- Personal identification information (name, email, IP address, or device identifiers)
- Video, audio, or Premiere Pro project files
- Transcripts, subtitles, scripts, spreadsheets, or timecode notes
- Telemetry, crash reports, cookies, or tracking analytics

No separate third-party user account, login, or external API key is required inside Autocut Time Logger. Subscription billing and payment processing are handled exclusively by **Adobe Creative Cloud Marketplace / Adobe Exchange** — the developer never receives, processes, or stores your payment card or billing details.

---

## 3. Permissions Used and Why

To provide its core features inside Adobe Premiere Pro, the Plugin requests only the minimum required UXP permissions:

1. **Local File System (`localFileSystem: "request"`):**
   - Used exclusively when you click **Import File** or drag and drop a file (`.json`, `.srt`, `.vtt`, `.csv`, `.tsv`, `.txt`, `.docx`, `.doc`, `.rtf`, `.pdf`, `.md`) to read timecodes and transcript entries locally.
   - Access is granted strictly on a per-file basis through the operating system's native file picker. The Plugin cannot scan your hard drive or access files you did not explicitly select.

2. **Clipboard (`clipboard: "readAndWrite"`):**
   - Used exclusively when you click **Paste Clipboard** or paste text into the Bulk Paste drawer or timecode visors.
   - Clipboard contents are parsed in memory to extract timecodes and are never sent outside your machine.

3. **Premiere Pro Host API (`premierepro`):**
   - Used locally to read Source Monitor clip metadata (clip name, frame rate, start timecode, In/Out marks) and insert marked cuts and sequence markers into your active timeline sequence.

---

## 4. Local Data Storage

Autocut Time Logger uses the host panel's local storage (`localStorage`, key `autocuttimelogger.state.v1`) strictly on your computer to preserve your current working session (cut list, labels, timecode mode `REL`/`ABS`, and manual start timecode override) across Premiere Pro restarts.

You can clear this local data at any time by clicking **Clear** inside the Plugin or uninstalling the Plugin.

---

## 5. External Links

The Plugin footer contains a link to the developer's LinkedIn profile (`https://www.linkedin.com/in/joellucasmoura/`). Clicking this link opens your default web browser outside Premiere Pro. The Plugin itself makes no background network requests. External websites are governed by their own privacy policies.

---

## 6. Children's Privacy

Autocut Time Logger is a professional video-editing tool and does not knowingly collect any data from anyone, including children under the age of 13 (or the applicable age of digital consent in your jurisdiction).

---

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in the Plugin or legal requirements. Any updates will be reflected by the "Effective Date" at the top of this document.

---

## 8. Contact

If you have any questions about this Privacy Policy or the Plugin's data practices, please contact:

**Joel Lucas Moura**  
Email: [falecomjoellucas@gmail.com](mailto:falecomjoellucas@gmail.com)  
Support / Profile: [https://www.linkedin.com/in/joellucasmoura/](https://www.linkedin.com/in/joellucasmoura/)
