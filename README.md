# Moonlight 120Hz for Apple TV

**v0.3.1 public beta — unsigned IPA and source release**

An unofficial fork of [Moonlight iOS/tvOS](https://github.com/moonlight-stream/moonlight-ios) that enables experimental 120 Hz HDMI output for game streaming on compatible Apple TV 4K hardware. No jailbreak is required. This is not an official Moonlight or Apple release.

## Features

- 1080p and 1440p at 120 FPS, subject to the available HDMI modes.
- Automatic display-mode selection and restoration when leaving the stream normally or backgrounding the app.
- Existing Moonlight statistics toggle, with additional HDMI resolution/refresh, host HDR, estimated presentation FPS, local frame drops and thermal-state diagnostics.
- Experimental HDR10 switching when the host enters or leaves HDR.
- tvOS 27 scene lifecycle compatibility.

## Test results and compatibility

| Item | Observed on the development setup |
| --- | --- |
| Apple TV | Apple TV 4K (3rd generation, A15) |
| tvOS | 27.2.1 |
| TV | Samsung The Frame (2020) |
| Host | Vibepollo on Windows |
| Game | Red Dead Redemption 2, DirectX 12 |
| Stream | 2560 × 1440, 120 FPS, HEVC SDR |
| Active HDMI mode (tvOS readback) | 2560 × 1440, 120 Hz, SDR |
| Incoming video / estimated presentation | 120.00 / 119.7 FPS in a gameplay sample |
| Network losses / average network latency | 0.00% / 1 ms in that sample (Wired Ethernet) |
| Thermal test | Approximately 20 minutes without observed thermal problems |

Normal disconnect and Home/background restoration were reported working after the v0.3.1 fix. The mode selector also implements 1080p120; broader independent validation is welcome. These are development observations from one setup, not guaranteed benchmarks. Presentation metrics are estimates from the video renderer, not measurements of unique frames at the TV panel. The HDMI mode is read from tvOS rather than independently measured by the TV. Other Apple TV models, TV models, host configurations and firmware versions need testing. 4K120 is not implemented.

## Requirements

- An Apple TV 4K and an HDMI display that exposes a compatible 120 Hz mode; enable the TV's enhanced HDMI setting if necessary.
- A Mac with Xcode and the tvOS SDK installed. The development setup used the tvOS 27 SDK.
- An Apple account for local code signing and a paired Apple TV. A free Personal Team can work; short-lived provisioning may require periodic reinstallation.
- A compatible streaming host (upstream Moonlight supports Sunshine; this fork was tested with Vibepollo), and a game controller for playing.

## Installation

### Option A — Sideload the precompiled IPA

No source compilation or jailbreak is required.

1. Download the unsigned tvOS IPA from the
   [Releases page](https://github.com/lajoerkk/moonlight-120hz/releases/tag/v0.3.1-beta.1).
2. Download and install [Sideloadly](https://sideloadly.io/) on your Mac.
3. Connect your Mac and Apple TV to the same local network.
4. On Apple TV, navigate to Settings → Remotes and Devices →
   Remote App and Devices.
5. Open Sideloadly and pair with your Apple TV if necessary.
6. Select your Apple TV and load the downloaded IPA.
7. Enter your Apple Account details.
8. Set a unique bundle identifier under Advanced Options,
   for example `com.local.moonlight120`.
9. Click Start to sign and install the application.
10. Enable Developer Mode if prompted.
11. Launch Moonlight 120Hz and pair with your streaming host.

#### Signing and expiration

- The IPA is distributed unsigned.
- Free Apple developer accounts require renewal every 7 days.
- Paid developer accounts generally support provisioning
  for up to one year.
- Use the same signing account and bundle identifier when
  renewing to preserve your existing settings and pairing.
- There is no jailbreak requirement.

IPA sideloading is experimental. If installation fails,
use the Xcode method below.

### Option B — Build from source using Xcode

1. Install Xcode, open it and install tvOS platform support. Sign in under **Xcode → Settings → Accounts**.
2. In this GitHub fork, use **Code** to copy the HTTPS clone URL. In Terminal, run the following, replacing the example URL with the copied URL:

   ```sh
   git clone --recursive --branch v0.3.1-beta.1 https://github.com/lajoerkk/moonlight-120hz.git Moonlight120Hz
   cd Moonlight120Hz
   open Moonlight.xcodeproj
   ```

   If the repository has a different name, use its actual URL. If you already cloned it without submodules, run `git submodule update --init --recursive`.
3. Keep your Mac and Apple TV on the same local network. On Apple TV open **Settings → Remotes and Devices → Remote App and Devices**. In Xcode use **Device Hub** (or **Window → Devices and Simulators** in older versions) to pair with the code displayed on the TV. Enable Developer Mode if prompted.
4. Select the **Moonlight TV** target in Xcode. In **Signing & Capabilities**, enable automatic signing if needed, select your Personal Team and choose a unique bundle identifier. Keep these changes local. Use the same identifier for later reinstallations to retain settings when possible.
5. Choose the **Moonlight TV** scheme, then your physical Apple TV as the run destination. Build and run with Command-R. If LLDB reports an attach failure, try **Product → Scheme → Edit Scheme → Run → Info → Debug executable** off, and run again.
6. Launch **Moonlight 120Hz**, pair with your host and grant the client the streaming and input permissions it needs. In Vibepollo, these are configured per client under **Clients → Edit**. Do not grant unrelated permissions unnecessarily.

## Recommended first stream

| Setting | Value |
| --- | --- |
| Resolution | 2560 × 1440 |
| Frame rate | 120 FPS |
| Bitrate | 50 Mbps initially |
| Codec | HEVC |
| HDR | Off |
| Frame pacing | Lowest Latency |
| Statistics Overlay | On while testing |
| Apple TV Match Frame Rate / Match Dynamic Range | Off during initial testing |
| Apple TV normal format | A known-good 4K 60 Hz mode |

Use a wired network if practical. The host needs to provide a 120 FPS stream and a suitable desktop resolution. In the tested RDR2 setup, switching from Vulkan to DirectX 12 made 1440p selectable. This is a host/game workaround, not a requirement for all games.

## Known limitations and recovery

- **HDR is experimental.** Although the development setup negotiated HEVC Main 10 HDR and 1440p120 HDR10 output, a later HDR session dropped to about 18 FPS and had controller problems. SDR worked again after disabling HDR. Keep HDR off for everyday use until this is resolved.
- **Thermals need more testing.** The app reports Apple's coarse thermal state, not actual temperature. Stop the stream if the device reports serious or critical thermal stress. Do not treat 20 minutes of successful streaming as a long-term safety guarantee.
- **Private API:** the workaround uses undocumented QuartzCore `CADisplay` functionality. Apple can change or remove it in future tvOS releases. Unsupported HDMI modes may be rejected.
- **Recovery:** restoration worked on normal exit and backgrounding in development testing, but cannot be guaranteed following a crash, force-quit, or suspension. If output stays at 120 Hz, use Apple TV **Settings → Video and Audio → Format** to select a known-good 60 Hz mode; switch to another supported format and back if necessary, or restart Apple TV. If the screen is black, use Apple's display-resolution recovery procedure (hold Back/Menu and Volume Down for five seconds on a compatible remote). Restore a known-good mode before starting a new stream.
- This is a tvOS-focused beta. Other upstream features and platforms have not been comprehensively regression-tested.

## Reporting issues

Please include the release version, Apple TV generation, tvOS version, TV model, host software/version, stream resolution/FPS/codec, whether HDR was enabled, and whether the issue occurs at 60 FPS too. For display restoration, describe exactly how the stream was exited. Include the diagnostics overlay if possible; redact host identifiers, credentials, IP addresses and personal information. For thermal tests, include duration and observed thermal states. Report fork-specific issues to this fork rather than upstream Moonlight.

## Credits and license

- [Moonlight](https://github.com/moonlight-stream/moonlight-ios) and its contributors: the original streaming client and foundation for this fork.
- [Lacrowx/OpenNOW](https://github.com/Lacrowx/OpenNOW): inspiration for the private HDMI mode-switching approach.
- [bartleman, Moonlight PR #719](https://github.com/moonlight-stream/moonlight-ios/pull/719): tvOS 27 `UIScene` lifecycle compatibility.

This fork retains upstream copyright notices and the GNU GPL v3 license in [LICENSE.txt](LICENSE.txt). Changes for this fork were made in December 2026. Other included components remain subject to their respective licenses. The project is independent and is not affiliated with or endorsed by Apple, NVIDIA or the official Moonlight project.
