# Information
´taskmgr_lock_background.bmp´ is the system image file used by PocketBook e-readers to display a custom sleep/lock screen (standing in for the default "Zzz" overlay).
To replace the default sleep screen on a PocketBook device, place this file in a specific hidden system directory using exact formatting rules.

# File Location & Naming
1. **Directory path.** Create or navigate to /system/resources/Line/ on the e-reader's internal storage (you will need to enable "show hidden/system files" on your computer to see the system folder).
2. **Portrait file.** Name the standard vertical file taskmgr_lock_background.bmp.
3. **Landscape file.** If you read in landscape mode, include a rotated version named taskmgr_lock_background_landscape.bmp.

# Technical Requirements
- **Format.** Must be an uncompressed BMP file.
- **Resolution.** Match the exact pixel dimensions of your specific PocketBook model's screen.
- **Transparency.** PocketBook firmware treats the exact hex color #808040 (an olive/khaki tone) as transparent. Any area filled with this color will let the underlying page or screen show through, while solid black, white, or grayscale pixels will draw over it.
- **Caching behavior.** The firmware reads this file once upon the first lock after booting up and caches it in RAM. If you overwrite the image, you must reboot the PocketBook to see the new sleep screen.

# Sizes
- 5,84” is for PocketBook Q (788 x 1576)
- 6" is for PocketBook Verse Pro and Verda family (1072 x 1448)
- 7,8" is for PocketBook InkPad family (1404 x 1872)

# Extra Notes
- I use Pixelmator.app to create the jpeg file.
- Then convert it to bmp in XnConvert.app or GraphicConverte.app (the bmp file created by Pixelmator doesn't work on my PocketBooks).
