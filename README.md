# Awesome-WebAssembly-Applications

**A Curated List of Awesome WebAssembly Applications**

Welcome PR if you find some Awsome WebAssembly Applications 🤣

## Inside the browser

### Media

- [ToolBuddy Image Compressor](https://www.toolbuddy.io/image-compressor) — Compresses JPEG, PNG and WebP images in the browser, with JPEG and PNG encoded by Rust code compiled to WebAssembly (mozjpeg-rs, imagequant and multi-threaded oxipng). It can also search for the highest quality that fits a target file size such as 100 KB, and handles batches.

- [FreeCrow](https://freecrow.com/en/) — An [open-source](https://github.com/freecrow-project/freecrow-tools) set of free audio and video tools that run entirely in the browser: Whisper transcription and subtitle generation (transformers.js/ONNX on WebAssembly), plus an audio cutter, audio converter, video compressor and video to MP3 built on FFmpeg.wasm. Files never leave the device; no account.

- [AIAC (SoundCraft DAW & Local Audio Suite)](https://aiac.app/soundcraft/) — Free browser-based audio studio featuring a pure Rust WebAssembly multitrack DAW (25+ DSP effects, MIDI piano roll, WAV/FLAC bounce), offline WebGPU/WASM Whisper transcription, ITU-R BS.1770-4 LUFS loudness meter, FFT Fake-FLAC spectral checker, and local ONNX stem separation. Files stay on device; no account required.

- [SoundBench](https://soundbench.net/) — Free browser-based audio toolkit: convert, trim and edit audio with FFmpeg.wasm and LAME, spot fake lossless files with an FFT spectrum analyzer, and split vocals and instruments with Meta's HTDemucs on ONNX Runtime Web (WebGPU or Wasm). Files never leave the device; no account.

- [AVIF Crate](https://avifcrate.com/) — Converts AVIF images to JPG locally in the browser using the libavif WebAssembly decoder, with batch export and quality controls.

- [Pixkiln](https://pixkiln.vercel.app) — Private batch image converter: HEIC (libheif compiled to WebAssembly), WebP and AVIF to JPG, PNG or PDF, entirely in the browser with folder drop and zip export; files are never uploaded.

- [Drop & Clean](https://dropcleandone.com) — 100% in-browser private media suite: 48kHz neural audio denoise, video remux, and vector PDF redaction via WebAssembly (SIMD) and WebGPU. Zero server uploads.

- [Collage Studio](https://collage-studio.app) — Free photo collage generator that uses WebAssembly to run a genetic algorithm, rapidly evolving thousands of layout variations to create seamless, gap-free collages without cropping your images.

- [Darkly](https://demo.darkly.art) — An [open-source](https://github.com/darkly-art/darkly), WebGPU-powered photo editor and paint program for digital artists, written in Rust + WebAssembly.

- [BrushCue](https://www.brushcue.com) — Free browser-based photo editor and 600+ image tools, powered by a Rust graph engine compiled to WebAssembly and rendered with wgpu (WebGPU, with WebGL2 support). Standard tools process images locally; no login or watermarks.

- [LogiSheets](https://www.logisheets.com/) — An [open-source](https://github.com/logisky/LogiSheets), canvas-powered online spreadsheet application.

- [Remove Audio](https://remove-audio.com) — Strip audio from video files in the browser using WebAssembly and FFmpeg.wasm. No uploads, no account. Batch up to 20 files.

- [Free Video to MP3](https://free-video-to-mp3.web-free.site/?ref=github) — Extract an MP3 from a local video in the browser using FFmpeg.wasm. Choose bitrate; the file is not uploaded. No account.

- [SlingSite](https://slingsite.github.io) — Browser-based image and video compressor using FFmpeg.wasm: converts images to JPG/WebP/AVIF and video to VP9/HEVC/H.264, resized per device. No uploads. Free unlimited use.

- [Zippic](https://zippic.app) — Free in-browser image compressor/converter (JPG/PNG/WebP/AVIF etc.) using WebAssembly codecs; files never leave the browser.
- [PitchShiftLab](https://pitchshiftlab.com/) — Free browser-local audio pitch (±12 semitones, -31.77 ct A432 Hz) and pitch-locked BPM (0.50×–2.00×) studio built on Signalsmith Stretch (MIT) WebAssembly AudioWorklet with Vocal Formant Protection, waveform drag-to-loop, and Dedicated Worker 16-bit WAV / 192 kbps MP3 export. Zero server uploads; no account required.

- [Free Background Remover](https://free-background-remover.web-free.site/?ref=awesome-wasm-applications) — Remove photo backgrounds in the browser with BiRefNet via ONNX Runtime Web; images stay on your device. No sign-up.

- [IconKing](https://iconking.net) — Free browser-based Lottie animation tool. Preview .json/.lottie files, edit colors across all layers, and convert between Lottie JSON ↔ dotLottie formats. 100% client-side via WebAssembly — files never leave the browser.

- [Tonalux](https://tonalux.org/) — Browser-based audio production platform featuring a WebAssembly-powered media converter (FFmpeg.wasm), spectrum analyzer and plugin comparer. All processing happens locally in the browser.

- [FreeBookConvert](https://freebookconvert.com) — An [open-source](https://github.com/andrewnakas/freebookconvert) set of in-browser converters for EPUB, PDF, HEIC and images, plus audiobook tools: MP3 ⇄ M4B with chapters via FFmpeg.wasm and ebook-to-audiobook narration with Kokoro-82M. Files never leave the browser.

- [Rawnd](https://rawnd.app) — Camera RAW photo editor in the browser: a Rust decoder compiled to WebAssembly and a WebGL2 pipeline cull and develop RAW files locally, with no upload.

- [Unbake](https://fredbourouliou.github.io/unbake/) — An [open-source](https://github.com/FredBourouliou/unbake) tool that turns a flat motion-graphics GIF back into editable shapes, motion paths and self-drawing strokes, then exports Lottie or animated SVG. Python, OpenCV and SciPy run in the browser through Pyodide (WebAssembly); nothing is uploaded.

- [MillFile](https://millfile.com) — Browser-based converter for two file jobs: rebuilding a PDF to an exact target size (100 KB to 20 MB — the numbers upload forms actually check) while keeping the text layer selectable rather than rasterising it, and converting CR2, CR3, NEF, ARW, ORF, RAF, RW2 and DNG to full-resolution JPG via LibRaw compiled to WebAssembly. No uploads, no account, MIT open source.

- [BatchSet](https://batchset.com/tools/heic-to-jpg) — Batch image converter, compressor and resizer that runs in the browser. iPhone HEIC photos are decoded with libheif compiled to WebAssembly, so files stay on the device. Free tools need no account.

- [HeicJet](https://heicjet.com/heic-to-jpg/) — Converts HEIC photos to JPG in a Web Worker using libheif compiled to WebAssembly. Processes up to 20 photos per batch locally in the browser.

- [Offline GIF Editor](https://offlinegifeditor.com/) — Zero-upload browser GIF studio powered by `gifsicle-wasm` (WebAssembly) for one-click Discord 256 KB / Slack 128 KiB compression, background removal, cropping, merging, and WebCodecs MP4/APNG export (plus [open-source GIF89a alpha toolkit](https://github.com/soler-yang/gif89a-alpha-budget-kit)).

- [FormatBay](https://formatbay.com) — Free browser-based file tools: HEIC to JPG with libheif (WebAssembly), MP3 export with LAME (WebAssembly), portrait background removal with MODNet on ONNX Runtime Web, plus video compression and trimming with WebCodecs and PDF merge, split, sign and PDF to Word with pdf.js and pdf-lib. Files never leave the device; no account.

- [Audio Forge Pro](https://audioforgepro.com) — Free browser-based audio editing suite running locally via ONNX Runtime Web (WebAssembly SIMD / WebGPU), Web Audio API, and WebCodecs: Silero VAD silence removal, voice-over auto-ducking, vocal and music stem separation, ITU-R BS.1770-4 LUFS normalization, audio-to-video waveform export, key/BPM detection, format conversion (WAV/M4A to MP3), and 8 audio effects. Files stay on the device; no account required.

- [Keynou](https://keynou.com) — Free browser-based media and file toolkit: video conversion/compression, audio conversion, PDF compression and image tools running on FFmpeg.wasm and client-side libraries. Files are processed entirely in the browser; no sign-up, no watermarks.

- [EmoteSize](https://emotesize.com/) — Free in-browser Rust/WebAssembly image, GIF, APNG, Lottie, and PDF tools with zero server uploads.

- [NeverUpload](https://neverupload.ai/tools) — Free browser tools that convert and trim video and audio, transcribe speech, redact PDFs and remove photo metadata. MP3, AAC and FLAC encoding uses Mediabunny's WebAssembly encoders, and speech recognition runs on ONNX Runtime Web. Files are processed on the device and are not uploaded. One file at a time works without an account; batches need a free sign-in.

- [Photoshop](https://web.dev/ps-on-the-web/) — Photoshop's journey to the web

- [Figma](https://www.figma.com/blog/webassembly-cut-figmas-load-time-by-3x/) — WebAssembly cut Figma's load time by 3x

- [Photon](https://silvia-odwyer.github.io/photon/) — Image Processing in WebAssembly

- [Squoosh](https://developers.google.com/web/updates/2019/02/hotpath-with-wasm) — Replacing a hot path in your app's JavaScript with WebAssembly

- [SammaPix](https://www.sammapix.com) — 51 browser-based image, PDF and video tools using WASM: libarchive (RAR/7z/tar.gz), libraw (CR2/NEF/ARW/DNG), JPEG XL encoding, and RMBG-1.4 background removal via ONNX Runtime Web

- [IDPhotoSnap](https://idphotosnap.com) — Browser-only passport and visa photo maker using WebAssembly. Background segmentation via BRIA RMBG-1.4 (ONNX), face landmark detection via face-api.js, geometric cropping via Canvas API. 100 countries, 248 document formats validated against 15+ official government sources (US State Dept, UK HMPO, Bundesdruckerei, Indian PSK, Chinese MFA COVA, etc.). Photo never leaves the device, verifiable in DevTools Network tab. Companion open dataset at github.com/whitetirocket/passport-photo-specs.

- [Discourse](https://blog.discourse.org/2021/07/faster-user-uploads-on-discourse-with-rust-webassembly-and-mozjpeg/) — Faster (and smaller) uploads in Discourse with Rust, WebAssembly and MozJPEG

- [Zoom](https://www.infoq.com/news/2020/08/zoom-web-chrome-apis/) — Zoom on Web: WebAssembly SIMD, WebTransport, and WebCodecs

- [Agora](https://www.agora.io/cn/community/blog-121-category-21976) — 如何通过 WebAssembly 在 Web 进行实时视频人像分割

- [Google Meet](https://ai.googleblog.com/2020/10/background-features-in-google-meet.html) — Background Features in Google Meet, Powered by Web ML

- [FFmpeg.wasm](https://blog.scottlogic.com/2020/11/23/ffmpeg-webassembly.html) — In-browser transcoding of video files with FFmpeg and WebAssembly

- [BBC iPlayer](https://medium.com/bbc-design-engineering/building-a-webassembly-runtime-for-bbc-iplayer-and-enhanced-audience-experiences-7087455808ef) — Building a WebAssembly Runtime for BBC iPlayer

- [WXInlinePlayer](https://github.com/ErosZy/md/blob/master/%E9%AB%98%E6%80%A7%E8%83%BDWASM%E6%92%AD%E6%94%BE%E5%99%A8%E5%AE%9E%E7%8E%B0/%E9%AB%98%E6%80%A7%E8%83%BDWASM%E6%92%AD%E6%94%BE%E5%99%A8%E5%AE%9E%E7%8E%B0.md) — 高性能 WASM 播放器实现

- [ogv.js](https://github.com/brion/ogv.js/) — JavaScript media player using Ogg/Vorbis/Theora/Opus/WebM libs compiled with Emscripten

- [Clipchamp](https://clipchamp.com/en/blog/clipchamp-pwa-case-study/) — Clipchamp's video editor PWA installs see a 97% monthly growth

- [Practical Web Tools — Video Editor & Audio Workstation](https://practicalwebtools.com/studio) — free browser creative suite; video editing via ffmpeg.wasm, multitrack audio via AudioWorklet, all client-side

- [Picovoice](https://picovoice.ai/blog/offline-voice-ai-in-a-web-browser/) — Offline Voice AI in a Web Browser

- [Mastershot](https://mastershot.app/) — A web-based video editor, based on the WebAssembly version of FFmpeg

- [淘宝直播](https://mp.weixin.qq.com/s/RDpp2Opjh3LAxYczeHac5g) — 从 Chrome 源码 video 实现到 Web H265 Player

- [淘宝直播](https://fed.taobao.org/blog/2019/03/19/web-player-h265/) — Web端H.265播放器研发解密

- [爱奇艺直播](https://mp.weixin.qq.com/s/LRGNOuFwHXALs_lhPyN3Zw) — WebAssembly 优化之路

- [花椒直播](https://zhuanlan.zhihu.com/p/73772711) — 花椒前端基于WebAssembly 的 H.265 播放器研发

- [NOW 直播](https://developer.aliyun.com/article/747663) — 基于 WebAssembly的 H.265 播放器
 
- [腾讯 IMWeb](https://mp.weixin.qq.com/s/HJpexn0pRWtucmkgLTGdPQ) — 使用 FFmpeg 与 WebAssembly 实现纯前端视频截帧
 
- [腾讯 IMWeb](https://mp.weixin.qq.com/s/qePFM0IA3h3Sx_Zb1LBV8Q) — 看前端如何通过 WebAssembly 实现播放器预览能力

- [Convert.rocks](https://www.convert.rocks) — Free browser-based file converter: HEIC to JPG, WebP to PNG and more. Uses libheif compiled to WebAssembly via heic-to; all conversions run client-side, no server uploads.

- [StayPut](https://stayput.dev) — Open-source image, PDF and video toolkit built on WebAssembly (libheif, libjxl, libavif, pdf.js, ONNX Runtime Web, MediaPipe): HEIC conversion, compression, EXIF/GPS removal, face blur, PDF merge/split/sign. Runs client-side; no uploads, no accounts.

- [iLoveAudioVideo](https://iloveaudiovideo.com) — Free browser-based audio and video tools built on WebAssembly (FFmpeg compiled to Wasm; Whisper speech recognition on ONNX Runtime Web): transcription, subtitles, compress, convert, trim and merge. Everything runs on the device; files are never uploaded.

- [NativeConvert](https://nativeconvert.com) — Free browser-based file converter and toolbox built on WebAssembly (FFmpeg.wasm, pdf.js, Tesseract, Whisper on ONNX Runtime Web, jSquash AVIF/WebP): 160+ image, audio and video format pairs plus PDF, image and video tools. Everything runs on the device; files are never uploaded.

- [ClipLint](https://cliplint.com) — Free pre-post checker for short-form video. Reads a clip's length, aspect ratio, resolution and file size in the browser, compares them with TikTok, Reels, Shorts, Facebook and X limits, and fixes problems with ffmpeg.wasm. Caption (Tesseract) and face (MediaPipe) detection also run on the device. Files are not uploaded; no account.

- [Pic2Vector](https://pic2vector.com/) — Free browser-based PNG/JPG/WebP to SVG converter. Raster images are traced into color-layered SVG by vtracer (Rust) compiled to WebAssembly, running in a Web Worker; images never leave the device, no account, no watermark.

- [ClipFit](https://compressmyclip.com) — Browser-based Discord video compressor built on FFmpeg.wasm: it derives the video bitrate from the clip's length and the account's upload ceiling, then reports the real output size. Files never leave the browser.

- [CreoArt Photo & PSD Editor](https://creoart.app/photo-editor) — Free, ad-free browser-local WebGPU/WASM PSD & layer editor with zero file uploads and optional AI handoff.

- [Unraster](https://unraster.app/) — Free browser-based image vectorizer. A Rust engine compiled to WebAssembly traces PNG, JPEG and WebP images into SVG, PDF, EPS or DXF in a Web Worker. Images never leave the device; MIT open source ([GitHub](https://github.com/Jeramai/unraster)).

- [KBLimit](https://kblimit.com/) — Free browser-local image compressor, converter (HEIC via locally bundled `libheif-js` WebAssembly, JPG, PNG, WebP, PDF), and binary EXIF metadata scrubber targeting exact KB limits using straight-RGBA `UPNG.js` Web Workers. Files never leave the device; no account, no analytics.

- [Image to SVG](https://nuncaeslupus.github.io/image-to-svg/) — An [open-source](https://github.com/nuncaeslupus/image-to-svg) raster-to-vector converter: VTracer (Rust) compiled to WebAssembly traces PNG, JPEG, WebP, GIF, BMP and AVIF into SVG in a Web Worker, with crop and rotate, color count, smoothness and detail controls. Installable as an offline PWA; images are never uploaded, no account.

- [clipyouredit](https://clipyouredit.com) — Browser video editor built on FFmpeg.wasm: trims, crops, rotates, loops and converts clips locally, with straight cuts done as lossless stream copies and a loop finder that searches for the frame matching the in point. No upload by default, no account.

- [mp4mini](https://mp4mini.com) — Free browser-local MP4 video compressor and toolbox built on WebCodecs and FFmpeg.wasm (with WebAssembly AAC/MP3 audio encoders via Mediabunny): compresses videos to exact MB targets (8, 10, 20, 25 or 50 MB for Discord, GitHub and Gmail), trims, merges, resizes, converts GIF/M4V to MP4 and extracts subtitles. Files never leave the browser; no sign-up, no watermark.
- [Clipalio](https://clipalio.com/en/editor/) — Free video editor and single-purpose video tools in the browser: WebCodecs for editing and export, ffmpeg.wasm as a fallback, Whisper subtitles and background removal on ONNX Runtime Web, RNNoise WASM for noise removal. Files stay on the device; no account, no watermark.

- [Fileswich](https://fileswich.com/) — Free browser-based file toolkit with 119 PDF, image, document, audio and video tools. Office-to-PDF conversion runs LibreOffice compiled to WebAssembly, OCR uses Tesseract (WebAssembly), and MP3 encoding uses a WebAssembly encoder. Files never leave the device; no account.

- [FotoApta](https://fotoapta.com/en/) — Free document-photo framing, cropping, and 4-by-6 or A4 print layouts. Its MediaPipe WebAssembly runtime runs face landmarks and segmentation on the device without uploading document photos.

- [YToolkit](https://ytoolkit.app) — Free set of 114 browser tools for video, audio, image and YouTube creators: compress, trim, merge, resize and convert video, normalize and denoise audio, and transcribe with Whisper. Media tools run locally with WebAssembly and WebCodecs, so files are not uploaded; no signup, no watermark. Available in 11 languages. Closed source.

- [VideoTranslator.org Media & Subtitle Tools](https://videotranslator.org/tools) — Free browser-local video/audio converter and audio extractor powered by FFmpeg.wasm, paired with client-side subtitle format converters (SRT, VTT, ASS, SSA, SMI, LRC, TXT, JSON, PDF, CSV, DOCX). All `/tools` format conversions run locally in the browser with no file upload and no account required (separate cloud AI subtitle translation and dubbing are optional on the main app).

- [Kadben audio tools](https://kadben.com/tools/mp3-cutter/) — Browser tools to cut, merge and compress MP3 files and convert WAV, FLAC, M4A, OGG and MP4 to MP3. MP3 encoding uses LAME compiled to WebAssembly, so files are processed in the browser and are not uploaded to a server. No sign-up.

- [LocalFileKit](https://www.getlocalfilekit.com/) — Free file tools that run in the browser with nothing uploaded. The audio and video tools (compress video, video to GIF, extract audio, convert to MP3) run on FFmpeg.wasm; it also compresses, resizes and converts images (JPG, PNG, WebP, AVIF, SVG, GIF, BMP) and merges, splits and rotates PDFs. No account.

- [MultimediaConverters](https://multimediaconverters.com/) — Free private file converters for video, audio, GIFs, images and PDFs that run on your device. Audio, video and GIF tools use FFmpeg WebAssembly (@ffmpeg/ffmpeg); PDF tools use pdf-lib and PDF.js. Selected files are processed on the device and are not sent to a conversion server. No account.

- [Audio Visualizer Online](https://audiovisualizeronline.com/) — Free browser-based 3D audio visualizer and local Whisper speech-to-text transcriber powered by Web Audio API, WebGL2 shaders, WebCodecs, and ONNX Runtime WebAssembly for zero-upload MP4, RGBA Alpha MOV, GIF, and SRT/VTT/LRC export; no sign-up, no watermarks.

- [Cutjoy](https://devx-rgb-cmd.github.io/cutjoy/) — An [open-source](https://github.com/Devx-rgb-cmd/cutjoy) editor for videos of one person talking. It cuts pauses, filler words and repeated lines, crops to vertical and adds captions. Whisper runs on ONNX Runtime Web (WebAssembly), and WebCodecs reads and writes the video. English only. Files are not uploaded; no account.

- [GustKit](https://gustkit.com/) — Free file tools for the browser. Transcription runs Whisper on ONNX Runtime Web, with WebGPU or WebAssembly, and the audio and video tools cut, join and convert with FFmpeg.wasm. Audio and video files are not uploaded; no account. Closed source.

- [FreeAIClipping](https://freeaiclipping.net/tools/video-compressor) — Free browser-local video toolkit built on WebCodecs and WebAssembly encoders: compress videos to exact MB targets (10/25/50 MB for Discord and email), clip long videos into 9:16 Shorts with 4-corner facecam split, remove silence, extract PNG/JPG frames, and burn SRT/VTT subtitles, backed by [open-source benchmarks](https://github.com/cherryyan1987/browser-video-local-benchmark). Files never leave the browser; no sign-up, no watermark.

- [TinyGIF](https://tinygif.app) — Free browser-local GIF compressor, emote resizer, and converter powered by WebAssembly (`gifsicle` and `ffmpeg.wasm`). Supports one-click size targets (128 KB, 256 KB, 512 KB, 1 MB, 10 MB) for Discord, Twitch, Kick, Slack, and Steam, plus Video/WebP/APNG to GIF and GIF to MP4. All processing runs on-device with no file uploads and no sign-up.

- [CleanVideoSound](https://cleanvideosound.com/) — Mute a video, extract a WAV, replace a soundtrack or find quiet sections locally with FFmpeg.wasm and the Web Audio API. Compatible video streams are copied without re-encoding. Full-length speech separation sends the extracted audio online.

- [Jamlo](https://jamlo.app/studio/) — Browser-local music practice workstation built on a C++17 WebAssembly AudioWorklet (`Signalsmith Stretch` 0.25x-2.00x pitch-locked slowdown, +/-12 semitone and 432 Hz tuning, chord/BPM analysis, smart metronome, 3-band EQ) and `onnxruntime-web` (WASM SIMD / WebGPU) for 100% on-device 4-stem and 6-stem separation (vocals, guitar, piano, bass, drums, other) plus guitar and bass TAB transcription, backed by [reproducible CC BY 4.0 benchmarks](https://github.com/JackieJLZW/jamlo-research). Files never leave the device; no login required.

- [Calco](https://leofdezzz.github.io/calco/) — [Open-source](https://github.com/leofdezzz/calco) browser app that traces a song's guitar sound using Demucs, WebAssembly/WebGPU and NAM captures, processing audio locally.

- [frameyeet](https://frameyeet.com) — Free browser video editor that turns long gameplay recordings and travel vlogs into 9:16 shorts. Auto captions run on the device with WebAssembly and WebGPU, and the video is never uploaded.

- [BatchBG](https://batchbg.com/) — Free bulk background remover that runs a segmentation model locally in the browser with WebAssembly, processes a whole folder of images in one queue and exports a ZIP; images are not uploaded.

- [ExactGIF](https://exactgif.com/) — Uses a Rust encoder compiled to WebAssembly to convert video clips to GIFs in the browser. It optimizes unlocked settings to meet a byte limit while preserving user-selected constraints such as width or frame rate.

### Visualization

- [Google Earth](https://blog.chromium.org/2019/06/webassembly-brings-google-earth-to-more.html) — Chromium Blog: WebAssembly brings Google Earth to more ...

- [Webamp](https://jordaneldredge.com/blog/speeding-up-winamps-music-visualizer-with-webassembly/) — Speeding Up Webamp’s Music Visualizer with WebAssembly

- [Webcola](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/) — Speeding Up the Webcola Graph Viz Library with Rust + WebAssembly

- [SciCharts](https://demo.scichart.com/javascript-audio-analyzer-fft-example) — Audio Analyzer Demo

- [Project Glitter](https://benglin.github.io/project-glitter/) — Music Visualisation

- [Perspective](https://github.com/finos/perspective/) — Streaming pivot visualization via WebAssembly

- [Room Modes Simulator](https://yacineazmi.com/room-modes/) — FEM acoustic solver running in-browser using WebAssembly.

- [Grenzwert](https://grenzwert.net) — In-browser 3D CT/MRI (DICOM) volume viewer with cinematic rendering, via WebAssembly + WebGPU.

- [Seed Map Viewer](https://seedmapviewer.com/) — A Minecraft seed map running the cubiomes world-generation engine compiled to WebAssembly, entirely in the browser: biome maps for all three dimensions, plus village, structure and slime-chunk finders for any seed. Free, no signup.

- [Motion SDK](https://motionsdk.dev/demos) — Open-source 3D engine in Rust on wgpu, compiled to WebAssembly, rendering typed TypeScript scenes on WebGPU or WebGL2 in the browser. Every demo is a live, playable scene.

- [EdgeDepth Terminal](https://edgedepth.com/open-source) — Replay crypto order books and trades in the browser with an open-source C++ terminal compiled to WebAssembly.

- [FoldBase](https://foldbase.net/fold) — Fold a paper airplane in the browser: a Rust geometry kernel in WebAssembly works out the layers, mass and balance point after every fold

- [BotsTest AI Lab](https://ai.botstest.com/) — Browser 3D Robotics Simulator powered by MuJoCo 4.2.0 WASM & Rapier3D WASM (74 robots, 35 scenes)

### Games

- [Mu Veyra](https://muveyra.com/play/) — MU Online Season 6 in the browser: no download, no installation, 7 classes, Castle Siege, guilds and PvP. The client runs on WebAssembly with WebGPU (WebGL2 fallback).

- [The Human Box](https://thehumanbox.com) — Free, open-source civilization sandbox: rule-based tribes invent their own languages, cultures and beliefs across 45 eras, from the stone age to computers. The whole simulation is Rust compiled to WebAssembly and runs in the browser with no server. Source: github.com/1homsi/thehumanbox

- [Reify 4-Universe Playground](https://reify-engine.dev/play/) — Deterministic C++23 3D game engine compiled to 149 KB zero-libm WebAssembly with 48 kHz procedural Hertzian audio, Copy-on-Write timeline splits, and 0-bit deterministic replay URLs. Source: github.com/reify-engine/reify

- [macemu](https://macemu.com) — Classic Macintosh games and System 6, System 7 and Mac OS 8.6 in the browser: Mini vMac, Basilisk II and SheepShaver compiled to WebAssembly boot real disk images streamed in 256 KB chunks, with 120+ preserved titles (The Oregon Trail, SimCity, Escape Velocity) one click from playing.

- [Caso Abierto](https://caso-abierto.christianvadillo.workers.dev) — A noir detective game where you solve cases by writing SQL, running DuckDB-WASM in the browser against Parquet case files

- [berrry.wine](https://berrry.wine) — Run unmodified Windows 95/98 executables directly in the browser: the StarCraft, Diablo, Quake II and Half-Life demos, Space Cadet Pinball, SkiFree, Winamp and 180 games on its compatibility list, with DirectX/OpenGL, phone touch controls and LAN multiplayer over WebRTC. The x86 interpreter and Win32 layer are written directly in WebAssembly Text (no Rust/C compiler, no OS image); guest binaries run as-is. Source: github.com/vgrichina/berrry-wine

- [Long Light](https://hub.krate.tech/run/v5bb680ba590) — A 3D hang-gliding game written in Rust: glide through rings of light over mountains. One WebAssembly component that plays in the browser and runs natively on macOS, Windows and Linux.

- [GLAS](https://github.com/lume/glas) — WebGL + Assembly Script(WASM)

- [白鹭引擎](https://zhuanlan.zhihu.com/p/30513129) — WebAssembly 在白鹭引擎5.0中的实践

- [Unreal Engine 4](https://docs.unrealengine.com/4.27/en-US/SharingAndReleasing/HTML5/GettingStarted/) — Setting up UE4 for HTML5 development

- [Defold](https://forum.defold.com/t/defold-1-2-141-has-been-released/33996) — A 2D gaming engine for writing web-based games

- [BananaBread](https://github.com/kripken/BananaBread) — A C++ 3D game engine that runs on the web using JavaScript+WebGL+HTML

- [Pont](https://www.mattkeeter.com/projects/pont/) — A multiplayer board game in Rust and WebAssembly

- [Citybound](https://aeplay.org/citybound) — A work-in-progress, open-source, multi-player city simulation game

- [Open Chess](https://jupiutrera.github.io/open-chess/) — An [open-source](https://github.com/jupiutrera/open-chess) chess trainer where Stockfish 19 compiled to WebAssembly runs in Web Workers: game review with move classification, bots, 104k puzzles and an opening trainer. Everything runs on the device, offline, with no server or account.

- [Cube Solver Lab](https://cube-solver.org) — Free, open-source (MIT) solver for 2×2–15×15 cubes, Pyraminx, Skewb and Megaminx, with a 3D step-by-step player. 5×5 and larger cubes are solved by gullicube compiled to multithreaded WebAssembly; solving runs entirely in the browser. Source: github.com/neichen/cube-solver

- [Brass Pawn](https://brasspawn.com) — Open-source (AGPLv3) offline chess tactics, positional judgement, and endgame trainer running Stockfish 18 compiled to WebAssembly (NNUE) in Web Workers, with 14,351 verified Lichess puzzles and win-probability move grading. Source: github.com/minchopm/chess-trainer

- [cv.cm Chess](https://cv.cm/en/chess/) — Play chess against the computer in the browser at five levels: Stockfish 19 lite (single-threaded) compiled to WebAssembly, a 1.9 MB engine in a Web Worker that starts on the computer's first move, so the page needs no cross-origin isolation. The game is saved on the device; 9 languages, no account

- [Metacube: Quantum Resistance](https://play.metacube.games) — Open-source (MIT) multiplayer 3D voxel browser MMO that compiles its C++20 chunked greedy voxel mesher and lighting engine to WebAssembly

- [TavlArena](https://tavlarena.com) — Free, ad-free Backgammon and Turkish Tavla in the browser running the Rust wildbg neural-network engine compiled to WebAssembly in a Web Worker for 7 bot levels, with SHA-256 commit-reveal online dice verified by an MIT CLI (github.com/harish-anumula/tavlarena-dice).

- [Grebe](https://github.com/chalkstreamdev/grebe) — Open-source backgammon engine compiled to WebAssembly: checker plays, cube decisions and resignations for money and match play, running in a Web Worker with no server. MIT, on npm as @backgammondb/grebe.

- [Watchflank Replay Check](https://watchflank.com/replay-check/) — Free VALORANT `.vrf` replay analyzer and 2D replay clip exporter. The Rust replay parser is compiled to WebAssembly and runs in a Web Worker, so the replay is read on the device and never uploaded. Shows round-losing habits on a 2D tactical map and saves square MP4 clips; no account.

- [Not Today](https://not-today-cat.pages.dev/) — Free 3D cat game: you are the house cat, and your human has the medicine. The whole game and its engine (fur, light, animation, rules) are written in Rust, compiled to WebAssembly and drawn with WebGPU through wgpu. Two chapters, no account, closed source. Needs Chrome, Edge or Safari 26; best on a computer.

- [Blood Games](https://blood-games.pranavdhabale.workers.dev) — 20 small arcade games with 100 levels each, written in Blood and compiled to WebAssembly. All pictures and music are made in code.

- [Grainfall](https://snoopyzak.itch.io/grainfall) — Open-source (MIT) falling-sand sandbox whose simulation is written in C++20 and compiled to a 55 KB WebAssembly module: 20 elements that react with each other, and worlds that can be shared as a link. Source: [github.com/snoopyzak/grainfall](https://github.com/snoopyzak/grainfall).

- [itwalks Robot Dog](https://abdumutalipabay0.github.io/itwalks/) — Throw a ball at a robot dog and see whether it keeps its feet. MuJoCo, the physics engine from Google DeepMind, runs in the page as WebAssembly and computes the dog live, with no server. The dog is a free project to 3D-print with hobby servos: scroll, and it comes apart into its parts. MIT, source: github.com/abdumutalipabay0/itwalks

- [Iris Games](https://games.iris.to/) — A browser game platform that runs each game as a WebAssembly module with no imports in a dedicated Web Worker. The host handles graphics, audio, input and peer-to-peer multiplayer.

- [Zadely Browser Ports](https://zadely.com/browser-ports/) — Curated directory of classic PC and console engines compiled to WebAssembly and playable in the browser with COOP/COEP SharedArrayBuffer isolation, Gamepad API support, and bring-your-own-data setup notes (Quake, Half-Life, OpenTTD, Diablo, Daggerfall, Vice City, and more).

- [Keypad Era](https://xianliflc.github.io/java_port_games/index.en.html) — Unofficial AI-assisted Godot ports of old Java phone games, exported to WebAssembly and playable in the browser, with bug fixes and new content. More languages are planned. The builds include the original game assets; the port source is not published.

- [Chess Analyzer](https://chessanalyzer.org/) — Reviews chess games imported from Chess.com, Lichess, or PGN using Stockfish 18 compiled to WebAssembly, marking key turning points and explaining individual moves; free with no account.

### Online Productive Tools

- [AutoCAD](https://www.infoq.com/presentations/autocad-webassembly/) — AutoCAD & WebAssembly: Moving a 30 Year Code Base to the Web

- [StackBlitz](https://blog.stackblitz.com/posts/introducing-webcontainers/) — Introducing WebContainers: Run Node.js natively in your browser

- [vim.wasm](https://github.com/rhysd/vim.wasm) — Vim editor ported to WebAssembly

- [PDFArenaArc](https://pdfarenaarc.com) — 100% private in-browser PDF productivity suite (compress, merge, split, redact) running entirely client-side via WebAssembly with zero server uploads

- [IoT Visualized](https://jsa-masterchief.github.io/iot-visualized/) — Arduino sketches compiled by avr-gcc built to WebAssembly and run on a simulated Uno next to interactive 3D pinouts, entirely in the browser

- [OrigamiTools](https://origamitools.com) — Free, ad-free suite of 75 browser-local file tools (PDF, image, OCR, audio/video, and DuckDB-WASM SQL) with a UI in 20 languages using WebAssembly, Web Workers, and client-side ONNX Runtime, paired with MIT-licensed privacy-audit and PDF redaction verifiers on GitHub.

- [PDFOnce](https://pdfonce.app/) — Privacy-first suite of 48 browser-local PDF tools (edit, merge, compress, sign, redact, OCR) running client-side via WebAssembly/JS with zero file uploads

- [SlidePeel](https://zuythu3-sudo.github.io/slidepeel/?demo=date) — Turn selected text in slide screenshots into editable PowerPoint text boxes. Tesseract.js runs English and Simplified Chinese OCR locally in the browser using WebAssembly.

- [Jupyter](https://blog.jupyter.org/jupyterlite-jupyter-%EF%B8%8F-webassembly-%EF%B8%8F-python-f6e2e41ab3fa) — JupyterLite: Jupyter ❤️ WebAssembly ❤️ Python

- [Pyodide](https://hacks.mozilla.org/2019/04/pyodide-bringing-the-scientific-python-stack-to-the-browser/) — Bringing the scientific Python stack to the browser

- [PDFGem](https://pdfgem.io/) — Free browser-based PDF tools: merge, split, compress, OCR, sign, convert, redact, watermark. All processing via WebAssembly; files never leave the browser.

- [Vizua](https://vizua.io/) — Free browser-based image tools: compress, resize, convert (WebP, AVIF, PNG, JPEG), remove background, upscale, OCR. 91 tools, all powered by WebAssembly; no server uploads.

- [Image Machine](https://imagemachinery.net/) — Free browser-based image tools: convert (AVIF, WebP, JPEG XL, HEIC, PSD, RAW), compress to a target file size, resize, remove background, upscale, OCR, EXIF inspection and removal, GIF editing. 160+ tools in 24 languages, powered by WebAssembly (jSquash, ONNX Runtime Web, Tesseract.js); no server uploads.

- [PDF Mavericks](https://pdfmavericks.com/) — 40+ free browser-based PDF tools: compress, merge, split, sign, watermark, redact, OCR, convert. All processing via WebAssembly (pdf-lib + PDF.js); files never leave the device.

- [Slay PDF](https://slaypdf.com/) — Free local PDF editor for splitting, merging, signing, resizing, posterising and editing PDFs. Runs in-browser with WebAssembly-powered PDF workflows; files stay on the device.

- [PDFree](https://pdfree.io) — 30+ free browser-based PDF tools: merge, split, compress, OCR, sign, redact, protect, and convert to/from Word/Excel/PowerPoint/Markdown. Client-side via pdf-lib/pdf.js WebAssembly; files never leave the browser. Open source (AGPLv3), 14 languages.

- [ConvertiZen](https://convertizen.netlify.app) — Privacy-friendly document converter (PDF, Word, Excel, images) running entirely in the browser via WebAssembly. No file uploads, no server processing.

- [hushvert](https://hushvert.com) — Privacy-first file converter (images incl. HEIC/JPEG XL, PDF page operations, archives, audio, small video) running entirely in the browser via WebAssembly. No file uploads, no server processing.

- [gottrix](https://gottrix.app/en/merge-pdf) — Client-side file conversion suite (500+ tools: PDF, image, audio, video, data formats) built on WebAssembly. No uploads, works offline after first visit, 25+ languages.

- [ArtboardLab](https://artboardlab.com) — Browser-based design tools: image compression and format conversion (MozJPEG, OxiPNG, WebP, AVIF compiled to WebAssembly), plus an Adobe Illustrator .ai viewer and .ai to SVG/PNG/PDF converters built on pdf.js. Everything runs client-side, so files are never uploaded and no account is needed.

- [A Box of Tools](https://abox.tools) — 35 single-purpose file tools for images, video, audio, PDFs and text, in 15 languages. HEIC and HEIF decoding runs libheif compiled to WebAssembly; the rest is WebCodecs, Canvas and hand-written parsers. Open source (MIT), nothing is uploaded, and every tool installs as a PWA that works offline.

- [Pixeltools](https://pixeltools.io) — Free suite of browser-based tools for images, video, audio and PDF: compress, convert, resize, merge, remove background, OCR and more. Video and audio run on ffmpeg.wasm; everything is client-side WebAssembly, no uploads, no account.

- [Gee](https://gee.app) — Runs [CSV and JSON queries](https://gee.app/tools/local-csv-sql-explorer/) with SQLite Wasm, [image OCR](https://gee.app/tools/image-ocr/) with Tesseract.js, and [audio transcription](https://gee.app/tools/local-transcription/) with Whisper via Transformers.js (WebGPU or Wasm). All three process files in the browser with zero file uploads.

- [DBConvert Data Viewers](https://streams.dbconvert.com/mdf-viewer) — Free browser-based viewers for SQL Server [.mdf and .bak files](https://streams.dbconvert.com/mdf-viewer), [Access](https://streams.dbconvert.com/mdb-viewer), [DuckDB](https://streams.dbconvert.com/duckdb-viewer), [Parquet](https://streams.dbconvert.com/parquet-viewer), [Avro](https://streams.dbconvert.com/avro-viewer), [JSONL/NDJSON](https://streams.dbconvert.com/jsonl-viewer), [DBF](https://streams.dbconvert.com/dbf-viewer), [SQLite](https://streams.dbconvert.com/sqlite-viewer) and [PostgreSQL dumps](https://streams.dbconvert.com/postgresql-dump-viewer). DuckDB-WASM runs the SQL, the official sqlite-wasm build reads SQLite and PGlite (PostgreSQL in WebAssembly) loads the dumps, all inside the tab: files are never uploaded. SQL Server files open without SQL Server. No install, no account.

- [Anki to CSV](https://bsw1223good.github.io/anki-to-csv/) — Free, open-source browser tool that exports notes from Anki .apkg and .colpkg packages, including newer package formats, as CSV files. Uses SQLite compiled to WebAssembly (sql.js) to read collection databases locally. Files are not uploaded; no account required. MIT license.

- [ConvertSTL](https://convertstl.com) — Free browser-based 3D file converter, viewer and STL toolkit. STEP and IGES are tessellated by OpenCascade compiled to WebAssembly, alongside mesh formats (STL, OBJ, 3MF, PLY, GLB, glTF, FBX, DAE) and vector input (SVG, DXF); there are per-format viewers and STL repair, scale and simplify tools. Nothing is uploaded and no account is needed.

- [FixSTL](https://fixstl.ai) — Free browser-based STL and 3MF mesh checker and repair tool powered by a Rust engine compiled to WebAssembly in a Web Worker. Fixes holes, non-manifold edges, flipped normals and small self-intersections with a conservative shape guard, plus nozzle-aware wall-thickness checks and batch repair (up to 20 files as zip + CSV). Nothing is uploaded and no account is needed.

- [BrainCoder](https://braincoder.vercel.app) — 123+ free privacy-first browser tools — PDF compress/merge/split/redact/protect, images, JSON/SQL/XML formatters, regex, hashes, generators, converters — on a Rust/WASM (zpdf) PDF core, MIT open source; files never leave the device (proof page at /verify).

- [Vellum](https://vellumpdf.ch/en) — Free browser-based PDF tools — merge, split, compress, OCR, sign, redact, convert to Word, Excel or Markdown — running entirely client-side: qpdf is compiled to WebAssembly for encryption, pdf.js and pdf-lib do the rest. Nothing is uploaded, no account, no watermark, and the site installs as an offline PWA. The engine is MIT open source and also ships as a command-line tool; four languages.

- [FileOnTap HEIC to PNG](https://fileontap.com/heic-to-png/) — Free browser-based HEIC to PNG converter, files never uploaded.

- [SPOTTOOLS](https://spottools.co) — 140+ free browser-based tools for images, PDFs and text: compress, resize and convert images (including HEIC), merge, split and convert PDFs, and more. PDF rendering uses PDF.js, whose worker runs WebAssembly for some of the image codecs inside a PDF; HEIC decoding uses a JavaScript build of libheif. Files are processed locally in the browser and never uploaded, no account needed.

- [VantorKit](https://vantorkit.com) — 32 privacy-first in-browser utilities running 100% client-side via WebAssembly (media processing, conversions) and Web Crypto API. No files uploaded, zero server processing.

- [NilPDF](https://nilpdf.com) — Free PDF toolkit (merge, split, compress, redact, and a check for text hiding under redaction boxes) that runs Python (pypdf) on Pyodide/WebAssembly in a Web Worker. No uploads and no account, works offline after the first load. Open source (MIT).

- [BlockWerk](https://blockwerk.tech) — Browser-based block diagram simulator for control systems and dynamic system modelling. A Rust/WebAssembly engine runs RK4, RK45 (Dormand–Prince) and TR-BDF2 stiff solvers in a Web Worker, streaming results to the UI through a SharedArrayBuffer for 60 FPS scopes. No install, no account; projects stay in the browser.

- [Fullbleed](https://docs.fullbleed.dev/assets/browser-demo/index.html) — Create PDF invoices and reports from editable HTML/CSS using a Rust engine compiled to WebAssembly. Runs in a browser worker with PNG previews and PDF downloads; includes a complete MIT-licensed application project.

- [PixVibe](https://pixvibe.ai) — Free image tools in the browser: remove backgrounds with ONNX Runtime Web, compress to a target file size and convert HEIC, WebP, AVIF, PNG and JPG with WebAssembly codecs (jSquash, libheif), plus resize, crop and AI upscale. Images are processed on the device and are not uploaded.

- [Koddo Python Playground](https://koddo.ru/playground/python) — Python editor that runs code in the browser using Pyodide/WebAssembly, with a Russian-language interface and step-by-step execution. The core playground is free and requires no account.

- [Uttily Media Tools](https://media.uttily.com) — Free browser-based video and audio tools (convert, compress, trim, video to GIF, extract audio) built on ffmpeg.wasm, plus speech-to-text and auto subtitles with Whisper via Transformers.js. Files are processed locally and never uploaded; no account, available in 11 languages.

- [PasteZap PostgreSQL Online](https://pastezap.com/tools/postgresql-online/) — Real PostgreSQL (PGlite) running in the browser via WebAssembly: create tables, test queries, window functions, JSONB and CTEs, then save the database locally. No server, no account.

- [Python Runner](https://chromewebstore.google.com/detail/lioibcedpohmlcepmignijeddplkejpo) — Chrome extension that runs Python scripts in a tab with CPython compiled to WebAssembly (Pyodide) shipped inside it, so it works offline with no server or account. Standard library only.

- [Convertex](https://chromewebstore.google.com/detail/eemhkdhchanmcoejnmfpgilajfngdjad) — An [open-source](https://github.com/tristan-mrtn/Convertex) Chrome extension that converts files between 85 formats from the side panel. ffmpeg.wasm, Pandoc and ImageMagick compiled to WebAssembly are bundled inside it, and a conversion graph finds multi-step paths when there is no direct conversion. Files never leave the browser and the extension cannot make network requests.

- [PPOCR.com](https://ppocr.com) — Free browser-based OCR powered by PaddleOCR PP-OCRv6 via WebAssembly. Fully local inference, no image upload, supports Chinese/English and table recognition.

- [Nyxiontech PDF Tools](https://tools.nyxiontech.com) — 25 PDF and image tools in one tab: merge, split, compress, sign, fill forms, redact, convert and OCR. WebAssembly does the heavy work, with the pdf.js JBIG2 and OpenJPEG decoders for rendering, Tesseract for Polish and English OCR, and ONNX Runtime Web running U²-Net for background removal. Files are processed on the device and are not uploaded, and there is no account. Open source (AGPL-3.0).

- [Treeet](https://treeet.com) — 190+ free file tools in the browser: convert images, PDFs, Office files, ebooks (EPUB, MOBI, AZW3, FB2, DjVu), video and audio, make ID and passport photos, and convert legacy Hindi, Nepali and Bangla fonts to Unicode. Video and audio run on ffmpeg.wasm, OCR on Tesseract and AVIF encoding on jSquash, all compiled to WebAssembly. Files are processed on the device and never uploaded; no account.

- [Viquis 3D](https://www.viquis.com/app/) — Browser-based 3D and CAD viewer. STEP, IGES and BREP files are read by OpenCASCADE compiled to WebAssembly, alongside STL, 3MF, OBJ, glTF/GLB, PLY and G-code. Viewing and measuring are free with no account; nothing is uploaded. Freemium, closed source.

- [PulsarKit](https://pulsarkit.com/?utm_source=awesome-webassembly-applications) — More than 200 free file tools in the browser for PDF, images, video, audio and text. Video and audio run on ffmpeg compiled to WebAssembly, PDF passwords on qpdf compiled to WebAssembly, HEIC decoding on libheif. Most tools process the file on the device; the few that need a server say so on their page. No sign-up.

- [dojotool](https://dojotool.com) — 57 free browser tools for PDF, images and audio, in 11 languages. AI tools run on ONNX Runtime Web (WebAssembly or WebGPU): BiRefNet background removal, LaMa object removal, a UVR vocal remover, PaddleOCR and a layout model for PDF to Word. Word to PDF runs LibreOffice compiled to WebAssembly, PDF compression GemaPDF, translation the Bergamot engine, image codecs jSquash and libheif, MP3 encoding LAME. Files are processed on the device and never uploaded; no account.

- [xmlvalid](https://xmlvalid.com/validate) — XML validator for XSD 1.0, DTD, RelaxNG and Schematron. libxml2, wrapped in a Rust streaming engine and compiled to WebAssembly, validates files up to 1 GB in a Web Worker with flat memory; SaxonJS runs the Schematron business rules of e-invoices (EN 16931, Peppol, XRechnung, Factur-X). Files are validated on the device and not uploaded; free, no account up to 50 MB. Closed source.

- [FilesProcess](https://filesprocess.com) — 180+ free file tools in the browser for PDF, images, audio and video. Image codecs (MozJPEG, OxiPNG, libwebp and libavif via jSquash, plus libheif) run as WebAssembly, OCR runs on Tesseract, and speech denoising runs DeepFilterNet3 on ONNX Runtime Web; PDFs are handled with pdf.js and pdf-lib. Files are processed on the device and never uploaded; no account, and it works offline once loaded.

- [PDFHANA](https://pdfhana.com) — Korean PDF, image and HWP toolkit that runs fully in the browser: OCR on tesseract.js (WebAssembly), Hangul HWP/HWPX rendering and conversion on rhwp (Rust compiled to WebAssembly), video to MP3 on ffmpeg.wasm, background removal on ONNX Runtime Web. Files are processed on the device and not uploaded; free, no account.

- [Madosuite](https://madosuite.com) — 356 free file tools in the browser for PDF, Word/Excel/PowerPoint, images, HEIC, video, audio, ZIP/RAR/7z and QR. PDF work uses QPDF compiled to WebAssembly with PDF.js and pdf-lib, OCR runs on tesseract.js, background removal runs BiRefNet lite on ONNX Runtime Web (WebGPU or Wasm), and video uses Mediabunny on WebCodecs. Files are never uploaded; no sign-up. Closed source.

- [VeilPress](https://lukaslabs.top/veilpress) — Offline-first forensic PDF & scanned-document redaction, Auto-PII scrubbing, and Bates exhibit packet studio in the browser. Runs self-hosted Tesseract.js WebAssembly OCR for scanned PDFs and phone photos alongside pixel burn-in redaction, metadata/EXIF stripping, and a second-pass Re-OCR zero-leak audit. Files never leave the device; no sign-up, works offline as a PWA. Freemium (free up to 5 pages/PDF), closed source.

- [DocsWorks](https://docsworks.com) — Word processor and spreadsheet editor in the browser for Word, Excel and OpenDocument files. Runs LibreOffice Writer and Calc in a browser tab via a JIT compiler translating the x86_64 machine code to WebAssembly. Free, no account, closed source.

- [aremlabs](https://aremlabs.com) — 200+ free browser tools for GIF, video, audio, images and PDF, plus product-file converters for Turkish marketplaces (Trendyol, Hepsiburada, n11). Video and audio run on ffmpeg.wasm, including WebM to MOV with the alpha channel kept as ProRes 4444. Files are processed on the device and never uploaded; no account.

- [ShotEasy](https://shoteasy.fun) — Free, open-source (MIT) browser tools for screenshots, images, PDFs, QR codes, video, audio and OCR. Video and audio run on ffmpeg.wasm and image compression uses WebAssembly codecs; everything runs locally in the browser, no uploads and no sign-up. Available in 14 languages.

- [BrowserPod](https://browserpod.io/) — Linux-like microVM that runs in a browser tab. A WebAssembly-native kernel runs Node.js, Rust and C++ programs, bash and git, each process in its own Web Worker, on a virtual filesystem that persists between sessions. Code runs on the user's device; public URLs for servers in the pod need the paid Edge tier. Free tier, closed source.

- [BrowserCode](https://browsercode.io/) — In-browser development environment built on BrowserPod. Runs coding agents (Claude Code, Codex, Pi), JavaScript projects, and Java via [CheerpJ](https://cheerpj.com/), entirely in the tab, and lets you share them. Free, no account, closed source.

- [IBKR-ZeroTax Wasm](https://huggingface.co/spaces/XiaoleiLu/ibkr-flex-xml-wasm-demo) — Deterministic Rust WebAssembly Interactive Brokers Flex XML auditor (FinCEN FBAR, CRA T1135, IRS Form 8949) running 100% inside local browser memory with zero uploads.

- [Open Doc Tools](https://opendoctools.com/) — 80 free PDF, image and document tools in English, German and French: merge, split, compress, sign, fill forms, PDF to Excel and OCR. 66 of them run in the browser, with OCR on Tesseract compiled to WebAssembly; files are not uploaded and no account is needed.

- [Blinkql](https://blinkql.karthik.nz) — In-browser SQL workbench for CSV, Parquet, Excel and SQLite files, built on DuckDB-Wasm

- [ESC/POS Previewer](https://ticketjs.com/tools/escpos-previewer) — Thermal receipt printer previewer: draws ticket HTML or raw ESC/POS bytes (hex or base64) on 58 or 80 mm paper, with QR codes, barcodes and cuts. A Go renderer and virtual printer compiled to WebAssembly run in the browser; nothing is uploaded. Free, no account, closed source.

- [devpad](https://sagox.github.io/devpad/) — Offline developer workbench compiled from Go to WebAssembly (`Cmd+K` UI): auto-detects and inspects JWTs, X.509 PEM certificates, cron expressions, CIDRs, UUIDv7/ULIDs, timestamps, URLs, JSON/YAML/TOML, regexes, Base64/Hex, hashes/HMACs, and structural diffs locally in the browser with zero network egress. MIT open source ([github.com/sagox/devpad](https://github.com/sagox/devpad)); also ships as a single-binary CLI.

- [ZeroLog Migrate](https://zerolog.ch/migrate/) — Offline VMware ESXi to Proxmox VE migration planner compiled from Rust to WebAssembly: parses RVTools XLSX/CSV and VMX exports, solves N+1 cluster placement, and builds migration waves directly in the browser without uploading inventory data. MIT open source ([github.com/ZerologCH/zerolog-migrate](https://github.com/ZerologCH/zerolog-migrate)); pairs with an optional local Rust CLI runner.

- [planpeek](https://sagox.github.io/planpeek/) — Zero-upload SQL `EXPLAIN ANALYZE` flamegraph, row-misestimate detector, before/after plan diff, and `CREATE INDEX` advisor compiled from zero-dependency Rust to WebAssembly (196 KB `.wasm`, strict `connect-src 'none'`, shareable `#plan=` URL fragments). Supports PostgreSQL JSON/text, SQLite, and DuckDB. MIT open source ([github.com/sagox/planpeek](https://github.com/sagox/planpeek)); also ships as a 476 KB CLI, offline MCP server, and GitHub Action.

- [thinkxray](https://sagox.github.io/thinkxray/) — Zero-LLM, zero-upload AI reasoning `<think>` trace X-Ray, overthinking-loop detector, and tool-output grounding verifier compiled from zero-dependency Rust to WebAssembly (strict `connect-src 'none'`, shareable `#trace=` URL fragments). Supports DeepSeek-R1/V4, Qwen3.8, OpenAI/vLLM JSON, and Claude Code `.jsonl` transcripts. MIT open source ([github.com/sagox/thinkxray](https://github.com/sagox/thinkxray)); also ships as a 516 KB CLI, offline MCP server, and GitHub Action.

- [slide-deck-skill](https://sagox.github.io/slide-deck-skill/) — Zero-upload Markdown slide deck compiler, 8-check quality auditor (0-100), and 12-theme single-file HTML5/PDF/SVG studio compiled from zero-dependency Rust to WebAssembly (strict `connect-src 'none'`, speaker notes, overview grid, live theme cycling, shareable `#deck=` URL fragments). MIT open source ([github.com/sagox/slide-deck-skill](https://github.com/sagox/slide-deck-skill)); also ships as a 566 KB CLI, all-harness Agent Skill, offline MCP server, and GitHub Action.

- [BTC Migration Kit](https://btcmigrationkit.com/) — Checks Bitcoin addresses against BIP 362 in the browser: a Rust module compiled to WebAssembly tells, for each address, whether the chain already shows the public key it depends on. Open source, MIT or Apache-2.0 ([github.com/btcmigrationkit/btc-migration-kit](https://github.com/btcmigrationkit/btc-migration-kit)); the same kit ships a desktop app and a CLI that prepare unsigned PSBTs to move the exposed outputs.

- [readme-visual-skill](https://sagox.github.io/readme-visual-skill/) — Zero-upload README visual auditor (0-100 across 10 engineering checks) and adaptive dark/light SVG generator (1200x400 hero banners, curved DAG architecture flows, and benchmark comparison cards) compiled from zero-dependency Rust to WebAssembly (strict `connect-src 'none'`, shareable `#preset=` URL fragments). MIT open source ([github.com/sagox/readme-visual-skill](https://github.com/sagox/readme-visual-skill)); also ships as an all-harness Agent Skill, 603 KB CLI, offline MCP server, and GitHub Action.

- [Capsulith](https://nazeeh111.github.io/Capsulith/studio/image.html) — In-browser WebAssembly workbench ([source](https://github.com/nazeeh111/Capsulith)) for running preserved ARM64 functions and reopening initialized native memory state without the original application.

- [Qiayan TTF and OTF to WOFF2 Converter](https://tools.qiayanai.com/tools/font-to-woff2/) — Converts a TrueType or OpenType font to WOFF2 in the browser using the WebAssembly build of the WOFF2 encoder.

- [PDF Bastion](https://pdfbastion.com/) — Free PDF tools in the browser, in 6 languages: merge, split, compress, sign, fill forms, redact, compare and OCR. Pages are rendered by PDFium, scans are read by Tesseract and images are re-encoded with the jSquash codecs, all compiled to WebAssembly. Files are not uploaded and no account is needed. The site is closed source; the library it runs on is open source (MIT, [GitHub](https://github.com/pdfbastion/pdfbastion)).

- [Appbooks](https://oktaspot.com/appbooks/) — Turns App Store Connect financial reports and Google Play earnings reports into a balanced double-entry book with CSV, Xero and QuickBooks exports. The book engine is Rust compiled to WebAssembly and runs in the browser; report files are not uploaded. Closed source. Free for one period at a time; the Year-End Pack's CSV and PDF exports cost $19 one-time.

- [svg2lottie](https://svg2lottie.pages.dev/) — Compiles animated SVG + CSS `@keyframes` into deterministic Lottie v5 JSON locally in the browser using Rust compiled to WebAssembly inside a Web Worker, with timeline scrubbing, skipped-element diagnostics, and JSON download. Files never leave the device and no account is needed. MIT open source ([GitHub](https://github.com/XueHua-s/svg2lottie)); also ships as an npm package and Agent Skill.

- [GeoUnpack](https://geounpack.com/) — Free browser tool that opens Esri layer and map packages (.lpk, .lpkx, .mpk, .mpkx) and zipped file geodatabases, and converts KML, KMZ, Shapefile, GPX and GeoJSON. GDAL compiled to WebAssembly (gdal3.js) runs in a Web Worker, so files are processed on the device and never uploaded; no account. Closed source; the companion command-line tool is MIT open source ([GitHub](https://github.com/shenjiayi692-maker/esri-package-unpack)).

- [Swapshot](https://devx-rgb-cmd.github.io/swapshot/) — Finds emails, names, keys and numbers in a screenshot and replaces them with made-up ones in a matching font. Text is read with Tesseract compiled to WebAssembly, so the picture is not uploaded; no account. MIT open source ([GitHub](https://github.com/Devx-rgb-cmd/swapshot)).

- [ChatFerry](https://chatferry.app/guides/export-all-whatsapp-chats.html) — Exports all WhatsApp chats from an Android backup to PDF and TXT. The backup is decrypted in the browser and read with SQLite compiled to WebAssembly; the backup, key and messages are not uploaded. Closed source. Free for 5 chats, then $39 one-time.

- [SQL Forensics](https://sql-forensics.pages.dev/) — Browser-native PostgreSQL incident forensics lab that runs real PostgreSQL (PGlite/WebAssembly) in the browser to diagnose and repair production incidents, with no setup or signup. MIT open source ([GitHub](https://github.com/Vardgo-com/sql-forensics)).

- [Neuramance Formal Compliance Playground](https://neuramancehq.github.io/formal-compliance-cli/) — Browser-local compliance and accounting verification playground executing 7 freestanding 0-import Idris 2 Wasm64 kernels (IRS 1099, CMS-0057-F FHIR, OSHA 300A, EU CRA, EU AI Act, SEC XBRL, and Stripe entitlements) via WebAssembly with zero data egress and no account. MIT open source ([GitHub](https://github.com/NeuramanceHQ/formal-compliance-cli)).

- [Vint](https://nycolazsec.github.io/vint/) — Network and firewall assistant that computes subnets, firewall rules (simulated before they are shown), port-scan readings and network diagrams. Its Python engines run on CPython compiled to WebAssembly (Pyodide) in a Web Worker; nothing typed is sent, no account. AGPL-3.0 open source ([GitHub](https://github.com/NycolazSec/vint)).

- [miuAgent](https://github.com/tianshanghong/miuagent) — Browser-local DeepSeek Harness workspace: WebAssembly-powered offline Python sandbox (Pyodide) and SQLite session store, plus Bash terminal, PDF rendering, OPFS workspace

- [Dockerfile Explorer](https://depot.dev/dockerfile-explorer) — Shows the BuildKit operations a Dockerfile turns into as you edit it, with build args and target stages you can change. BuildKit's own Dockerfile parser is compiled from Go to WebAssembly and runs locally in the browser.

- [ToolConv](https://toolconv.com/) — Free suite of 50 browser-local file and developer tools (PDF merge/split/compress/OCR, single-threaded AVIF WASM encoder, HEIC/WebP conversion, FFmpeg WASM Video-to-GIF, CSV/JSON/JWT/SQL) running client-side with zero server uploads and no sign-up.

- [UNFCK](https://unfck.site) — 782 free tools in the browser for PDF, images, video, audio, text and data. Video conversion runs on FFmpeg compiled to WebAssembly, AVIF export uses the jSquash encoder and HEIC photos are decoded with libheif, also WebAssembly. Files are processed on the device and not uploaded; no account. The site shows ads.

- [EditAnyText](https://editanytext.in/) — change the words in a photo or PDF and keep the same font, in your browser

### Machine Learning

- [TensorFlow.js](https://blog.tensorflow.org/2020/09/supercharging-tensorflowjs-webassembly.html?m=1) — Supercharging the TensorFlow.js WebAssembly backend with SIMD and multi-threading

- [ONNX.js](https://github.com/microsoft/onnxruntime/tree/main/js/web) — Machine learning with WebAssembly

- [LocalMode](https://github.com/LocalMode-AI/LocalMode) — Local-first browser AI toolkit running LLMs, Whisper speech-to-text, Kokoro text-to-speech, CLIP and vision models via WebAssembly and WebGPU, entirely on-device

- [Remove Audio: Background Noise Remover](https://remove-audio.com/tools/remove-background-noise) — Removes background noise from video and audio in the browser with an AI model running on WebAssembly; the file stays on the device, no account

- [Leviate](https://vladpereverzyev.github.io/leviate/) — Hand tracking with MediaPipe running as WebAssembly in a web worker: 3D models (STL, PLY, OBJ, GLB, 3MF) turn, pan and zoom with hand gestures through the webcam, entirely on-device

- [browser-whisper](https://github.com/tanpreetjolly/browser-whisper) — TypeScript library for in-browser speech-to-text with Whisper, Moonshine and Distil-Whisper via Transformers.js, running on WebGPU with a WebAssembly fallback; audio never leaves the device

- [SauceMatch](https://saucematch.com/how-it-works) — Reverse video search for adult clips (18+): an SSCD copy-detection network runs in ONNX Runtime Web, and an OpenCV SIFT and MAGSAC matcher compiled to WebAssembly checks each candidate frame in the browser and scores it 0 to 100

- [ToolCascade Text to Speech](https://toolcascade.com/tools/text-to-speech) — Kokoro-82M text to speech in the browser through ONNX Runtime Web, on WebGPU with a WebAssembly fallback, and MP3 export with LAME compiled to WebAssembly; the text stays on the device, no account

- [Yap Online Dictation](https://yapapp.cc/online-dictation) — Free speech-to-text dictation in the browser: speech recognition runs locally on WebGPU or WebAssembly, so the audio is never uploaded and no sign-up is needed

- [grpo-rollout-xray](https://sagox.github.io/grpo-rollout-xray/) — Zero-GPU, zero-upload GRPO/RLVR rollout forensics compiled from zero-dependency Rust to WebAssembly (strict `connect-src 'none'`, shareable `#rollout=` URL fragments): detects dead `std(reward)==0` advantage groups, length-hacking Pearson `r`, format-vs-accuracy decoupling, and truncation collapse across `verl`, `TRL`, and `OpenRLHF` JSONL dumps. MIT open source ([github.com/sagox/grpo-rollout-xray](https://github.com/sagox/grpo-rollout-xray)); also ships as a 559 KB CLI, offline MCP server, and GitHub Action.

- [DevHolster Background Remover](https://devholster.com/converters/background-remover/) — BiRefNet background removal in the browser through ONNX Runtime Web, on WebGPU in fp16 with a WebAssembly CPU fallback in fp32, up to 16 megapixels; the image stays on the device, no account

- [BeginThings Text to Speech](https://beginthings.com/free-tools/text-to-speech.html) — Kokoro-82M text to speech in the browser with kokoro-js on ONNX Runtime Web (WebAssembly), 7 US and UK English voices and WAV download; the model (about 80 MB) downloads once from a public CDN, no account

- [BeginThings AI Background Remover](https://beginthings.com/free-tools/ai-background-remover.html) — MODNet background removal in the browser with Transformers.js, on WebGPU with a WebAssembly fallback, and transparent PNG download; the image stays on the device, no account

- [brnfck.chat](https://brnfck.chat) — LLMs written as single brainfuck programs, compiled to WebAssembly and run in the browser: SmolLM2-135M up to Qwen2.5-1.5B with a 7.3 GB memory64 tape, no account

- [goodbye.bg](https://goodbye.bg/) — Background remover that runs BiRefNet and ISNet with ONNX Runtime Web: WebAssembly with threads on phones (every iPhone), WebGPU on computers. Photos are cut out on the device; HEIC, camera RAW and animated GIFs go in. Free, no account, open source (AGPL-3.0)

- [Best Latest Apps Background Remover](https://bestlatestapps.com/tools/background-remover/) — U2-Net (u2netp) background removal in the browser through ONNX Runtime Web on WebAssembly, with a WebGPU build when the device has a graphics chip, and transparent PNG download; the photo stays on the device, no account

- [cv.cm Depth Map Generator](https://cv.cm/en/depth-map/) — Depth Anything V2 (small) in the browser with Transformers.js on ONNX Runtime Web: WebGPU when the device has it, otherwise the WebAssembly build with a 27 MB quantized model. Saves a grayscale, Turbo or Magma depth PNG at the photo's size; the photo stays on the device, no account

- [SpeakCove](https://speakcove.com/text-to-speech) — Reads PDFs, EPUBs and Word docs aloud in the browser. The file parser is Rust compiled to Wasm, and the voices and OCR run locally with ONNX Runtime Web, so nothing gets uploaded

- [cv.cm AI Image Upscaler](https://cv.cm/en/image-upscaler/) — Real-ESRGAN (compact x4v3, photo and anime models, 1.3–4.9 MB) enlarges an image 2× or 4× in the browser with ONNX Runtime Web: WebGPU in fp16 when the device has it, otherwise the threaded WebAssembly build. Output up to 16 megapixels as PNG, JPEG or WebP; the image stays on the device, no account

- [cv.cm AI Image Generator](https://cv.cm/en/ai-image-generator/) — Text to a 384 × 384 image with Janus-Pro-1B in the browser through Transformers.js on ONNX Runtime Web: the 1B model runs on WebGPU, its input-embedding step on the WebAssembly backend, and prompts in Chinese, Japanese, Korean, Vietnamese, Indonesian or Spanish are first translated to English by OPUS-MT on WebAssembly. About 1.5 GB downloaded once, optional 2× or 4× Real-ESRGAN upscale; the prompt stays on the device, no account

- [cv.cm Image to Text](https://cv.cm/en/image-to-text/) — OCR in the browser with PaddleOCR's PP-OCRv6 small detection and recognition models (about 31 MB, plus a PP-OCRv5 Korean recognizer) on ONNX Runtime Web, always on the WebAssembly backend. Reads Chinese, Japanese (vertical columns too), Korean, English and other Latin-script languages, outlines each line on the picture and gives editable text; the image stays on the device, no account

- [The Face Report](https://thefacereport.com/tools/face-shape) — Free browser-based face shape detector and 30+ facial proportion calculators running Google MediaPipe's 478-landmark Face Landmarker locally via WebAssembly/WebGL; photos stay on the device with zero upload and no account required

- [TheFaceRatio](https://thefaceratio.com/) — Runs 478-landmark MediaPipe facial geometry, face-shape classification, symmetry mirror, and 12-season OKLab color analysis locally in the browser via WebAssembly/WebGL with automatic CPU fallback and 6 languages; zero photo uploads for local measurements and no account required. Open-source MIT math package: [facial-geometry-ratios](https://github.com/soler-yang/facial-geometry-ratios)

- [Ciada](https://ciada.dev/demo/) — Forced aligner that runs in the browser. Give it a recording and its transcript, and it finds when each word is spoken.

- [ExamSlice](https://examslice.cc/) — Open-source (Apache-2.0) local-first exam paper question splitter and multi-level nester (`Section → Question → Sub-Question → Linked Figures`) running PP-DocLayout-Plus-L, PP-OCRv5, and a 3.35 MB 2D layout-graph transformer in the browser via ONNX Runtime Web (WebGPU with multi-threaded WebAssembly fallback). Handles 1/2/3-column spreads and multi-page PDFs entirely on-device with zero upload and no account ([github.com/examslice/examslice](https://github.com/examslice/examslice)).

### Databases

- [absurd-sql](https://github.com/jlongster/absurd-sql) — A future for SQL on the web

- [飞书](https://juejin.cn/post/6986579588075913223) — WASM 实践——SQLite 篇

### Frontend Web App

- [twr-wasm](https://github.com/twiddlingbits/twr-wasm) — Easy library for integrating C/C++ into browser apps
- [Yew](https://yew.rs/) — Rust / Wasm framework for building client web apps

- [Blazor](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor) — Build client web apps with C#

- [Tokamak](https://github.com/TokamakUI/Tokamak) — SwiftUI-compatible framework for building browser apps with WebAssembly and native apps for other platforms

- [KubeStellar Console](https://github.com/kubestellar/console) — AI-powered multi-cluster Kubernetes dashboard using SQLite WASM for persistent client-side caching

- [skydive_worker practice desk](https://octer-ai.github.io/skydive_worker/desk/) — Try a Mac work queue in a browser tab. Pyodide runs the Python and SQLite backend in a Web Worker so you can handle a changed deadline, reply in two simulated chats and save a session memory.

### Scientific Calculator

- [kalker](https://kalker.strct.net/) — A feature-rich scientific calculator that runs in the browser

- [NoteCalc](https://bbodi.github.io/notecalc3/) — A handy notepad with a smart builtin calculator

- [Yutovo](https://yutovo.com/) — A visual scientific calculator inside a text editor

- [Vedaksha Playground](https://vedaksha.net/playground) — Private, client-side Vedic astrology chart calculator powered by a zero-data Rust/WebAssembly ephemeris; all computation stays in the browser

- [OpenFLUME](https://openflume.github.io/OpenFLUME/) — Open-source thermo-fluid network simulator for engineers that runs entirely in the browser, with real-fluid properties from CoolProp compiled to WebAssembly; the same solver is also available as a Python package (pip install openflume). Source: github.com/OpenFLUME/OpenFLUME

- [OpenFlux](https://openflux.eu/engineer/grid) — Open-source power-system simulator that runs in the browser: AC and DC power flow, outage screening and voltage-collapse curves, with a Rust engine compiled to WebAssembly. Source: github.com/d1ff1cult0/OpenFlux

### Code Protect

- [JSVMP](https://www.docin.com/p-2280105277.html) — 基于 WebAssembly 的 JavaScript 代码虚拟化保护方法研究与实现

## Outside the browser

### Cloud

- [Fermyon](https://www.fermyon.com/blog/introducing-spin) — Introducing Spin

- [Wasm Workers Server](https://wasmlabs.dev/articles/run-workers-anywhere/) — Run your workers anywhere with WebAssembly

- [Cloudflare](https://blog.cloudflare.com/webassembly-on-cloudflare-workers/) — WebAssembly on Cloudflare Workers

- [Fastly](https://www.fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler-runtime) — Announcing Lucet: Fastly’s native WebAssembly compiler and runtime

- [Atmo](https://blog.suborbital.dev/building-for-a-future-based-on-webassembly) — Building for a future based on WebAssembly

- [Krustlet](https://deislabs.io/posts/introducing-krustlet/) — Introducing Krustlet, the WebAssembly Kubelet

- [WasmEdge](https://zhuanlan.zhihu.com/p/297753460) — 初探 WebAssembly 在 serverless 中的应用

- [Kubernetes](https://developer.aliyun.com/article/744310) — WebAssembly 与 Kubernetes 双剑合璧

- [Vino](https://vino.dev/) — Code less, build more

- [Easegress](https://megaease.com/blog/2021/09/08/how-to-do-an-online-flash-sale-event-with-easegress-and-webassembly/) — How to do an online flash sale event with Easegress and WebAssembly

- [MOSN](https://mosn.io/blog/posts/mosn-wasm-framework/) — WebAssembly 在 MOSN 中的实践 - 基础框架篇

- [Cosmonic](https://cosmonic.com/) — Imagine. Create. Scale.

- [url-shortner-go-wasm](https://blog.prdai.dev/posts/2026-02-07-7-hours-of-go-wasm-and-cloudflare-worker/) — 6-7 Hours of Go Wasm and Cloudflare Worker

### IoT

- [天猫精灵](https://mp.weixin.qq.com/s/-7K2XpVFrZ2R3Wdwtc8GXw) — 基于 WebAssembly 的 AIoT 应用框架实践

### Blockchain

- [Ethereum](https://ewasm.readthedocs.io/en/mkdocs/) — WebAssembly Docs

- [NEAR](https://docs.near.org/smart-contracts/what-is) — A blockchain that runs smart contracts on a WebAssembly Virtual Machine

- [Spacemesh](https://medium.com/spacemesh/svm-446b106025bd) — WebAssembly VM

- [Nano](https://github.com/marvinroger/nanocurrency-js) — Toolkit for the Nano (XNO) cryptocurrency whose proof-of-work (Blake2b, written in C) is compiled to WebAssembly, so wallets can compute work in the browser or in Node.js

### Plugin System

- [Zellij](https://github.com/zellij-org/zellij) — A terminal workspace, with wasm plugin system

- [Lounge](https://github.com/Gingerbreadfork/lounge) — An Android TV launcher, with a sandboxed wasm plugin system
