# 🎵 Quick Start Guide

## Setup Instructions

### Step 1: Download the Files
You have:
- `index.html` — The main interface (open this in your browser)
- `README.md` — Customization guide

### Step 2: Open in Browser
Simply double-click `index.html` to open it in your web browser.

### Step 3: Add Music
Get an instrumental version of "Matilda" (or any song you prefer):

**Free Sources:**
- YouTube Music (download with https://www.y2mate.com/)
- Spotify (use yt-dlp if available)
- DistroKid, Bandcamp, or SoundCloud

Save as `matilda-instrumental.mp3` in the same folder as `index.html`

### Step 4: Start Customizing!
Edit `index.html` with any text editor (Notepad, VS Code, etc.) and:

1. Replace `[PHOTO]`, `[VOICE NOTE]`, etc. with your content
2. Add your memories, stories, and messages
3. Refresh the browser to see changes

## Quick Customization Checklist

- [ ] Add background music (matilda-instrumental.mp3)
- [ ] Change the center vinyl label quote
- [ ] Change the album name "Choudry's House"
- [ ] Add a personal hidden memory (click center label)
- [ ] Add photos to the gallery
- [ ] Add a voice note with subtitles
- [ ] Write a letter
- [ ] Add memory stories
- [ ] Add Side A & Side B content to sleeve

## Testing

**All Buttons Work?**
- Click 🎞 (Photos)
- Click 🎙 (Voice)
- Click 💌 (Letters)
- Click 🕰 (Memories)
- Click on vinyl sleeve

**Music Works?**
- Click the 🎵 toggle
- Vinyl should spin
- Tonearm should move

**Interactive?**
- Click center vinyl label — should show secret message
- Click vinyl sleeve — should show full album content
- All modals should close with X button or Escape key

## Customization Examples

### Example 1: Change the Quote
Find this in `index.html`:
```html
<div class="label-main">some songs understand you,<br>but some people do too</div>
```

Change to:
```html
<div class="label-main">your quote here<br>second line</div>
```

### Example 2: Add a Photo
Find the Photos Modal and replace:
```html
<div class="gallery-item">[PHOTO 1]</div>
```

With:
```html
<div class="gallery-item">
    <img src="my-photo.jpg" alt="Memory" style="width:100%; height:100%; object-fit:cover;">
</div>
```

### Example 3: Add a Voice Note
Find the Voice Modal and replace:
```html
<source src="" type="audio/mpeg">
```

With:
```html
<source src="my-voice-note.mp3" type="audio/mpeg">
```

And update the subtitle:
```html
<div class="voice-subtitles">
    My voice note transcript here
</div>
```

## Keyboard Shortcuts

- **Spacebar** = Play/Pause
- **Escape** = Close modals

## Need Help?

1. **Browser not opening?** Right-click `index.html` → Open With → Choose your browser
2. **Music not playing?** Make sure `matilda-instrumental.mp3` is in the same folder
3. **Text changes not showing?** Save the HTML file and refresh browser (Ctrl+R or Cmd+R)
4. **Buttons not working?** Check browser console (F12) for errors

## Pro Tips

- **Best Browser:** Chrome or Firefox for best visuals
- **Edit with:** VS Code, Notepad++, or any text editor
- **Preview on Phone:** Share via local network or use a deployment service
- **Backup:** Keep a copy before making major changes

---

**Questions?** Check the `README.md` file for detailed customization options.

Happy memories! 🎵✨
