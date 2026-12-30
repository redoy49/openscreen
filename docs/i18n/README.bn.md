<p align="center">
  <img src="../../public/openscreen.png" alt="OpenScreen Logo" width="64" />
</p>

# <p align="center">OpenScreen</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <strong>বাংলা</strong> ·
  <a href="https://getopenscreen.com/fr/">Français</a> ·
  <a href="https://getopenscreen.com/es/">Español</a> ·
  <a href="https://getopenscreen.com/de/">Deutsch</a> ·
  <a href="https://getopenscreen.com/ja/">日本語</a> ·
  <a href="https://getopenscreen.com/pt-br/">Português (BR)</a> ·
  <a href="https://getopenscreen.com/zh-cn/">简体中文</a> ·
  <a href="https://getopenscreen.com/zh-tw/">繁體中文</a>
</p>

<p align="center"><strong>আপনার AI agent-কে এক লাইনে বলেই ডেমো ভিডিও বানিয়ে ফেলুন:</strong></p>

```text
Install the OpenScreen demo skill with `npx skills add getopenscreen/openscreen --skill openscreen-demo -y`, then follow it to make a demo video of this feature.
```

<p align="center"><strong>স্ক্রিন রেকর্ড করে প্রফেশনাল প্রোডাক্ট ডেমো ও ওয়াকথ্রু ভিডিও বানানোর জন্য ফ্রি, ওপেন-সোর্স ডেস্কটপ অ্যাপ।</strong></p>

<p align="center">
  <img src="../assets/demo.gif" alt="OpenScreen-এ রেকর্ডিং এডিট করা: এক ক্লিকে পুরো ভিডিওর স্টাইল বদলানো, ট্রান্সক্রিপ্ট থেকে একটি বাক্য মুছলে ভিডিও থেকেও সেটি কাটা পড়ে, এবং এডিটরের এজেন্ট প্রতিটি ক্লিকে জুম যোগ করে" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/getopenscreen/openscreen/blob/main/LICENSE"><img src="https://img.shields.io/github/license/getopenscreen/openscreen?style=for-the-badge&label=License" alt="License" /></a>
  <a href="https://github.com/getopenscreen/openscreen/releases/latest"><img src="https://img.shields.io/github/v/release/getopenscreen/openscreen?style=for-the-badge&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/getopenscreen/openscreen/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/getopenscreen/openscreen/ci.yml?style=for-the-badge&label=CI" alt="CI Status" /></a>
  <a href="https://getopenscreen.com/discord"><img src="https://img.shields.io/badge/Discord-Join%20us-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/sponsors/EtienneLescot"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey?style=for-the-badge" alt="Platform" />
  <a href="https://www.producthunt.com/products/openscreen-2"><img src="https://img.shields.io/badge/Product%20Hunt-%235%20Product%20of%20the%20Day-DA552F?style=for-the-badge&logo=producthunt&logoColor=white" alt="#5 Product of the Day on Product Hunt" /></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/57147?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-57147" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/57147" alt="getopenscreen/openscreen | Trendshift" width="250" height="55" /></a>
</p>

> [!NOTE]
> **এটি OpenScreen-এর চলমান সংস্করণ।** [Siddharth Vaddem](https://github.com/siddharthvaddem) মূল প্রজেক্টটি তৈরি করেছিলেন এবং v1.5.0-এর পর [মূল রিপোজিটরিটি আর্কাইভ](https://github.com/siddharthvaddem/openscreen) করেন। তাঁর অনুমতি নিয়েই একই নাম এবং একই MIT লাইসেন্সে ডেভেলপমেন্ট এখানে চালিয়ে নেওয়া হচ্ছে।

একটি সাধারণ স্ক্রিন রেকর্ডিং দিন, আর বের করে নিন সরাসরি পোস্ট করার উপযোগী ভিডিও—X, Reddit, YouTube, ডক্স পেজ বা ল্যান্ডিং পেজের জন্য। এই ক্যাটাগরিটা Screen Studio তৈরি করেছিল; OpenScreen হলো এর ওপেন-সোর্স উদ্যোগ, কোনো ক্লোন নয়।

ব্যক্তিগত ও বাণিজ্যিক—দুই কাজেই **১০০% ফ্রি**। কোনো পেওয়াল বা লুকানো ফিচার নেই।

**প্রজেক্টের অবস্থা।** OpenScreen এখনো অ্যাক্টিভ ডেভেলপমেন্টে আছে—তাই কিছু ছোটখাটো বাগ বা মাঝে মাঝে ব্রেকিং চেঞ্জ (যেমন `.openscreen` প্রজেক্ট ফরম্যাট বা CLI-তে) হতে পারে। কোনো সমস্যা পেলে [issue খুলুন](https://github.com/getopenscreen/openscreen/issues)।

## মূল ফিচারসমূহ
- নির্দিষ্ট একটি উইন্ডো অথবা পুরো স্ক্রিন রেকর্ড করুন।
- মাইক্রোফোন এবং সিস্টেম অডিও রেকর্ড করুন।
- Webcam ওভারলে (picture-in-picture), ৮টি স্ন্যাপ পজিশন, কাস্টম roundness, mirroring এবং shape অপশন।
- অটো বা ম্যানুয়াল জুম—depth, duration, easing এবং নিখুঁত পজিশন নিয়ন্ত্রণসহ; auto-zoom আপনার কাজের সাথে সাথে কার্সরকে অনুসরণ করে।
- কাস্টম কার্সর সাইজ, smoothing এবং ক্লিক ইফেক্ট—রেকর্ডিংয়ের পরেও পাথ স্মুথ করা যায়।
- ভয়েসওভারের জন্য অটোমেটিক ক্যাপশন—কোনো আপলোড ছাড়াই ডিভাইসের ভেতরেই (অফলাইনেও) ট্রান্সক্রাইব হয়; এডিটেবল ট্রান্সক্রিপ্ট থেকে সরাসরি ভিডিও কাট করা যায় এবং চাইলে সাবটাইটেল অনুবাদও করা যায়।
- AI এডিটিং অ্যাসিস্ট্যান্ট: চ্যাটে বলে দিলেই টাইমলাইনে কাট, জুম, স্পিড র‍্যাম্প, অ্যানোটেশন ও ক্যামেরা ফ্রেমিং প্রয়োগ হয়। নিজের API key ব্যবহার করুন (Claude, OpenAI, Gemini, Mistral, OpenRouter, MiniMax অথবা যেকোনো OpenAI-compatible endpoint); ডিফল্টভাবে কিছু চালু থাকে না।
- ওয়ালপেপার, সলিড কালার, গ্র্যাডিয়েন্ট অথবা নিজের ব্যাকগ্রাউন্ড ছবি।
- Motion blur।
- টাইমলাইনে crop, trim এবং আলাদা আলাদা সেগমেন্টে speed কন্ট্রোল।
- টেক্সট, তীর (arrow) ও ইমেজ অ্যানোটেশন, সাথে টেক্সট অ্যানিমেশন প্রিসেট।
- সহজে ট্রিম করার জন্য টাইমলাইন স্ন্যাপিং গাইড এবং অডিও ওয়েভফর্ম।
- কাস্টমাইজযোগ্য কিবোর্ড শর্টকাট।
- বিভিন্ন aspect ratio ও resolution-এ MP4 বা GIF এক্সপোর্ট—GPU-তে রেন্ডার ও এনকোড হয় (macOS-এ Metal, Windows-এ D3D11, Linux-এ Vulkan), সাথে অটোমেটিক CPU fallback।
- সমর্থিত অ্যাপ ভাষা: Arabic, Czech, English, Spanish, French, German, Italian, Japanese, Korean, Dutch, Persian, Polish, Portuguese (Brazil), Russian, Turkish, Vietnamese, Simplified Chinese এবং Traditional Chinese।

## Command-line interface (headless)

স্ক্রিপ্ট, CI এবং AI coding agent-এর জন্য OpenScreen-এ একটি CLI দেওয়া আছে: কোনো উইন্ডো খোলা ছাড়াই (headless) স্ক্রিন রেকর্ড করুন, প্রোগ্রামেটিকভাবে `.openscreen` প্রজেক্ট JSON এডিট করুন (জুম, অ্যানোটেশন, ট্রিম), এবং সম্পূর্ণ এক্সপোর্ট পাইপলাইনে MP4/GIF রেন্ডার করুন—`--json` দিলে NDJSON আউটপুট পাবেন।

```bash
openscreen record --duration 20 --project demo.openscreen --json
openscreen export demo.openscreen -o demo.mp4 --json
```

বিস্তারিত দেখুন [CLI reference](https://getopenscreen.com/docs/cli/) পেজে।

### আপনার AI agent দিয়েই ফিচারের ডেমো ভিডিও বানিয়ে নিন

আপনার AI agent-এ (Claude Code, Codex, Cursor…) নিচের লাইনটি পেস্ট করুন:

```text
Install the OpenScreen demo skill with `npx skills add getopenscreen/openscreen --skill openscreen-demo -y`, then follow it to add a video of this change to the PR.
```

স্কিলটি সবকিছু সেটআপ করে দেবে: না থাকলে আপনার অনুমতি নিয়ে OpenScreen ইনস্টল করবে, MCP server কানেক্ট করবে, তারপর নতুন সেশন খুলে *"continue the OpenScreen demo"* বলতে বলবে—একমাত্র এই ধাপটিই এজেন্ট নিজে করতে পারে না। Claude Code-এ নিজে করতে চাইলে নিচের দুটি কমান্ড চালান, যেখানে `<executable>` হলো আপনার সিস্টেমে অ্যাপটির executable পাথ ([কোথায় পাবেন দেখুন](https://getopenscreen.com/docs/cli/#running-the-cli)):

```bash
claude mcp add openscreen -- "<executable>" mcp
npx skills add getopenscreen/openscreen --skill openscreen-demo
```

এরপর শুধু বলুন: *"Add a video of this change to the PR."* এজেন্ট নিজেই স্টোরিবোর্ড প্ল্যান করবে, অ্যাপটি রেকর্ড করবে, OpenScreen-এর নিজস্ব এডিটিং টুল দিয়ে এডিট করবে, MP4 এক্সপোর্ট করবে, ফ্রেম বাই ফ্রেম চেক করবে এবং pull request-এ যুক্ত করে দেবে—যেখানে রিভিউয়াররা সরাসরি ভিডিওটি দেখতে পারবেন। আর লঞ্চ ডেমো বানাতে বললে X-এর জন্য পোস্ট ড্রাফট করবে, তবে আপনি হ্যাঁ না বলা পর্যন্ত পাবলিশ করবে না। Codex ও অন্যান্য ক্লায়েন্টের জন্য দেখুন [AI editing](https://getopenscreen.com/docs/ai-editing/#letting-an-agent-make-the-whole-video) পেজ।

## ইনস্টলেশন

নিচে প্রতিটি প্ল্যাটফর্মের জন্য রেকমেন্ডেড উপায় দেওয়া আছে। Windows-এ সেটি হলো Microsoft Store; বাকি প্ল্যাটফর্মে [GitHub Releases](https://github.com/getopenscreen/openscreen/releases) পেজের ইনস্টলার।

### সিস্টেম রিকোয়ারমেন্ট

- **Windows**: ন্যূনতম Windows 10 সংস্করণ 1903+ (build 18362), Intel 8th Gen / AMD Ryzen 2000 সিরিজ বা নতুন; রেকমেন্ডেড Windows 11 এবং Intel 12th Gen / Ryzen 4000 সিরিজ বা নতুন
- **macOS**: 13 (Ventura) বা পরবর্তী সংস্করণ — ক্যাপচারের জন্য ScreenCaptureKit-এ এটি প্রয়োজন
- **Linux**: native X11 ক্যাপচারের জন্য কোনো ScreenCast portal লাগে না; Wayland ক্যাপচারের জন্য `xdg-desktop-portal` ও PipeWire, এবং সিস্টেম অডিওর জন্য PipeWire প্রয়োজন; এগুলো না থাকলেও browser-capture fallback দিয়ে রেকর্ডিং চলবে, তবে ফিচার কিছুটা কম থাকবে ([প্ল্যাটফর্মের পার্থক্য](#platform-differences) দেখুন)
- **RAM**: ন্যূনতম 8 GB, রেকমেন্ডেড 16 GB

পুরোনো ইন্টিগ্রেটেড গ্রাফিক্সসহ সম্পূর্ণ টেবিল দেখুন [system requirements](https://getopenscreen.com/docs/installation#system-requirements) পেজে।

### macOS

[Homebrew](https://formulae.brew.sh/cask/openscreen) দিয়ে ইনস্টল করুন:

```bash
brew install --cask openscreen
```

অথবা [Releases page](https://github.com/getopenscreen/openscreen/releases) থেকে সরাসরি `.dmg` ইনস্টলার ডাউনলোড করে Applications ফোল্ডারে ড্র্যাগ করুন। 1.9.0 থেকে সব বিল্ড Developer ID সার্টিফিকেট দিয়ে সাইন করা এবং Apple-এর মাধ্যমে notarized, তাই Gatekeeper ব্লক করে না এবং কোনো টার্মিনাল কমান্ড লাগে না।

প্রথমবার ওপেন করার পর **System Settings > Privacy & Security**-তে গিয়ে OpenScreen-এর জন্য দুটি পারমিশন দিন: **Screen Recording** এবং **Accessibility**। দুটি চালু না করলে রেকর্ডিং শুরু হবে না।

> [!NOTE]
> **macOS 15 এবং তার পরের ভার্সনে মাঝে মাঝে আবার screen-recording পারমিশন চায়?** এটি macOS নিজেই সব থার্ড-পার্টি স্ক্রিন রেকর্ডারের ক্ষেত্রে করে—আপনার ইনস্টল বা আপডেটে কোনো সমস্যা হয়েছে এমন নয়। চাইলে আবার অনুমতি দিয়ে দিন।

> [!NOTE]
> **1.9.0-এর আগের ভার্সন থেকে আপগ্রেড করছেন?** আগের বিল্ডগুলোতে Developer ID সার্টিফিকেট ছিল না, আর macOS পারমিশনগুলো অ্যাপের সিগনেচারের সাথে মিলিয়ে রাখে—তাই আগের পারমিশন নতুন বিল্ডে কাজ করে না। অনুমতি দেওয়ার পরও রেকর্ড না হলে **System Settings > Privacy & Security** থেকে (Screen Recording এবং Accessibility—দুই জায়গা থেকেই) পুরোনো OpenScreen এন্ট্রিগুলো মুছে দিন, তারপর অ্যাপটি আবার চালু করে অনুমতি দিন।

> [!NOTE]
> **কোন উইন্ডো রেকর্ড করবেন বাছাই করার সাথে সাথে বা কাউন্টডাউন শুরু হলেই OpenScreen বন্ধ হয়ে যায়?** সাধারণত এমন কোনো ইউটিলিটি অ্যাপের কারণে হয় যা শেষ উইন্ডো বন্ধ হলেই অ্যাপ কুইট করে দেয়—যেমন [Vorssaint](https://github.com/vorssaint/vorssaint-utils)-এর **Quit on close** অপশন। এটি OpenScreen-এর ফ্লোটিং রেকর্ডিং বারকে মূল উইন্ডো হিসেবে ধরে না, তাই বার লুকালে বা সোর্স উইন্ডো বন্ধ হলেই OpenScreen বন্ধ করে দেয়। ওই ইউটিলিটির exception লিস্টে OpenScreen যোগ করুন অথবা অপশনটি বন্ধ করুন। কোন অ্যাপ OpenScreen বন্ধ করতে বলেছে তা চেক করার উপায় দেখুন [FAQ](https://getopenscreen.com/docs/faq#why-does-openscreen-quit-on-macos-when-i-choose-what-to-record) পেজে।

### Windows

**রেকমেন্ডেড — Microsoft Store**

[Microsoft Store থেকে OpenScreen ইনস্টল করুন](https://apps.microsoft.com/detail/9MXQ1HQJL5G5), অথবা টার্মিনাল থেকে:

```powershell
winget install --source msstore OpenScreen
```

সার্টিফিকেশনের সময় Microsoft নিজেই Store প্যাকেজ সাইন করে দেয়, তাই কোনো সিকিউরিটি ওয়ার্নিং ছাড়াই ইনস্টল হয় এবং নিজে নিজেই আপডেট হয়।

**বিকল্প — standalone installer**

[Releases page](https://github.com/getopenscreen/openscreen/releases) থেকে `.exe` ডাউনলোড করুন। x64 (`Openscreen.Setup.<version>-x64.exe`) এবং ARM64 (`Openscreen.Setup.<version>-arm64.exe`)—দুটোরই ইনস্টলার আছে; ARM64 ডিভাইসে x64 বিল্ড এমুলেশনে চলে এবং রেকর্ডিং ধীর হয়, তাই অবশ্যই ARM64 বিল্ড নিন। Microsoft Store ব্যবহার করতে না পারলে—যেমন Windows LTSC, অফিশিয়াল লক করা পিসি, অফলাইন ইনস্টল বা পুরোনো কোনো ভার্সন লাগলে—এই পদ্ধতি ব্যবহার করুন।

> [!NOTE]
> `.exe` ফাইলটি code-signed নয়, তাই Windows SmartScreen **"Windows protected your PC"** ও অজানা পাবলিশারের ওয়ার্নিং দেখাতে পারে। এগিয়ে যেতে **More info** → **Run anyway** ক্লিক করুন।
>
> এর মানে এই নয় যে ফাইলে সমস্যা আছে: unsigned ইনস্টলারের ক্ষেত্রে প্রতি নতুন ফাইলের জন্য SmartScreen-এর ট্রাস্ট আলাদাভাবে তৈরি হয়। এখানে সিগনেচার ভেরিফাই করার অপশন নেই। ভেরিফাইড ইনস্টল চাইলে উপরের Store বিল্ড ব্যবহার করুন; আর `.exe` ব্যবহার করলে শুধু এখানে লিংক করা অফিশিয়াল Releases পেজ থেকেই ডাউনলোড করুন।

> [!NOTE]
> **Windows 10-এ OpenScreen 2.0.0-এর রেকর্ডিং বারে ক্লিক করা যাচ্ছে না?** `setx OPENSCREEN_DISABLE_CONTENT_PROTECTION 1` চালিয়ে tray আইকন থেকে OpenScreen কুইট করুন, তারপর আবার চালু করুন। এতে বারটি আপনার রেকর্ডিংয়ে দেখা যেতে পারে। ফিক্স আসার পর এটি আগের অবস্থায় ফেরানোর উপায় দেখুন [FAQ](https://getopenscreen.com/docs/faq#why-cant-i-click-the-recording-bar-on-windows-10) পেজে।

### Linux

প্রতিটি ভার্সনের জন্য [Releases page](https://github.com/getopenscreen/openscreen/releases)-এ চারটি প্যাকেজ দেওয়া হয়। আপনার ডিস্ট্রো অনুযায়ী বেছে নিন:

**Debian / Ubuntu / Pop!_OS (`.deb`)**
```bash
sudo apt install ./Openscreen-Linux-*.deb
```

**Fedora / RHEL / CentOS (`.rpm`)**
```bash
sudo dnf install ./Openscreen-Linux-*.rpm
```

**Arch / Manjaro (`.pacman`)**
```bash
sudo pacman -U Openscreen-Linux-*.pacman
```

**যেকোনো ডিস্ট্রো (`.AppImage`)**
```bash
chmod +x Openscreen-Linux-*.AppImage
./Openscreen-Linux-*.AppImage
```

**NixOS / Nix (flake)**

ইনস্টল না করেই চালিয়ে দেখুন:
```bash
nix run github:getopenscreen/openscreen
```

ইউজার প্রোফাইলে ইনস্টল করুন:
```bash
nix profile install github:getopenscreen/openscreen
```

NixOS সিস্টেম কনফিগের জন্য (flake):
```nix
{
  inputs.openscreen.url = "github:getopenscreen/openscreen";

  outputs = { nixpkgs, openscreen, ... }: {
    nixosConfigurations.<host> = nixpkgs.lib.nixosSystem {
      modules = [
        openscreen.nixosModules.default
        { programs.openscreen.enable = true; }
      ];
    };
  };
}
```

Home Manager-এ একই `programs.openscreen.enable = true;` দিয়ে `openscreen.homeManagerModules.default` ব্যবহার করুন।

আপনার ডেস্কটপ এনভায়রনমেন্ট অনুযায়ী স্ক্রিন রেকর্ডিংয়ের পারমিশন দিতে হতে পারে।

**Sandbox error:** AppImage যদি "sandbox" এরর দেখিয়ে চালু না হয়, তাহলে `--no-sandbox` দিয়ে চালান:
```bash
./Openscreen-Linux-*.AppImage --no-sandbox
```

<a id="platform-differences"></a>
### প্ল্যাটফর্মের পার্থক্য

এডিটর ও এক্সপোর্টের সবকিছু macOS, Windows এবং Linux—তিনটিতেই এক: জুম, ব্যাকগ্রাউন্ড, motion blur, crop/trim/speed, blur region, অ্যানোটেশন, auto-captions, AI editing, প্রজেক্ট, এক্সপোর্ট এবং সব ভাষা। তিনটি প্ল্যাটফর্মই এখন native capture pipeline দিয়ে রেকর্ড করে; বাকি পার্থক্যগুলো আগের চেয়ে অনেক কম:

- **Native recording**: macOS (ScreenCaptureKit), Windows (Windows Graphics Capture) এবং Linux (ScreenCast portal-এর মাধ্যমে PipeWire, অথবা portal ছাড়া X11 ডেস্কটপে সরাসরি X11 ক্যাপচার)—সবগুলোই উন্নত মান ও পরিষ্কার উইন্ডো-লেভেল ক্যাপচারের জন্য native pipeline ব্যবহার করে। Linux-এ helper পাওয়া না গেলে browser pipeline অটোমেটিক fallback হিসেবে থাকে।
- **Custom cursors**: macOS ও Windows-এ আসল কার্সরের shape, type ও click ক্যাপচার হয়। X11-এ helper-টি `/dev/input`-এ অ্যাক্সেস ছাড়াই XFixes দিয়ে কার্সর শেপ এবং XInput2 দিয়ে মাউস বাটন ক্যাপচার করে। Wayland-এও portal-এর মাধ্যমে পজিশন ও শেপ পাওয়া যায়, তাই এডিটেবল কার্সর ওভারলে সেখানেও কাজ করে। ক্লিক ইফেক্ট Wayland-এও কাজ করে, তবে portal দিয়ে নয়—Wayland মাউস বাটনের জন্য কোনো portal দেয় না, তাই helper-টি `evdev` থেকে লেফট বাটন পড়ে। এর জন্য মাউসে read access দরকার: pointer device-এর udev rule (রেকমেন্ডেড) অথবা `input` গ্রুপ, সেটআপ দেখুন [Mouse clicks on Wayland](https://getopenscreen.com/docs/installation#mouse-clicks-on-wayland) পেজে। এটি ছাড়াও রেকর্ডিং ঠিকভাবে চলবে, শুধু প্রতিটি কার্সর স্যাম্পল সাধারণ move হিসেবে থাকবে।
- **Webcam**: প্রতিটি প্ল্যাটফর্ম স্ক্রিন রেকর্ডিংয়ের পাশে ওয়েবক্যামকে আলাদা ফাইল হিসেবে সেভ করে। Windows রেকর্ডিং helper-এ native ভাবে ক্যাপচার করে; macOS ও Linux অ্যাপের ভেতর থেকেই রেকর্ড করে। তিনটিতেই এটি picture-in-picture ওভারলে হিসেবে কাজ করে।
- **System audio** সাপোর্ট OS অনুযায়ী কিছুটা ভিন্ন:
  - **macOS**: সমর্থিত সব ভার্সনেই কাজ করে। macOS 14.2+ এ অডিও ক্যাপচারের পারমিশন চাইবে।
  - **Windows**: আলাদা সেটআপ ছাড়াই সরাসরি কাজ করে।
  - **Linux**: PipeWire লাগে (Ubuntu 22.04+, Fedora 34+ এ ডিফল্টভাবে থাকে)। পুরোনো PulseAudio-only সেটআপে সিস্টেম অডিও নাও আসতে পারে (মাইক্রোফোন কাজ করবে)।

## অফিশিয়াল লিংকসমূহ

এই রিপোজিটরিটি OpenScreen-এর কমিউনিটি-পরিচালিত ধারাবাহিক সংস্করণ।

অফিশিয়াল / বিশ্বস্ত লিংক:

* কমিউনিটি সংস্করণ: https://github.com/getopenscreen/openscreen
* অফিশিয়াল ওয়েবসাইট: https://getopenscreen.com
* Microsoft Store: https://apps.microsoft.com/detail/9MXQ1HQJL5G5
* Homebrew: `brew install --cask openscreen`
* মূল আর্কাইভ করা রিপোজিটরি: https://github.com/siddharthvaddem/openscreen (v1.5.0-এ থেমে গেছে, একইভাবে এর `siddharthvaddem/openscreen` Homebrew tap-ও)

নিরাপত্তার জন্য OpenScreen শুধু এই রিপোজিটরি থেকে লিংক করা অফিশিয়াল GitHub Releases, উপরের Microsoft Store লিস্টিং অথবা অফিশিয়াল Homebrew cask থেকেই ইনস্টল করুন। এখানে স্পষ্টভাবে উল্লেখ নেই এমন কোনো GitHub ফর্ক বা থার্ড-পার্টি ওয়েবসাইট এই প্রজেক্টের সাথে যুক্ত নয়। `getopenscreen/tap` নামে কোনো Homebrew tap নেই।

## কমিউনিটি

OpenScreen কমিউনিটি-চালিত একটি প্রজেক্ট। সাহায্য লাগলে, বাগ রিপোর্ট করতে চাইলে বা অন্য ইউজার ও কন্ট্রিবিউটরদের সাথে আড্ডা দিতে চাইলে:

- 💬 **Discord** — তাৎক্ষণিক সাহায্য, শোকেস ও আলোচনার জন্য [OpenScreen Discord-এ যোগ দিন](https://getopenscreen.com/discord)
- 🐞 **[GitHub Issues](https://github.com/getopenscreen/openscreen/issues)** — বাগ রিপোর্ট ও ফিচার রিকোয়েস্ট
- 🗺️ **[Roadmap](../../ROADMAP.md)** — সামনে কী কী আসছে দেখুন
- ❤️ **প্রজেক্টটি সাপোর্ট করুন** — [GitHub Sponsors](https://github.com/sponsors/EtienneLescot) অথবা [Ko-fi](https://ko-fi.com/etiennelescot)

## কন্ট্রিবিউটরস

OpenScreen-এ কন্ট্রিবিউট করা সবাইকে ধন্যবাদ!

[![Contributors](https://contrib.rocks/image?repo=getopenscreen/openscreen)](https://github.com/getopenscreen/openscreen/graphs/contributors)

Contributor image তৈরি করেছে [contrib.rocks](https://contrib.rocks)।

---

## লাইসেন্স

এই প্রজেক্টটি [MIT License](../../LICENSE)-এর অধীনে প্রকাশিত। এই সফটওয়্যার ব্যবহার করে আপনি সম্মত হচ্ছেন যে এটি ব্যবহারের ফলে উদ্ভূত কোনো সমস্যা, ক্ষতি বা দাবির জন্য লেখকগণ দায়ী নন।
