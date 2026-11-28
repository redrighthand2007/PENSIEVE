<div align="center">

# 🪄 PENSIEVE

**A wizarding home on your phone, holding everything you learn, remember and do.**

![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.13-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-3DDC84?logo=android&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20development-orange)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ About

PENSIEVE is an offline-first, Harry Potter themed Flutter app. The home screen is a **Hogwarts castle**, and every feature is a **room** you walk into: a place to capture memories, keep a journal, review what you've learned, track habits and cast spells by voice or wand gesture.

It is also a long-running learning project. Each room is designed to apply something from college: **DBMS, DSA, computer networks, operating systems, security, software engineering and AI/ML**. New rooms keep getting added over time.

> 🚧 **Status:** early development. The project setup is done and the first milestone, *The Castle opens* (v0.1), is in progress.

---

## 🏰 The Castle

On first launch the **Sorting Hat** puts you in a house (Gryffindor, Slytherin, Ravenclaw or Hufflepuff), which sets the app's colours. Then the castle opens.

| | Room | What it does |
|---|---|---|
| 🧠 | **The Pensieve** | Capture memories (notes, links, photos, voice), tag and link them, with a full edit history |
| 🔮 | **Remembrall** | Daily spaced-repetition review (SM-2) with streaks |
| ⏳ | **Time-Turner** | "On this day": what you captured a week, a month or a year ago |
| 🦉 | **Owl Post** | Letters to your future self, sealed until a date you choose |
| 📚 | **Library** | Subjects, syllabus progress and a code vault |
| 🛋️ | **Common Room** | Journal with daily entries and mood |
| 🧪 | **Potions Class** | Habit tracker, where each habit is an ingredient you add daily |
| 💰 | **Gringotts** | Expense and savings tracker |
| 🗺️ | **Marauder's Map** | Interactive graph of linked memories |
| 🚪 | **Room of Requirement** | Universal search, and later an AI chat over your own notes |

…and more: Classroom, Chocolate Frog Cards, Divination, Quidditch Pitch, House Points, the Daily Prophet and the Owlery for notifications.

### 🪄 Spellbook

Cast spells by **voice** or by **drawing a wand gesture** on screen:

| Spell | Effect |
|---|---|
| *Lumos* / *Nox* | Torch on / off |
| *Accio* `<thing>` | Find and open a memory |
| *Scribbly* | Quick-capture a new memory |
| *Obliviate* / *Reparo* | Delete a memory / undo or restore it |
| *Colloportus* / *Alohomora* | Lock / unlock the vault |
| *Expecto Patronum* | Open your happy memories |

Gestures are recognised with a hand-written **$1 Unistroke Recognizer**, and voice spells use on-device speech-to-text.

---

## 🛠️ Tech stack

| Layer | Choice |
|---|---|
| App | Flutter (Dart), Android first, then iOS |
| Local database | SQLite through Drift, with full-text search (FTS5) and migrations |
| Sync | Offline-first; backend chosen at v0.6 |
| Later | End-to-end encryption, on-device semantic search |

<details>
<summary><b>🎓 Where each college subject shows up</b></summary>

| Subject | In PENSIEVE |
|---|---|
| DBMS | Schema design, indexes, full-text search, migrations, edit-history tables |
| DSA | Link graph, search ranking, SM-2, the $1 gesture recognizer |
| Computer Networks | Sync API, retries, offline queue |
| Distributed Systems | Conflict resolution (last-write-wins, then CRDTs) |
| Operating Systems | Background jobs, notifications, file storage, permissions |
| Security | Auth, biometric lock, encryption |
| Software Engineering | Architecture, tests, CI, releases |
| AI/ML | Speech recognition, semantic search, "Ask the Pensieve" |

</details>

---

## 🗺️ Roadmap

- [x] **Setup**: Flutter project for Android and iOS, running on a real device
- [ ] **v0.1 The Castle opens**: castle home screen, Sorting Hat theme, The Pensieve (create, edit, tag and search memories)
- [ ] **v0.2 History & Common Room**: memory edit history and timeline, journal with mood
- [ ] **v0.3 Spellbook I**: voice and wand-gesture spells
- [ ] **v0.4 Remembrall & Owlery**: spaced-repetition review, streaks, notifications
- [ ] **v0.5 Owl Post & Time-Turner**: sealed letters and "on this day"
- [ ] **v0.6 Sync**: accounts and offline-first sync
- [ ] **v0.7+ More rooms**: Library, Gringotts, Potions, Marauder's Map, House Points, Vault Lock…

The full plan is in [VISION.md](VISION.md), and step-by-step progress is tracked in [docs/PROGRESS.md](docs/PROGRESS.md).

---

## 🚀 Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.47 or newer) and an Android device or emulator.

```bash
git clone https://github.com/redrighthand2007/PENSIEVE.git
cd PENSIEVE
flutter pub get
flutter run
```

## 📁 Project structure

```
lib/            App source code (Dart)
test/           Widget and unit tests
android/, ios/  Platform projects
docs/           Progress tracker and learning guide
VISION.md       What PENSIEVE is and where it is going
```

---

## 📜 License

Released under the [MIT License](LICENSE).

<div align="center"><i>"Mischief managed."</i></div>
