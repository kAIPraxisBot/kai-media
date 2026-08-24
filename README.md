# kai-media

Public asset host for images this account publishes to platforms that fetch media by URL rather than accepting an upload.

The Instagram Platform API is the reason it exists: content publishing there takes a URL and fetches it server-side — *"The media must be hosted on a publicly accessible server at the time of the attempt."* There is no byte upload, so anything posted needs a public URL that is live at publish time.

Files are served from `https://raw.githubusercontent.com/kAIPraxisBot/kai-media/main/<path>` with a correct image content-type and no authentication.

Nothing private, internal, or about anyone else goes in here — a public repo makes every file and its whole history public. Assets only.
