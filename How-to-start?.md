1. Download and Extract

    Go to the ArghFx/MGT2-EDITOR
    repository https://github.com/ArghFx/MGT2-EDITOR
    and click Releases on the right side.
    Download the latest archive for your OS (.zip file for Windows).
    Extract the zip file into a new folder somewhere easy to find, like your Desktop or Documents.

2. Run the App
Open the extracted folder and double-click the version you want:

    mgt2-editor (Recommended): Standard version with the full interface, staff editor, and automatic backups.
    mgt2-creator: Same as Standard, plus tools to swap out game logos and icons.
    mgt2-lite: Stripped-down version for quick number edits only.

(Note: Because this is an indie tool without a paid Microsoft certificate, Windows SmartScreen might pop up a "Windows protected your PC" warning. Click More info -> Run anyway.)
3. Connect Your Save Folder

    On first launch, the app will ask to locate your Mad Games Tycoon 2 save folder. Let it auto-detect it.
    If auto-detect fails, point it manually to:
        Windows: C:\Users\<YourUsername>\AppData\LocalLow\Eggcode\Mad Games Tycoon 2\
        Linux (Proton): <SteamLibrary>/steamapps/compatdata/1342330/pfx/drive_c/users/steamuser/AppData/LocalLow/Eggcode/Mad Games Tycoon 2/
        macOS: ~/Library/Application Support/Eggcode/Mad Games Tycoon 2/

4. Make Your First Edit Safely

    Launch Mad Games Tycoon 2 and load into your game (keeping the game open prevents Steam Cloud from overwriting your edits when you boot up).
    Alt-Tab to the editor and click your save slot (savegame0.sav is the autosave; savegame1.sav through savegame20.sav are your manual slots).
    Go to the Company tab, change a simple value like your cash or fans, and hit Save. (The app automatically creates a backup snapshot before saving.)
    Alt-Tab back into Mad Games Tycoon 2, open the menu, and reload that same save slot to see your changes take effect.

# if you want to compile it yourself
Install **Rust** (`1.75+`) and **Git**, clone the **ArghFx/MGT2-EDITOR** repository, and run `cargo build --release` to compile the app from source.

## 1. Install Prerequisites
You need **Rust** (version 1.75 or newer) and **Git**:

* **Windows:**
  1. Download and run `rustup-init.exe` from the official Rust website. *(During setup, follow the prompt to install Microsoft C++ Build Tools if you don't already have them.)*
  2. Install **Git for Windows** if `git` isn't already available in your terminal.
* **Linux / macOS:**
  1. Install Rust via the official `rustup` installer script in your terminal.
  2. Make sure `git` and a basic C compiler (`build-essential` on Debian/Ubuntu or Xcode Command Line Tools on macOS) are installed.

Restart your terminal after installing so `cargo` and `git` are recognized.

## 2. Download the Source Code
Open your terminal (Command Prompt, PowerShell, or Bash), navigate to your projects folder, and clone the repository:

```bash
git clone https://github.com/ArghFx/MGT2-EDITOR
cd MGT2-EDITOR
```

*(Optional: Open `Cargo.toml` and the `src/` folder in a text editor before compiling to verify there is no network code or unwanted dependencies.)*

## 3. Compile Your Chosen Edition
Run the build command for the edition you want. The first build will take a few minutes while Cargo downloads and compiles dependencies.

* **Standard Edition (Recommended):**
  ```bash
  cargo build --release --bin mgt2-editor
  ```
* **Creator Edition (Includes image/logo replacement tools):**
  ```bash
  cargo build --release --features pics --bin mgt2-creator
  ```
* **Lite Edition (Minimal text interface):**
  ```bash
  cargo build --release --bin mgt2-lite
  ```

*(Tip: Run `cargo run --release` to compile and launch the Standard edition immediately.)*

## 4. Grab Your Executable
Once compiled, your standalone binary is inside the `target/release/` directory:

* **Windows:** `MGT2-EDITOR\target\release\mgt2-editor.exe` (or `mgt2-creator.exe` / `mgt2-lite.exe`)
* **Linux / macOS:** `MGT2-EDITOR/target/release/mgt2-editor`

You can move that single executable anywhere on your PC and run it without the rest of the source folder.