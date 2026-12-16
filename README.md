<h1 align="center">SHAMUS 3</h1>

<p align="center">
  <b>A detective's desk drawer for your Mac.</b><br>
  Slide it out from the edge of the screen, hand the detective one line, and pull a tool off the bookshelf.
</p>

<p align="center">
  <a href="https://github.com/ReviKim/SHAMUS-releases/releases/latest/download/SHAMUS-3.pkg"><b>⬇ Download SHAMUS 3 for Mac (.pkg)</b></a><br>
  <sub>Latest version · Apple silicon · macOS 26 or later · <a href="https://github.com/ReviKim/SHAMUS-releases/releases">all releases</a></sub>
</p>

<p align="center">
  <img src="docs/readme/book-open.png" alt="A book from the detective's library opening into an app" width="860">
</p>

SHAMUS ("shamus" is old slang for a detective) has no Dock icon. It lives in a **drawer** at the edge of your screen. The drawer holds small **boxes** (today's to-dos, music, clipboard, next event), a **search line** that understands plain sentences, and **the detective's library**, a bookshelf where every book is an app.

> **Language:** the app's interface and most commands are in Korean. Keywords such as `할일` (to-do), `맥` (Mac) and `영어로` (into English) are listed with their meanings below.

> **Coming from SHAMUS 2?** SHAMUS 3 is a separate app and installs next to SHAMUS 2. The one-line launcher under the notch became the drawer. The detective pet, the meeting recorder and the downloadable AI engine are not part of SHAMUS 3. The last SHAMUS 2 is still available [here](https://github.com/ReviKim/SHAMUS-releases/releases/tag/v2.1.1).

---

## Contents

- [Main features](#main-features)
- [Requirements](#requirements)
- [Install](#install)
- [User guide](#user-guide)
  - [The drawer](#1-the-drawer)
  - [Ask the detective (search line)](#2-ask-the-detective-search-line)
  - [Boxes](#3-boxes)
  - [The detective's library](#4-the-detectives-library)
  - [Files: shelf, pouch and clipboard](#5-files-shelf-pouch-and-clipboard)
  - [Light alerts](#6-light-alerts)
- [Keyboard reference](#keyboard-reference)
- [Privacy](#privacy)
- [Updates](#updates)

---

## Main features

| | Feature | What it does |
|---|---|---|
| 🗄 | **The drawer** | Slides out from the screen edge. Boxes on top, search in the middle, your folders and apps below |
| 🔎 | **Ask the detective** | One line finds apps, files (including text inside files), images and screenshots, contacts and calendar events |
| 🧮 | **Instant answers** | Calculator, currency conversion and on-device translation as you type |
| 🖥 | **Mac commands** | Type `맥` for lock, sleep, dark mode, sound output, network location and more |
| 📚 | **The detective's library** | A bookshelf of 12 built-in apps. Pick a book and it opens into a window |
| ✅ | **To-do manager** | Projects, tags, due dates, repeats, a forecast, a WBS timeline and a weekly report draft |
| 📸 | **Screenshot tool** | Capture several shots with one frame, and translate foreign text inside the frame in place |
| 🖼 | **Photo, video and text tools** | Image editor, image viewer, 9:16 video editor with auto-subtitles, tabbed text editor |
| 🔭 | **Watch log** | See which apps are using your Mac's CPU and memory, and read system error logs in plain words |
| 📰 | **The detective's newspaper** | Top news with photos, plus scores and standings for the teams you follow |
| 🤖 | **On-device AI** | Understands plain sentences with Apple's built-in model. Nothing to download |

---

## Requirements

- A Mac with Apple silicon
- **macOS 26 or later**
- For AI sentence understanding: Apple Intelligence turned on in System Settings

---

## Install

SHAMUS is shared with our team as a ready-made app. The source code is kept in a separate private repository.

1. Download [**SHAMUS-3.pkg**](https://github.com/ReviKim/SHAMUS-releases/releases/latest/download/SHAMUS-3.pkg) (this link always points to the latest version).
2. Open the downloaded file. The macOS installer starts. Click **Continue** and **Install**, then enter your Mac's administrator password. SHAMUS 3 is installed in Applications and opens by itself. The installer and the app are signed and notarized by Apple, so there is no security warning.
3. A welcome window shows the shortcut (**⌥ Space**). Features that need access to Contacts, Calendar, Reminders or Screen Recording ask for it the first time you use them, and you can manage them in **Settings › 보안과 권한** (Security and permissions).

> An older SHAMUS 3 is quit and moved to the Trash. Your settings and data are kept. SHAMUS 2 is not touched.
>
> Please don't drag the app into Applications. A dragged copy belongs to your user account, and on some Macs it then fails to open with "SHAMUS 3 is damaged". Automatic updates also ask for the administrator password, so the app stays installed the same way.
>
> The `.zip` file on the Releases page is used by the app's automatic update. You don't need to download it.

---

## User guide

### 1. The drawer

- **Open it** by resting the pointer at the left edge of the screen for half a second, or press **⌥ Space** to open it with the search line ready.
- **It hides by itself** about a second after the pointer leaves. Use the **pin** button at the top to keep it open.
- **Wide or narrow.** The sidebar button switches between a wide drawer with names and a narrow rail of icons.
- You can move the drawer to the right edge, change its size, how long it takes to slide away and the shortcut in **Settings**.

Below the boxes you will find **찾기** (Find: images, screenshots, documents, downloads) and **즐겨찾기** (your favorite folders).

### 2. Ask the detective (search line)

Press **⌥ Space** and type. Answers such as sums and currency appear while you type. For anything else press **Enter**. When more than one place could answer, chips appear (All, Images, Documents, PDF, Screenshots, Downloads); switch with **⌘1–6**.

| Type this | What happens |
|---|---|
| `12*3+4`, `(1200+350)*3-40%` | Calculator result |
| `100달러` ($100), `5만원` (₩50,000) | Currency conversion |
| `안녕하세요 영어로` ("hello into English") | On-device translation |
| `카카오`, `safari` | Finds and launches the app |
| `지난주 견적 pdf` (last week's quote pdf), `최근 문서 3개` (3 recent documents) | File search with plain-language conditions |
| `내용 계약 해지` (content: contract cancellation) | Searches **inside** files |
| `스크린샷 배터리` (screenshot battery), `이미지 로고` (image logo) | Image search. Words after it also match text inside images *(text recognition is off by default)* |
| `맥` (Mac) | Lock, sleep, restart, dark mode, mute, sound output, network location… |
| `> uptime`, `명령어 ls -la` | Runs a Terminal command (risky commands are flagged first) |
| `할일 Write report #Work 다음주` | Adds a to-do with project and date |
| `메모 idea…` (memo) | Saves a quick note |
| `구글검색 …` | Opens a Google search in your browser |
| `아까 복사한 링크` (the link I copied earlier) | Looks through your clipboard history and shelf |

### 3. Boxes

Boxes are small cards at the top of the drawer. Choose which ones to show with the slider button next to **박스**.

| Box | Shows | Default |
|---|---|---|
| 수사 수첩 (Case notebook) | Today's to-dos | on |
| 사무실 라디오 (Office radio) | What is playing, with play controls | on |
| 증거 클립보드 (Evidence clipboard) | Recent copies | on |
| 탁상 달력 (Desk calendar) | Your next event | on |
| 창밖 날씨 (Weather) | Current weather | off |
| 잠복 근무 (Stakeout) | Focus timer | off |
| 증거물 상자 (Evidence box) | Files on the shelf | off |
| 현장 촬영 (Scene photo) | Screenshot buttons | off |
| 감시 일지 (Watch log) | One-line Mac status | off |
| 증거 사진첩 (Photo album) | Recent screenshots | off |

### 4. The detective's library

<p align="center">
  <img src="docs/readme/shelf.png" alt="The detective's library bookshelf" width="300">
</p>

Click **탐정의 서재** in the drawer. Each book is an app. Click a book to pull it out, then **펼치기** (Open) to open it as a window. Apps that are running appear as brass medals so you can jump back to them.

| Book | App | What it does |
|---|---|---|
| 수첩 | To-do manager | Today, projects, tags, forecast, WBS timeline, weekly report draft. Write `#project`, `@tag`, `내일` (tomorrow), `매주` (every week) on one line |
| 타자기 | Text editor | Tabs, side-by-side compare, pages, spelling fix with on-device AI |
| 카메라 | Image editor | Batch resize and convert, crop, curves, filters, text, retouch, masks |
| 필름 | Video editor | 9:16 timeline, transitions, music, on-device auto-subtitles |
| 알리바이 | Status phrase | Builds a status message from place and task, and copies it |
| 현장사진 | Screenshot tool | One frame, many shots. **번역** (Translate) replaces foreign text inside the frame with your language |
| 클립보드 | Clipboard | History of copied text, links, images and files, with a filter *(recording is off by default)* |
| 증거상자 | Shelf | Files you put aside for later |
| 앨범 | Image viewer | Flip through a folder, 1, 2, 4 or 6 images at a time |
| 장부 | Sheet search | Look up rows and serial numbers in your registered Google Sheets |
| 감시일지 | Watch log | Which apps use CPU and memory, system error records, and log or photo analysis |
| 신문 | The detective's newspaper | Top news with photos, an in-window reader, your teams' games and standings |

### 5. Files: shelf, pouch and clipboard

- **Pouch.** Start dragging a file anywhere and a small pouch appears next to the pointer. Drop the file on it to put it on the shelf.
- **⌥C** pastes the oldest file from the shelf into the app you are using (only while the shelf has files).
- Removed files go to the Trash, never straight to deletion.

### 6. Light alerts

When something new arrives (a copy, a file on the shelf, a finished download, a to-do that is due), a soft light flows along the drawer's edge and a small dot lights up on that row. Choose the colors and which events to show in **Settings › 외관 연출**.

---

## Keyboard reference

| Key | What it does |
|---|---|
| **⌥ Space** | Open or close the search line |
| **↑ ↓** | Move the selection |
| **Tab** | Move between areas |
| **⌘1–6** | Pick where to search (chips) |
| **Enter** | Open / run |
| **⇧ Enter** | Copy (file path, contact, link, answer) |
| **⌘ Enter** | Reveal the file in Finder |
| **⌥ Enter** | Extra action for the selected row (edit an image, copy a contact, run a command inline…) |
| **⌥C** | Paste a file from the shelf |
| **⌘ ,** | Settings |
| **Esc** | Back / close |

---

## Privacy

Most features run **entirely on your Mac**: file and image search, translation (including screenshot translation), the calculator, AI sentence understanding and auto-subtitles. Search words and file contents are not sent anywhere.

These features use the internet, and only for what they need:

- **Google search** opens your browser with the search words
- **Currency rates** from open.er-api.com (only currency codes are sent)
- **Weather** from Open-Meteo (only the location you set)
- **Album art** for the music box from Apple's iTunes search
- **News and scores** from Yonhap, The New York Times, BBC, ESPN, K League, KBO and KBL
- **Google Sheets** lookups talk to Google with your own sign-in (read-only)
- **Update check** on this GitHub repository every 6 hours

Passwords and tokens are stored only in the macOS **Keychain**. If you turn on iCloud sync, to-dos and status phrases are kept in your own iCloud Drive.

---

## Updates

You only install once. SHAMUS checks for a new version every 6 hours. When one is out, it shows a notice; click it and SHAMUS downloads the new version, swaps it in and restarts. It only accepts an app signed by our Apple developer account.

Every version and its change notes are listed on the [Releases](https://github.com/ReviKim/SHAMUS-releases/releases) page.
