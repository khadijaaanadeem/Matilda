# Matilda — Memory Box Interface

A hyper-realistic vinyl record player interface that stores interactive memories. Warm, nostalgic, and emotional.

## 🎵 Features

✅ **Spinning Vinyl Record** - Realistic black vinyl with grooves and reflections
✅ **Moving Tonearm** - Silver needle that moves into position like a real record player
✅ **Wooden Turntable Base** - Warm walnut wood with authentic texture and details
✅ **Interactive Memory Buttons** - Photos, Voice Notes, Letters, and Memories
✅ **Vinyl Sleeve** - Leaning album cover with "Choudry's House" branding
✅ **Ambient Details** - Polaroids, cassette tapes, sticky notes, dust particles, lamp glow
✅ **Background Music** - Matilda (instrumental) playing from the record
✅ **Hidden Surprise** - Click the center label to reveal a secret message
✅ **Responsive Design** - Works on desktop, tablet, and mobile

## 🛠️ Customization Guide

### 1. **Add Background Music**

Replace `matilda-instrumental.mp3` with your own audio file:

```html
<audio id="backgroundMusic" loop>
    <source src="YOUR-SONG.mp3" type="audio/mpeg">
</audio>
```

**Supported Formats:** MP3, WAV, OGG

### 2. **Customize the Vinyl Label**

Edit the label text in the vinyl center:

```html
<div class="label-main">
    YOUR QUOTE HERE
</div>
<div class="label-sub">
    YOUR NAME — instrumental
</div>
```

### 3. **Edit Vinyl Sleeve Text**

Change the album name and sides:

```html
<div class="sleeve-title">
    Your Album<br>Name
</div>
<div class="sleeve-sides">
    Side A: Your side A title<br>
    Side B: Your side B title
</div>
```

### 4. **Add Photo Memories**

Replace the photo placeholders in the Photos Modal:

```html
<div class="gallery-item">
    <img src="path/to/your/photo.jpg" alt="Memory 1">
</div>
```

You can add as many photos as you want — they'll auto-grid.

### 5. **Add Voice Notes**

Add your voice recording to the Voice Modal:

```html
<audio class="voice-note-player" controls>
    <source src="YOUR-VOICE-NOTE.mp3" type="audio/mpeg">
</audio>
<div class="voice-subtitles">
    YOUR TRANSCRIPT HERE
</div>
```

### 6. **Add Letters**

Replace the letter placeholder in the Letters Modal:

```html
<div class="letter-content">
    Dear [Name],
    
    Write your heartfelt message here...
    
    With love,
    [Your Name]
</div>
```

The text will appear on lined paper.

### 7. **Add Memory Stories**

Replace the diary entry in the Memories Modal:

```html
<div class="diary-entry">
    <div class="entry-date">March 15, 2026</div>
    Your memory story goes here. It will be styled like a diary entry with emotional formatting.
</div>
```

### 8. **Add Sleeve Content (Side A & B)**

Edit the Choudry's House sleeve modal:

```html
<p><strong>Side A: The memories</strong></p>
<div class="diary-entry">
    Your Side A stories here...
</div>

<p><strong>Side B: The things I never say out loud</strong></p>
<div class="diary-entry">
    Your Side B secrets here...
</div>
```

### 9. **Add Hidden Memory**

Click the center vinyl label to reveal this:

```html
<div class="diary-entry">
    Include something deeply personal here. This is the secret moment.
</div>
```

### 10. **Customize Ambient Elements**

Edit the polaroids and sticky notes scattered on the table:

```html
<div class="polaroid polaroid-1">YOUR TEXT</div>
<div class="sticky-note sticky-note-1">YOUR NOTE</div>
```

## 🎨 Color Customization

All main colors are set in the CSS. Common colors to adjust:

- **Warm Browns (Wood)**: `#5d4037`, `#4a3728`, `#3e2723`
- **Beige Label**: `#e8d7c3`, `#d4c4b0`
- **Text Color**: `#e8d7c3`, `#c8b8a4`
- **Accents**: `#8b6f47`, `#a89968`

To change the color scheme, use Find & Replace in your editor.

## 🔊 Audio Tips

- Use an **instrumental version** for the best experience
- Keep file size under 5MB for faster loading
- MP3 format works best across all browsers
- Voice notes should be clear and high quality

## 📱 Mobile Optimization

The design is fully responsive:
- Desktop: Full 3D perspective and effects
- Tablet: Scaled down with touch-friendly controls
- Mobile: Single column layout, touch-optimized buttons

## ⌨️ Keyboard Shortcuts

- **Spacebar**: Play/Pause music
- **Escape**: Close any modal

## 🎁 Special Features

### Auto-play on Load
Uncomment this line in the JavaScript to start playing music automatically:
```javascript
// isPlaying = true;
// backgroundMusic.play();
```

### Add More Memory Types
To add a new memory type:

1. Create a new button in the controls:
```html
<button class="control-button" id="newBtn">🎯</button>
```

2. Create a new modal:
```html
<div class="modal" id="newModal">
    <!-- Modal content -->
</div>
```

3. Add JavaScript event listeners (follow the existing pattern)

## 🐛 Troubleshooting

**Music not playing?**
- Check file path is correct
- Ensure audio file is in the same directory or use absolute path
- Some browsers require user interaction before audio can play

**Vinyl not spinning?**
- Check browser supports CSS animations
- Try refreshing the page
- Ensure JavaScript is enabled

**Modals not opening?**
- Check browser console for errors (F12 → Console)
- Verify button IDs match modal IDs

## 📄 File Structure

```
Matilda/
├── index.html          (Main file with all code)
├── matilda-instrumental.mp3  (Background music)
├── photos/             (Optional: store your photos here)
├── voice-notes/        (Optional: store voice recordings here)
└── README.md          (This file)
```

## 🚀 Deployment

To share this online:

1. **GitHub Pages** (Free)
   - Create a GitHub repo
   - Upload all files
   - Enable GitHub Pages in settings
   - Share the link

2. **Vercel / Netlify** (Free)
   - Connect your GitHub repo
   - Auto-deploys on push

3. **Self-hosted**
   - Upload to any web server
   - Access via your domain

## 💝 Notes

This interface is designed to be deeply personal and emotional. Take your time customizing it — each addition makes it more meaningful. The best version is one filled with your memories, not ours.

---

**Made with nostalgia and love.** 🎵✨
