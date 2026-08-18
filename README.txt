ffmpeg -i video.mp4 -vf "select=eq(n\,20)" -q:v 3 image.jpg
