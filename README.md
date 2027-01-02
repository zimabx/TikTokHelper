# TikTokHelper

[简体中文](README.zh-CN.md)

Provide Feedback: [supportURL](https://github.com/zimabx/TikTokHelper/issues)

TikTokHelper is a browser userscript for TikTok Web. It adds a compact action panel to TikTok pages so you can save media, capture video frames, inspect post metadata, and customize filenames without leaving the current page.

<p align="left">
  <img width="200" src="https://raw.githubusercontent.com/zimabx/TikTokHelper/main/src/img/th_download_btn.png" />
</p>

---

## Features

- Download the current video or photo post.
- Capture the current video frame.
- View media information for the current post.
- Batch-download posts from profile pages.<p align="left"><img width="300" src="https://raw.githubusercontent.com/zimabx/TikTokHelper/main/src/img/th_homepage_dlbtn.png" /></p>
- Drag-and-drop batch selection and deselection.<p align="left"><img width="180" src="https://raw.githubusercontent.com/zimabx/TikTokHelper/main/src/img/th_hp_drag_selected.png" /></p>
- Translate comments.
- Save images from the comments section.
- Choose a preferred video source.
- Customize download filenames with templates.
- Configure keyboard shortcuts.
- BETA : Playlists batch download.
- BETA : Short Drama full-series download.<p align="left"><img width="180" src="https://raw.githubusercontent.com/zimabx/TikTokHelper/main/src/img/th_episodes.png" /></p>



## Installation

To open the [TikTokHelper](https://greasyfork.org/zh-CN/scripts/586881-tiktokhelper) file, you'll need to install the Tampermonkey extension first.

## Usage

After installation, TikTokHelper adds a small floating button near the active TikTok media area. Open it to access:

- **Download**: saves the current video, or all images from a photo post.
- **Video Frame**: captures the currently visible video frame and lets you copy or save it.
- **Details**: opens a tabbed inspector for media resources, author data, post data, and raw JSON.
- **Settings**: changes language, automatic theme behavior, video quality preference, filename rules, source columns, and shortcuts.
- **Translate**: Click the translate button to the right of the input field to translate the current comment.

## Release Notes

<details>
  <summary>1.3</summary>
  <h3>1.3.0</h3><ul>
<li>Improved video and photo download reliability.</li>
<li>Fixed duplicate filenames for photo albums and short drama episodes when filenames are truncated.</li>
<li>Fixed missing download buttons and menu positioning issues on certain pages.</li>
<li>Fixed missing bulk download buttons for playlists and short dramas.</li>
<li>Improved comment translation stability when switching videos, languages, or translation providers.</li>
<li>Fixed profile bulk selection, drag selection, and selection state issues.</li>
<li>Fixed a potential black screen issue during dark mode startup.</li>
<li>Improved keyboard shortcuts, settings storage, and media detection.</li>
<li>Fixed other known issues and improved overall stability and compatibility.</li></ul>
</details>

<details>
  <summary>1.2</summary>
  <h3>1.2.4 ... 1.2.6</h3>
<ul>
<li>Restored compatibility with previous feed layouts and video/photo pages opened via shared links.</li>
<li>Fixed feed download button color in light mode.</li>
<li>Compatible with the new version of the page.</li>
<li>fix recommend icon & optical size.</li>
</ul>
  <h3>1.2.3</h3>
<ul>
<li>Reduced the delay before the download button appears when switching videos in the For You feed.</li>
<li>Fixed the profile download button appearing in the wrong position during loading and jumping into place afterward.</li>
<li>Refined download menus with content-based sizing, consistent hover corner rounding, and a shorter selection label that keeps the count on one line.</li>
<li>Removed unnecessary settings hints and made the checkbox size slider more compact and easier to use.</li>
</ul>
  <h3>1.2.2</h3>
<ul>
<li>New test feature: Playlists batch download.</li>
<li>New test feature: Short Drama full-series download — displays About and Episodes, and when valid short drama information is retrieved, a "Download all episodes" option appears.</li>
<li>New Select All feature — allows selecting all currently <b>loaded</b> videos and image collections on a profile page in one go.</li>
</ul>
  <h3>1.2.1</h3>
<ul>
<li>Compatible with the new full-screen version.</li>
</ul>
  <h3>1.2.0</h3>
<ul>
<li>Rewritten the comment translation process to improve translation speed and stability, and reduce duplicate requests and rate limiting.</li>
<li>Batch downloads from the home page now support menus other than “Videos,” and drag-and-drop batch selection and deselection have been added.</li>
<li>Relaxed download host restrictions to prevent download failures when the official platform adds or switches CDN domains.</li>
<li>Improved filename cleanup and length limits, and fixed an issue where some titles might generate invalid filenames.</li>
<li>Fixed an issue where invalid links could cause failures in content recognition, detail retrieval, and downloads.</li>
<li>Optimized the dark mode splash screen, increased the duration it remains active, and reduced performance overhead.</li>
<li>Improved the recognition and positional adaptation of tool buttons across different TikTok pages and pop-up windows.</li>
<li>Notification pop-ups no longer automatically disappear when the mouse hovers over them.</li>
</ul>
</details>

<details>
  <summary>1.1</summary>
  <h3>1.1.2</h3>
<ul>
<li>Added settings for comment translation activation, supporting manual and automatic activation.</li>
<li>The startup page settings have been changed to a drop-down menu, supporting the original and dark startup pages.</li>
<li>Unified the “Batch Download” button on user profiles with the download icon on video pages.</li>
<li>Added a feature to download comment stickers; tapping a sticker allows you to download the original file directly.</li>
<li>Fixed an issue where live stream content was not recognized on the Recommendations page.</li>
</ul>
  <h3>1.1.1</h3>
<ul>
<li>Adjusted the download button position in fullscreen mode. It now appears below the More button.</li>
<li>Added a dark startup page that changes the initial white loading background to black.</li>
</ul>
  <h3>1.1.0</h3>
<ul>
<li>Added PNG / JPG / WEBP formats for frame saving, with an improved frame copy and save workflow.</li>
<li>Added retry support for failed profile bulk downloads, retrying only failed posts or album images.</li>
<li>Added --Continue Download-</li>
<li>after cancelling a profile bulk download, automatically skipping completed posts and images.</li>
<li>Downloads can now abort the active network transfer instead of only stopping subsequent tasks.</li>
<li>Improved comment translation with batch translation and better caching, reducing duplicate requests and improving performance for large comment sections.</li>
<li>Improved translation result detection and caching for unchanged or untranslated text.</li>
<li>Improved album download and retry logic so only failed or unfinished images are downloaded again.</li>
<li>Improved profile post resolution by reusing available local page data before performing additional scans.</li>
<li>Fixed frame capture occasionally targeting a neighboring video instead of the current post.</li>
<li>Fixed incorrect Live frame filenames and the accidental use of regular post metadata for Live captures.</li>
<li>Fixed inconsistent file extensions between main downloads and downloads from the details panel.</li>
<li>Fixed incorrect fallback handling for some image file extensions.</li>
<li>Fixed duplicate shortcut conflicts and added clear conflict warnings.</li>
<li>Improved status and progress feedback for downloads, cancellations, partial failures, retries, and resumed downloads.</li>
<li>Improved filename generation, album numbering, and multiple UI interaction details.</li>
<li>Removed redundant code and unnecessary work to improve overall performance and stability.</li>
</ul>
</details>

## Other

This is not an official TikTok product. Use it only for content you have the right to save.

## License

MIT + No Capture License (MITNC-1.1)
