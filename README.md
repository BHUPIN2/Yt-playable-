# Swingline

[Play Swingline](https://bhupin2.github.io/Yt-playable-/) · [Download the YouTube Playables ZIP](https://bhupin2.github.io/Yt-playable-/Swingline-YouTube-Playables.zip)

Tap the play area, click, or press Space to cut the rope on a forward swing. Aim for the gold stripe. You have two passes before the rope snaps. Use the pause button or P to pause.

## YouTube Playables

The ZIP contains a single entry point, `index.html`. The game draws its art on a canvas and synthesizes sound effects locally. It loads the [YouTube Playables SDK](https://developers.google.com/youtube/gaming/playables/reference/sdk) before the game scripts.

Within YouTube, the game uses the host's pause, resume, audio and cloud save APIs. It submits the personal best after the corresponding save succeeds. Outside YouTube, the browser keeps progress locally.

For the [Playables Test Suite](https://developers.google.com/youtube/gaming/playables/test_suite), use the [hosted game URL](https://bhupin2.github.io/Yt-playable-/index.html). Check both screen orientations, audio, pause and resume, then reload to verify saved progress.

For submission, upload `Swingline-YouTube-Playables.zip` and choose `index.html` in the [Playables Developer Portal](https://developers.google.com/youtube/gaming/playables/developer_portal). Access requires an onboarded channel. Complete the metadata, artwork, tests and age rating there before requesting review. This repository does not imply YouTube approval.
