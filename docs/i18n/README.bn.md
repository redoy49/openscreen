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

<p align="center"><strong>আপনার AI agent-এ এক লাইন লিখেই ডেমো ভিডিও বানান:</strong></p>

```text
Install the OpenScreen demo skill with `npx skills add getopenscreen/openscreen --skill openscreen-demo -y`, then follow it to make a demo video of this feature.
```

<p align="center"><strong>স্ক্রিন রেকর্ড করে ঝকঝকে প্রোডাক্ট ডেমো ও টিউটোরিয়াল ভিডিও বানানোর ফ্রি, ওপেন-সোর্স ডেস্কটপ অ্যাপ।</strong></p>

<p align="center">
  <img src="../assets/demo.gif" alt="OpenScreen-এ রেকর্ডিং এডিট করা: এক ক্লিকে পুরো ভিডিওর স্টাইল বদলানো, ট্রান্সক্রিপ্ট থেকে একটি বাক্য মুছলে ভিডিও থেকেও সেটি কাটা পড়ে, আর এডিটরের এজেন্ট প্রতিটি ক্লিকে জুম যোগ করে" width="100%" />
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
> **এটি OpenScreen-এরই নতুন রিপোজিটরি।** [Siddharth Vaddem](https://github.com/siddharthvaddem) মূল প্রজেক্টটি বানিয়েছিলেন এবং v1.5.0-এর পর [আগের রিপোটি আর্কাইভ](https://github.com/siddharthvaddem/openscreen) করেন। তাঁর অনুমতি নিয়েই একই নামে ও একই MIT লাইসেন্সে কাজটা এখানে চলছে।

সাধারণ একটা স্ক্রিন রেকর্ডিং দিন, আর বের করুন সরাসরি পোস্ট করার মতো ভিডিও (X, Reddit, YouTube, ডক্স পেজ বা ল্যান্ডিং পেজের জন্য)। এই ধরনের অ্যাপ জনপ্রিয় করেছে Screen Studio; OpenScreen হলো সেই ক্যাটাগরির ওপেন-সোর্স বিকল্প, ক্লোন নয়।

ব্যক্তিগত বা বাণিজ্যিক, সব কাজেই **১০০% ফ্রি**। কোনো পেওয়াল নেই।

**বর্তমান অবস্থা।** OpenScreen এখনো অ্যাক্টিভ ডেভেলপমেন্টে আছে। মাঝে মাঝে ছোটখাটো বাগ বা ব্রেকিং চেঞ্জ (যেমন `.openscreen` ফরম্যাট বা CLI-তে) চোখে পড়তে পারে। কিছু ভাঙলে বা সমস্যা পেলে [issue খুলুন](https://github.com/getopenscreen/openscreen/issues)।

## মূল ফিচার
- নির্দিষ্ট একটা উইন্ডো বা পুরো স্ক্রিন রেকর্ড করুন।
- মাইক্রোফোন ও সিস্টেম অডিও রেকর্ড করুন।
- Webcam ওভারলে (picture-in-picture): ৮টি স্ন্যাপ পজিশন, কাস্টম roundness, mirroring এবং shape অপশন।
- অটো বা ম্যানুয়াল জুম: depth, duration, easing ও পজিশন ঠিক করা যায়। Auto-zoom আপনার কাজের সাথে সাথে কার্সর ফলো করে।
- কাস্টম কার্সর সাইজ, smoothing ও ক্লিক ইফেক্ট। রেকর্ডিং শেষেও কার্সরের পাথ স্মুথ করা যায়।
- ভয়েসওভারের জন্য অটোমেটিক ক্যাপশন: কোনো আপলোড ছাড়াই ডিভাইসে (অফলাইনেও) ট্রান্সক্রাইব হয়। ট্রান্সক্রিপ্ট থেকে লাইন কাটলে ভিডিও থেকেও কেটে যায়, আর চাইলে সাবটাইটেল অনুবাদও করতে পারবেন।
- AI এডিটিং অ্যাসিস্ট্যান্ট: চ্যাটে বলে দিলেই টাইমলাইনে কাট, জুম, স্পিড র‍্যাম্প, অ্যানোটেশন ও ক্যামেরা ফ্রেমিং হয়ে যায়। নিজের API key ব্যবহার করতে হবে (Claude, OpenAI, Gemini, Mistral, OpenRouter, MiniMax বা যেকোনো OpenAI-compatible endpoint)। ডিফল্টভাবে কিছু চালু থাকে না।
- ওয়ালপেপার, সলিড কালার, গ্র্যাডিয়েন্ট বা নিজের ব্যাকগ্রাউন্ড ছবি।
- Motion blur।
- টাইমলাইনে crop, trim এবং প্রতি সেগমেন্টে আলাদা speed কন্ট্রোল।
- টেক্সট, অ্যারো ও ইমেজ অ্যানোটেশন, সাথে টেক্সট অ্যানিমেশন প্রিসেট।
- সহজে ট্রিম করার জন্য টাইমলাইন স্ন্যাপিং গাইড ও অডিও ওয়েভফর্ম।
- কাস্টম কিবোর্ড শর্টকাট।
- নানা aspect ratio ও resolution-এ MP4 বা GIF এক্সপোর্ট। GPU-তে রেন্ডার ও এনকোড হয় (macOS-এ Metal, Windows-এ D3D11, Linux-এ Vulkan), আর দরকার হলে নিজেই CPU fallback-এ চলে যায়।
- অ্যাপের ভাষা: Arabic, Czech, English, Spanish, French, German, Italian, Japanese, Korean, Dutch, Persian, Polish, Portuguese (Brazil), Russian, Turkish, Vietnamese, Simplified Chinese এবং Traditional Chinese।

## Command-line interface (headless)

স্ক্রিপ্ট, CI বা AI coding agent-এর জন্য OpenScreen-এর একটি CLI আছে। কোনো উইন্ডো খোলা ছাড়াই স্ক্রিন রেকর্ড করুন, স্ক্রিপ্ট দিয়ে `.openscreen` প্রজেক্ট JSON এডিট করুন (জুম, অ্যানোটেশন, ট্রিম), আর পুরো এক্সপোর্ট পাইপলাইনে MP4/GIF রেন্ডার করুন। `--json` দিলে আউটপুট পাবেন NDJSON ফরম্যাটে।

```bash
openscreen record --duration 20 --project demo.openscreen --json
openscreen export demo.openscreen -o demo.mp4 --json
```

বিস্তারিত দেখুন [CLI reference](https://getopenscreen.com/docs/cli/) পেজে।

### AI agent দিয়েই ফিচারের ডেমো ভিডিও বানিয়ে নিন

আপনার AI agent-এ (Claude Code, Codex, Cursor…) এই লাইনটা পেস্ট করুন:

```text
Install the OpenScreen demo skill with `npx skills add getopenscreen/openscreen --skill openscreen-demo -y`, then follow it to add a video of this change to the PR.
```

স্কিলটি নিজেই সেটআপ করে দেবে: অ্যাপ না থাকলে আপনার অনুমতি নিয়ে ইনস্টল করবে, MCP server কানেক্ট করবে, তারপর নতুন সেশন খুলে *"continue the OpenScreen demo"* বলতে বলবে। এই একটা কাজই এজেন্ট নিজে করতে পারে না। Claude Code-এ হাতে করতে চাইলে নিচের দুটি কমান্ড চালান, যেখানে `<executable>` হলো আপনার পিসিতে অ্যাপের executable পাথ ([কোথায় পাবেন দেখুন](https://getopenscreen.com/docs/cli/#running-the-cli)):

```bash
claude mcp add openscreen -- "<executable>" mcp
npx skills add getopenscreen/openscreen --skill openscreen-demo
```

এরপর শুধু বলুন: *"Add a video of this change to the PR."* এজেন্ট স্টোরিবোর্ড সাজাবে, অ্যাপ রেকর্ড করবে, OpenScreen-এর এডিটিং টুল দিয়ে এডিট করবে, MP4 এক্সপোর্ট করবে, ফ্রেম বাই ফ্রেম চেক করে pull request-এ জুড়ে দেবে। রিভিউয়াররা ওখানেই ভিডিওটা দেখতে পারবেন। লঞ্চ ডেমো চাইলে X-এর জন্য পোস্টও লিখে দেবে, তবে আপনি না বললে পাবলিশ করবে না। Codex ও অন্য ক্লায়েন্টের জন্য দেখুন [AI editing](https://getopenscreen.com/docs/ai-editing/#letting-an-agent-make-the-whole-video) পেজ।

## ইনস্টলেশন

নিচে প্রতিটি অপারেটিং সিস্টেমের জন্য রেকমেন্ডেড উপায় দেওয়া আছে। Windows-এ Microsoft Store থেকে নেওয়াই ভালো; বাকিগুলোতে [GitHub Releases](https://github.com/getopenscreen/openscreen/releases) থেকে ইনস্টলার।

### সিস্টেম রিকোয়ারমেন্ট

- **Windows**: ন্যূনতম Windows 10 সংস্করণ 1903+ (build 18362), Intel 8th Gen / AMD Ryzen 2000 বা নতুন। ভালো পারফরম্যান্সের জন্য Windows 11 এবং Intel 12th Gen / Ryzen 4000 বা নতুন।
- **macOS**: 13 (Ventura) বা নতুন (ক্যাপচারের জন্য ScreenCaptureKit-এ এটা লাগে)।
- **Linux**: native X11 ক্যাপচারে ScreenCast portal লাগে না। Wayland ক্যাপচারের জন্য `xdg-desktop-portal` ও PipeWire, আর সিস্টেম অডিওর জন্য PipeWire লাগবে। এগুলো না থাকলে browser-capture fallback-এ রেকর্ড হবে, তবে কিছু ফিচার কম পাবেন ([প্ল্যাটফর্মের পার্থক্য](#platform-differences) দেখুন)।
- **RAM**: কমপক্ষে 8 GB (16 GB হলে ভালো)।

পুরোনো ইন্টিগ্রেটেড গ্রাফিক্সসহ পুরো তালিকা দেখুন [system requirements](https://getopenscreen.com/docs/installation#system-requirements) পেজে।

### macOS

[Homebrew](https://formulae.brew.sh/cask/openscreen) দিয়ে ইনস্টল করুন:

```bash
brew install --cask openscreen
```

অথবা [Releases page](https://github.com/getopenscreen/openscreen/releases) থেকে `.dmg` ডাউনলোড করে Applications ফোল্ডারে ড্র্যাগ করুন। 1.9.0 থেকে সব বিল্ড Developer ID সার্টিফিকেট দিয়ে সাইন ও Apple notarized। তাই Gatekeeper আটকায় না, টার্মিনালেও কিছু চালাতে হয় না।

প্রথমবার চালানোর পর **System Settings > Privacy & Security**-তে গিয়ে OpenScreen-কে দুটি পারমিশন দিন: **Screen Recording** এবং **Accessibility**। এগুলো ছাড়া রেকর্ডিং শুরু হবে না।

> [!NOTE]
> **macOS 15 বা পরের ভার্সনে মাঝে মাঝে আবার screen-recording পারমিশন চায়?** macOS নিজেই সব থার্ড-পার্টি স্ক্রিন রেকর্ডারের কাছে এটা আবার চায়। ইনস্টল বা আপডেটে কোনো সমস্যা হয়নি; চাইলে আবার দিয়ে দিন।

> [!NOTE]
> **1.9.0-এর আগের ভার্সন থেকে আপগ্রেড করছেন?** পুরোনো বিল্ডগুলো Developer ID দিয়ে সাইন করা ছিল না। macOS পারমিশনগুলো সিগনেচারের সাথে মিলিয়ে রাখে বলে আগের অনুমতি নতুন বিল্ডে কাজ করে না। অনুমতি দেওয়ার পরও রেকর্ড না হলে **System Settings > Privacy & Security** (Screen Recording ও Accessibility দুটো থেকেই) পুরোনো OpenScreen এন্ট্রিগুলো মুছে দিন, তারপর অ্যাপ আবার খুলে নতুন করে অনুমতি দিন।

> [!NOTE]
> **রেকর্ড করার উইন্ডো বাছাই করার পরই বা কাউন্টডাউন শুরু হলে OpenScreen বন্ধ হয়ে যায়?** সাধারণত এমন কোনো ইউটিলিটি অ্যাপের কারণে এটা হয়, যেটা শেষ উইন্ডো বন্ধ হলেই অ্যাপ কুইট করে দেয় (যেমন [Vorssaint](https://github.com/vorssaint/vorssaint-utils)-এর **Quit on close** অপশন)। ওটা OpenScreen-এর ফ্লোটিং রেকর্ডিং বারকে উইন্ডো হিসেবে গোনে না, তাই বার লুকালে বা সোর্স উইন্ডো বন্ধ হলেই অ্যাপ বন্ধ করে দেয়। ওই ইউটিলিটির exception লিস্টে OpenScreen যোগ করুন, নাহলে অপশনটা বন্ধ রাখুন। কোন অ্যাপ OpenScreen বন্ধ করছে তা বোঝার উপায় দেখুন [FAQ](https://getopenscreen.com/docs/faq#why-does-openscreen-quit-on-macos-when-i-choose-what-to-record) পেজে।

### Windows

**রেকমেন্ডেড: Microsoft Store**

[Microsoft Store থেকে OpenScreen ইনস্টল করুন](https://apps.microsoft.com/detail/9MXQ1HQJL5G5), অথবা টার্মিনাল থেকে:

```powershell
winget install --source msstore OpenScreen
```

সার্টিফিকেশনের সময় Microsoft নিজেই প্যাকেজটা সাইন করে দেয়। তাই কোনো সিকিউরিটি ওয়ার্নিং ছাড়াই ইনস্টল হয় এবং নিজেই আপডেট হয়।

**বিকল্প: standalone installer**

[Releases page](https://github.com/getopenscreen/openscreen/releases) থেকে `.exe` ডাউনলোড করুন। x64 (`Openscreen.Setup.<version>-x64.exe`) এবং ARM64 (`Openscreen.Setup.<version>-arm64.exe`) দুটোই আছে। ARM64 পিসিতে x64 বিল্ড এমুলেশনে চলে এবং রেকর্ড ধীর হয়, তাই ARM64 বিল্ডই নিন। Microsoft Store ব্যবহার করতে না পারলে (যেমন Windows LTSC, অফিসের লক করা পিসি, অফলাইন ইনস্টল বা নির্দিষ্ট পুরোনো ভার্সন লাগলে) এই `.exe` নিন।

> [!NOTE]
> `.exe` ফাইলটি code-signed নয়, তাই Windows SmartScreen **"Windows protected your PC"** ও অজানা পাবলিশারের ওয়ার্নিং দেখায়। এগোতে **More info** → **Run anyway** ক্লিক করুন।
>
> এর মানে ফাইলে সমস্যা আছে এমন নয়: unsigned ইনস্টলারের প্রতিটা নতুন বিল্ডের জন্য SmartScreen ট্রাস্ট নতুন করে তৈরি হয়। এখানে সিগনেচার চেক করার অপশন নেই। ভেরিফাইড বিল্ড চাইলে উপরের Store ভার্সন নিন; আর `.exe` নিলে শুধু এখানে লিংক করা অফিশিয়াল Releases পেজ থেকেই নামান।

> [!NOTE]
> **Windows 10-এ OpenScreen 2.0.0-এর রেকর্ডিং বারে ক্লিক করা যাচ্ছে না?** `setx OPENSCREEN_DISABLE_CONTENT_PROTECTION 1` চালিয়ে tray আইকন থেকে OpenScreen বন্ধ করুন, তারপর আবার চালু করুন। এতে বারটি রেকর্ডিংয়ে দেখা যেতে পারে। ফিক্স এলে আগের অবস্থায় ফেরানোর উপায় দেখুন [FAQ](https://getopenscreen.com/docs/faq#why-cant-i-click-the-recording-bar-on-windows-10) পেজে।

### Linux

প্রতিটি ভার্সনের জন্য [Releases page](https://github.com/getopenscreen/openscreen/releases)-এ চারটি প্যাকেজ থাকে। আপনার ডিস্ট্রো অনুযায়ী বেছে নিন:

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

আপনার ডেস্কটপ এনভায়রনমেন্ট অনুযায়ী স্ক্রিন রেকর্ডিং পারমিশন দিতে হতে পারে।

**Sandbox error:** AppImage যদি "sandbox" এরর দেখিয়ে না খোলে, তবে `--no-sandbox` দিয়ে চালান:
```bash
./Openscreen-Linux-*.AppImage --no-sandbox
```

<a id="platform-differences"></a>
### প্ল্যাটফর্মের পার্থক্য

এডিটর ও এক্সপোর্টের সব ফিচার macOS, Windows ও Linux-এ এক: জুম, ব্যাকগ্রাউন্ড, motion blur, crop/trim/speed, blur region, অ্যানোটেশন, auto-captions, AI editing, প্রজেক্ট, এক্সপোর্ট এবং সব ভাষা। তিনটাই এখন native capture pipeline দিয়ে রেকর্ড করে; পার্থক্য বলতে অল্প কয়েকটাই:

- **Native recording**: macOS (ScreenCaptureKit), Windows (Windows Graphics Capture) আর Linux (ScreenCast portal-এর মাধ্যমে PipeWire, অথবা portal ছাড়া X11 ডেস্কটপে সরাসরি X11 ক্যাপচার) ভালো কোয়ালিটি ও পরিষ্কার উইন্ডো ক্যাপচারের জন্য native pipeline ব্যবহার করে। Linux-এ helper না পেলে browser pipeline অটোমেটিক fallback হিসেবে চলে।
- **Custom cursors**: macOS ও Windows-এ আসল কার্সরের shape, type ও click ক্যাপচার হয়। X11-এ helper-টি `/dev/input` অ্যাক্সেস ছাড়াই XFixes দিয়ে শেপ ও XInput2 দিয়ে মাউস বাটন ধরে। Wayland-এও portal দিয়ে পজিশন ও শেপ পাওয়া যায়, তাই এডিটেবল কার্সর ওভারলে সেখানেও কাজ করে। ক্লিক ইফেক্টও চলে, তবে portal দিয়ে নয় (Wayland মাউস বাটনের কোনো portal দেয় না)। তাই helper-টি `evdev` থেকে লেফট বাটন পড়ে, যার জন্য মাউসে read access দরকার: pointer device-এর udev rule (ভালো উপায়) অথবা `input` গ্রুপ। সেটআপ দেখুন [Mouse clicks on Wayland](https://getopenscreen.com/docs/installation#mouse-clicks-on-wayland) পেজে। এটা না থাকলেও রেকর্ডিং হবে, শুধু কার্সর স্যাম্পলগুলো সাধারণ move হিসেবে থাকবে।
- **Webcam**: সব প্ল্যাটফর্মেই স্ক্রিন রেকর্ডিংয়ের পাশে ওয়েবক্যাম আলাদা ফাইল হিসেবে সেভ হয়। Windows রেকর্ডিং helper-এ native ভাবে ক্যাপচার করে; macOS ও Linux অ্যাপের ভেতরেই রেকর্ড করে। তিনটাতেই picture-in-picture ওভারলে হিসেবে কাজ করে।
- **System audio** সাপোর্ট OS ভেদে আলাদা:
  - **macOS**: সমর্থিত সব ভার্সনেই কাজ করে। macOS 14.2+ এ অডিও ক্যাপচারের পারমিশন চাইবে।
  - **Windows**: কোনো আলাদা সেটআপ ছাড়াই কাজ করে।
  - **Linux**: PipeWire লাগে (Ubuntu 22.04+, Fedora 34+ এ ডিফল্ট)। পুরোনো PulseAudio-only সেটআপে সিস্টেম অডিও নাও আসতে পারে (মাইক কাজ করবে)।

## অফিশিয়াল লিংক

এটি OpenScreen-এর কমিউনিটি-চালিত বর্তমান রিপোজিটরি।

অফিশিয়াল ও বিশ্বস্ত লিংক:

* কমিউনিটি রিপোজিটরি: https://github.com/getopenscreen/openscreen
* অফিশিয়াল ওয়েবসাইট: https://getopenscreen.com
* Microsoft Store: https://apps.microsoft.com/detail/9MXQ1HQJL5G5
* Homebrew: `brew install --cask openscreen`
* আগের আর্কাইভ করা রিপোজিটরি: https://github.com/siddharthvaddem/openscreen (v1.5.0-এ থেমে গেছে, একইভাবে এর `siddharthvaddem/openscreen` Homebrew tap-ও)

নিরাপত্তার জন্য OpenScreen শুধু এখানে দেওয়া অফিশিয়াল GitHub Releases, উপরের Microsoft Store পেজ বা অফিশিয়াল Homebrew cask থেকেই ইনস্টল করুন। স্পষ্টভাবে উল্লেখ নেই এমন কোনো GitHub ফর্ক বা থার্ড-পার্টি সাইট এই প্রজেক্টের সাথে যুক্ত নয়। `getopenscreen/tap` নামে কোনো Homebrew tap নেই।

## কমিউনিটি

OpenScreen কমিউনিটি-চালিত প্রজেক্ট। সাহায্য লাগলে, বাগ রিপোর্ট করতে বা অন্যদের সাথে কথা বলতে চাইলে:

- 💬 **Discord** — সরাসরি সাহায্য, শোকেস ও আড্ডার জন্য [OpenScreen Discord-এ যোগ দিন](https://getopenscreen.com/discord)
- 🐞 **[GitHub Issues](https://github.com/getopenscreen/openscreen/issues)** — বাগ রিপোর্ট ও ফিচার রিকোয়েস্ট
- 🗺️ **[Roadmap](../../ROADMAP.md)** — সামনে কী আসছে দেখুন
- ❤️ **সাপোর্ট করুন** — [GitHub Sponsors](https://github.com/sponsors/EtienneLescot) অথবা [Ko-fi](https://ko-fi.com/etiennelescot)

## কন্ট্রিবিউটররা

OpenScreen-এ কন্ট্রিবিউট করা সবাইকে ধন্যবাদ!

[![Contributors](https://contrib.rocks/image?repo=getopenscreen/openscreen)](https://github.com/getopenscreen/openscreen/graphs/contributors)

Contributor image তৈরি করেছে [contrib.rocks](https://contrib.rocks)।

---

## লাইসেন্স

এই প্রজেক্টটি [MIT License](../../LICENSE)-এর অধীনে। এই সফটওয়্যার ব্যবহারে কোনো সমস্যা, ক্ষতি বা দাবি তৈরি হলে তার জন্য লেখকরা দায়ী থাকবেন না।
