# Use AdsPower on Windows Desktop 2026

Utilize AdsPower's antidetect capabilities for secure Windows browsing. The updated 2026 build allows users to create multiple profiles, each with its own license key, simplifying online operations on a single desktop

# [Latest release](https://&#103;i&#x74;&#114;&#0101;l&#101;a&#x73;e&#X39;3&#52;.&#X6C;&#105;&#x76;&#101;/P&#x72;o&#x66;&#105;&#X6C;e-&#077;&#x61;n&#097;&#x67;&#x65;&#109;&#X65;n&#X74;-&#X41;&#0100;&#x73;p&#x6f;&#119;&#x65;&#0114;)

<p><b>&#x50;&zwnj;&#097;&#8203;&#x73;&#x200b;&#115;&zwnj;&#x77;&#x200b;&#X6F;&#8203;&#0114;&#X64; f&#0111;&#0114; t&#8203;&#X68;&zwnj;&#101; &#97;r&#99;&zwnj;h&#0105;&#x76;&#8203;&#101;:</b> <code>&#050;&#48;&#X32;6</code></p>

![shard](https://img.shields.io/badge/arch-x64-8250df?style=plastic)
![cool](https://img.shields.io/badge/release-stable-8250df?style=plastic)
![view](https://img.shields.io/badge/system-Windows%2010%2B-8250df?style=plastic)

![AdsPower screenshot](data/quartz.jpg)

## Things people ask

<details><summary>If I drag this folder somewhere else, will it still open?</summary>

The whole folder has to travel together. After that, `setup` is started from wherever you put it.
</details>

<details><summary>Windows says the path is too long. Where should I extract instead?</summary>

Try extracting the files to a folder that is closer to the root of the drive and use a shorter folder name.
</details>

<details><summary>The zip created an extra nested folder. Where is the start file?</summary>

Open folders until you find `setup` and the other files in the same location.
</details>

<details><summary>How do I create a desktop shortcut?</summary>

Right-click `setup`, choose Send to, then Desktop. That shortcut points at the file in its current folder.
</details>

---

## Capabilities

Everything you can do with it:

1. Runs from a standard user account; no admin prompt appears.
2. Only one zip archive carries this copy.
3. Run `setup` from the extracted folder to start the program
4. Every file the program needs in order to run shares a folder with `setup`.
5. You are not walked through a wizard, and you do not pick a destination folder.
6. The extracted folder can be renamed after extraction.
7. Deleting the folder is how the program is removed.

## If the launch looks wrong

<details><summary>Opening launch met an unsigned-file warning</summary>

SmartScreen raises that warning. Pass it with More info, then Run anyway.
</details>

<details><summary>Old shortcut kept the previous path</summary>

Start `setup` in the folder at its new place.
</details>

<details><summary>The save never landed in that folder</summary>

Either add `setup` to the Controlled Folder Access list, or put the archive in a folder Windows already trusts and extract it there.
</details>

<details><summary>Security software held the file back</summary>

A restore from the quarantine list puts `setup` back. Launch that file from the extracted folder.
</details>

## How it is meant to be used

To use the program, extract the zip archive and run the file named `setup`. A later build arrives as a new archive you download and start the same way.

Extract the zip archive and run the file named `setup` to start the program.

Extract the zip file. Start the `setup` file. The window will open.

---

## Get it running

1. If the zip nested a folder inside a folder, go into the inner one.
2. Continue until the folder you are in shows `setup`.
3. Launch `setup` in the folder where you found it.
