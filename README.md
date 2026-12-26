<div align="center">
  <img src="https://cdn.techypad.in/images/logo.png" alt="TechyPad Logo" width="200"/>
</div>

# 🎨 TechyPad Icon SDK & Repository

Welcome to the official **TechyPad Icon SDK** repository! This is the central hub where the community shares their custom designs to completely customize the TechyPad experience, and where creators can learn how to build their own packs.

---

## 📥 How to Install an Icon Pack
1. Browse the icon packs in this repository or on the community forums.
2. Download the `.techypadiconpack` file you want.
3. Open the TechyPad Desktop App.
4. Double-click the downloaded `.techypadiconpack` file (or drag and drop it into the app).
5. The app will automatically verify its security with our servers and install it!

---

## Icon packs (source preview)

These commands require the local CLI preview. The published 0.1.0 CLI only
supports plugins. From a checkout of the [Plugin SDK](https://github.com/techypad/TechyPad-Plugins-SDK) containing [the icon CLI](https://github.com/techypad/TechyPad-Plugins-SDK/pull/2), use Node.js 24 and run
`npm ci --ignore-scripts` in the directory containing the CLI package.json.

~~~sh
node cli/techypad.mjs icon create midnight --yes --author "Studio" --id com.example.midnight
node cli/techypad.mjs icon validate midnight
node cli/techypad.mjs icon preview midnight
node cli/techypad.mjs icon optimize midnight
node cli/techypad.mjs icon pack midnight
node cli/techypad.mjs icon pack midnight --zip
~~~

Run `node cli/techypad.mjs icon create` for prompts. Choose a permanent ID
you own. The example has two white outline icons. Replace the files in
`icons/` with 1-200 PNG, JPEG or simple SVG images. Use unique lowercase
stems starting with a letter, followed by letters, digits, - or _ (64 characters
total). Avoid reserved Windows names. Maximum 4 MiB and 16 megapixels per
image. SVG is limited to 256 KiB of simple ASCII geometry without scripts,
references, styles or transforms.

Set `background` to `black` or `transparent` in manifest.json. Name state
pairs using the converted filenames, for example
`"states": {"sound": ["mute.png", "unmute.png"]}`. For static icons use
`"states": {}`. Pairs describe two images. Existing apps may require manual
assignment of each state.

- Preview renders the first nine icons in filename order as approximate
  desktop and device sheets in `previews/`.
- Optimize centers images on 256 x 256 PNG canvases in `optimized/`.
- Pack converts directly from source and writes an unsigned
  `.techypadiconpack` archive up to 15 MiB with its SHA-256 printed separately.
  Use --zip for marketplace submission. Both formats contain the same manifest and optimized icons. Each version component has at most six digits.

Source files stay intact. Move existing output folders before regenerating.
Increment the manifest version before packing a changed release. No account,
upload, signing key or connected device is required.

## 🛠️ How to Create Your Own Icon Pack (SDK)

Icon packs allow you to completely customize the look of your TechyPad! By creating a custom icon pack, you can assign your own artwork to keys in the editor.

Icon packs are designed to be extremely easy to create and share—**no coding or compiling required!**

### Step 1: Create the Folder
Create a new folder somewhere on your computer (e.g., `my_awesome_icons`). 

### Step 2: The `manifest.json` File
Inside that folder, create a file named `manifest.json`. This tells TechyPad about your pack. Use this template:

```json
{
  "id": "com.yourname.awesome-icons",
  "name": "My Awesome Icons",
  "version": "1.0.0",
  "author": "Your Name",
  "background": "transparent",
  "states": {}
}
```
> [!IMPORTANT]
> Make sure the `id` is unique so it doesn't conflict with other icon packs!

### Step 3: Add Your Images
Create an `icons/` folder next to your `manifest.json`. Place all your `.png`, `.jpg`, or `.svg` files in this folder. 
When a user installs your pack, these icons will show up in the TechyPad Icon Library, allowing them to map your custom graphics to any button action!

> [!TIP]
> **Resolution:** We recommend using `144x144` pixel square images for the best clarity on the physical device.

---

## 📦 Packaging and Local Testing

Because Icon Packs are meant to be easily shared by creators everywhere, they are not compiled into DLLs. They are simply `.zip` files!

Run these commands from the CLI preview repository with your project in my_awesome_icons.

~~~sh
node cli/techypad.mjs icon validate my_awesome_icons
node cli/techypad.mjs icon preview my_awesome_icons
node cli/techypad.mjs icon pack my_awesome_icons --zip
~~~

Check the desktop and device previews. Upload the generated ZIP, which contains manifest.json and the optimized icons at the archive root. Do not zip the source folder.

---

## 🚀 How to Submit Your Icon Pack

We love community creations! You cannot share your raw `.zip` file directly with users because standard TechyPad apps will reject them for security reasons. Instead, submit it to us!

Once you are happy with your icon pack and have tested it locally:
1. Go to **[submit.techypad.in](https://submit.techypad.in)** in your web browser.
2. Fill out the submission form with your name and pack details.
3. Upload the ZIP generated with `icon pack --zip`.
4. Our admin team will review your pack. If it meets our quality and security guidelines, we will cryptographically verify it, package it into a secure `.techypadiconpack` file, and publish it on our **[Marketplace](https://marketplace.techypad.in)**!

### 📜 Rules for Submission
- **No NSFW Content:** Keep it clean and family-friendly.
- **Copyright:** Do not steal icons from other artists without permission.
- **File Size:** Keep the generated archive at or below 15 MiB.
## 🧩 Complete the Experience

The Icon SDK works alongside the rest of the TechyPad developer ecosystem.

### 🔌 TechyPad Plugins SDK
Build plugins for TechyPad using the official SDK, APIs, examples, and documentation.

➡️ https://github.com/techypad/TechyPad-Plugins-SDK

---

### 🛠️ TechyPad Setup
Need to install TechyPad or prepare your development environment? Start here.

➡️ https://github.com/techypad/techy-pad-setup

---

✨ Great plugins deserve great icons. Use this SDK to keep every plugin looking clean, consistent, and unmistakably TechyPad.
