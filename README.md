# DOND-Wii-2
![Static Badge](https://img.shields.io/badge/coded_via-lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
---------------------------
crappy deal or no deal platformer (featuring howie mandel) for the wii 2!
By https://github.com/sofiathedoe
and https://github.com/Yumotoki


## How to Install & Run

> **Important:** The `wiilove` folder **must** be placed on the root of your SD card (or Dolphin's virtual SD card). Launching the `.dol` without the `wiilove` asset folder on `sd:/` will cause a black screen or freeze.

---

### Option 1: Real Wii / vWii (Homebrew Channel)

1. Download the latest release `.zip` and extract it.
2. Copy the **`wiilove`** folder to the **root** of your SD card (`sd:/wiilove/`).
3. Create the folder `sd:/apps/wiilove/` on your SD card, copy `wiilove-alpha3.dol` inside it, and rename it to **`boot.dol`** (`sd:/apps/wiilove/boot.dol`).
4. Insert the SD card into your Wii, open **The Homebrew Channel**, and launch **wiilove**.

---

### Option 2: Dolphin Emulator (PC / Mac / Linux)

#### 1. Enable the Virtual SD Card
1. Open **Dolphin** and go to **Config** (or **Settings** on macOS) **→ Wii**.
2. Check **Insert SD Card** (and **Allow Writes to SD Card**).
3. *(Recommended)* Under **SD Card Settings**, enable **Automatically Sync with Folder** and select a folder on your computer—or mount Dolphin's `WiiSD.raw` / `sd.raw` image manually.

#### 2. Add the Game Files
1. Copy the **`wiilove`** folder to the **root** of your virtual SD card (`sd:/wiilove/`).
2. *(Optional, if launching via Homebrew Channel)* Place the `.dol` at `sd:/apps/wiilove/boot.dol`.

#### 3. Launch the Game
* **Direct Launch:** In Dolphin, click **File → Open…** and select `wiilove-alpha3.dol` (make sure the virtual SD card is not currently mounted by your OS).
* **Via Homebrew Channel:** Open **The Homebrew Channel** (or **Open Homebrew Channel**) in Dolphin and select **wiilove**.

