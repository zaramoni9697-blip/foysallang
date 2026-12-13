# FoysalLang

**Less code. More output.**
**One language. Everything.**
**Code on your phone. Build anything.**

FoysalLang is a programming language made for phones by **Md Foysal Alom of
Bangladesh**. With short English code you can make phone apps, 2D and 3D
games, websites, charts, Internet and API programs, your own small AI, and
a small assistant. It can also run real Python, use HTML, CSS and JavaScript
in a safe box, link project files and libraries, and turn your own program
into an Android APK.

This package has Android **v3.9**. The playground is **v21**.

The screenshot in this package is a real editor screenshot from the
creator's phone. It shows a small app program, not a mock-up.

## Install on Android

You need Android 8 or newer.

1. Copy `FoysalLang-v3.9.apk` to your phone.
2. Tap the APK file.
3. If Android asks, allow your browser or Files app to install apps.
4. Tap Install, then open FoysalLang.

Only install an APK from a place you trust. `SHA256SUMS.txt` has the
SHA-256 checksum of this exact APK.

## Your first program

Open FoysalLang and tap Run. This is the first program:

```text
let name = "Foysal"
let score = 100

fn greet(name) {
    return "Hello " + name + "!"
}

print(greet(name))

if score >= 50 {
    print("Passed 🔥")
} else {
    print("Try again")
}

repeat 3 {
    print("FoysalLang is running")
}
```

Then open **Files** and try the examples. **Learn** has short lessons.

## Examples to try first

- **My Chat AI** — teach your own AI a question and answer, save it, and ask again.
- **3D Coin World** — drive with the joystick and collect coins.
- **Space Shooter** — joystick, fire button, sounds and bursts.
- **Linked website** — one project with `main.foy`, `index.html`, `style.css` and `app.js`.
- **Mini JARVIS** — talk or type: battery, time, weather, torch, apps, reminder, orb and Home.

The `examples/` folder has exact example code from the app.

## Permissions, in plain words

FoysalLang can ask for vibration, Internet and network state, location,
notifications, alarms and exact reminders, display over other apps for the
orb, and a foreground service to keep the orb alive.

Assistant powers do not turn themselves on. You turn on the phone switches
yourself in **Settings → Assistant powers**, and FoysalLang shows exactly
which powers a program asks for before that program runs. You can cancel,
run without powers, or allow and run. The navigation service can do back,
home, recents, notifications, lock and screenshot. It cannot read your
screen, notifications, messages or passwords. A program cannot call or
send an SMS by itself; the dialer or messages app opens and you tap.

There is no wake word. Tap Talk to let Mini JARVIS listen.

## Safety

- Read unfamiliar code before you run it, especially code that asks for
  assistant powers, Internet, camera, location or AI.
- A library is code too. Importing a `.foylib` shows it first; save it only
  if you trust it.
- If you use Gemini AI commands, put your own AI key only in Settings.
  Never put a key in program code, a screenshot or a shared file. The key
  is not put into exported apps or websites.
- HTML/CSS/JavaScript and Python run in isolated boxes away from your AI
  key, editor, saved programs and private data.
- An exported program's code can be read, so never put a secret in code.

## Honest limits

- Your own AI is a real small AI that knows only what you teach it. It is
  not ChatGPT-size, and a phone cannot train a ChatGPT-size model.
- The bytecode compiler is in the playground only. It is not native
  machine code, has no guaranteed speedup, and is not C++ speed.
- Python and Gemini AI do not run in exported apps. Your own brain AI does.
- Local login is for that phone only. It is not a cloud account and there
  is no password recovery.
- No wake word is included.
- 3D is a small software renderer: no photo textures, model files or
  shadows, and at most 120 shapes in a frame.
- There is no online library store yet. A library can be shared as a
  `.foylib` file.
- The local server works on the same Wi-Fi while the app preview is open.
  Use Wi-Fi you trust and do not serve private things.

## Licence

The creator has not chosen a licence for this package yet.

Created by **Md Foysal Alom**, Bangladesh.
