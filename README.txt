HANNI AST PERSONAL WEBSITE
==========================

WHAT'S INCLUDED
- 9 linked HTML pages
- Shared CSS in css/style.css
- Shared JavaScript in js/script.js
- Empty media folders for images, videos and audio
- Placeholder text and media labels to replace

HOW TO OPEN
1. Extract the ZIP file.
2. Open the Hanni-Ast-Website folder.
3. Double-click index.html to open the homepage in your browser.
4. Use the navigation menu to visit the other pages.

HOW TO ADD PHOTOS
1. Put your image file inside media/images/.
2. Replace the placeholder block in the relevant HTML page with:
   <img src="media/images/your-photo.jpg" alt="Description of the photo">
3. For the gallery, use an image tag with data-lightbox:
   <img src="media/images/gallery-1.jpg" alt="Memory" data-lightbox>

HOW TO ADD VIDEO
Place an MP4 video in media/videos/ and update the source in gallery.html:
<source src="media/videos/your-video.mp4" type="video/mp4">

HOW TO ADD AUDIO
Place an MP3 in media/audio/ and update the source in songs.html:
<source src="media/audio/your-song.mp3" type="audio/mpeg">

NOTES
- The site uses Google Fonts if internet is available; fallback fonts are included.
- Use your own photos/audio/video, and make sure you have permission to publish them.
- Placeholder text is marked with square brackets [like this].
