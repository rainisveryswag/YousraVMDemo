# ViewModel + LiveData Demo — by rainisveryswag

An Android lab showing exactly why rotation destroys your UI state and how to fix it properly using **ViewModel + LiveData**.

---

## What this is

A counter app built twice on purpose:

- **Part 1** — the naive way. State lives in the Activity. Rotate the screen, lose your count. Classic.
- **Part 2** — the right way. State lives in a ViewModel, observed via LiveData. Rotation? Doesn't matter.

Same UI. Same logic. Two very different outcomes.

---

## Project structure

```
app/src/main/java/com/example/viewmodellivedatademo/
├── MainActivity.java       # UI layer — observes LiveData, delegates to ViewModel
└── CounterViewModel.java   # Business logic — holds MutableLiveData, survives rotation
```

---

## Setup

| Property | Value |
|---|---|
| Language | Java |
| Min SDK | API 24 (Android 7.0) |
| Target SDK | API 36 |
| Lifecycle | 2.10.0 |

Dependencies in `build.gradle.kts`:

```gradle
implementation("androidx.lifecycle:lifecycle-viewmodel:2.10.0")
implementation("androidx.lifecycle:lifecycle-livedata:2.10.0")
```

---

## Run it

```bash
git clone https://github.com/rainisveryswag/lab18_dev.git
# Open in Android Studio → File → Open → select the folder
# Hit ▶️ Run
```

---

## Test it yourself

**Proving the bug (Part 1)**
1. Tap increment 10 times
2. Rotate the screen (`Ctrl+F11` on emulator)
3. Counter resets to 0 — data gone ❌

**Proving the fix (Part 2)**
1. Tap increment 15 times
2. Rotate the screen (`Ctrl+F11`)
3. Counter stays at 15 — data survives ✅

---

## How it works

**ViewModel** is scoped to the Activity's `ViewModelStore`, not the Activity itself. When the system destroys and recreates the Activity on rotation, the ViewModel stays alive. No `onSaveInstanceState` gymnastics needed.

**LiveData** is lifecycle-aware. The observer only fires when the Activity is in `STARTED` or `RESUMED` state, so there are no crashes from updating a dead UI, and no memory leaks from forgotten listeners.

**MutableLiveData vs LiveData** — the ViewModel holds a `MutableLiveData` privately and exposes it as `LiveData` to the Activity. The Activity can read, but not write. Clean separation.

**setValue vs postValue** — `setValue` is for the main thread, `postValue` is for background threads. Use the right one.

---

## Before vs After

| | Without ViewModel | With ViewModel |
|---|---|---|
| Survives rotation | ❌ | ✅ |
| Auto UI updates | ❌ | ✅ |
| Thread-safe | ❌ | ✅ |
| MVVM compliant | ❌ | ✅ |
| Handles complex state | ❌ | ✅ |

---

## Author

**yousra** — [rainisveryswag](https://github.com/rainisveryswag)
