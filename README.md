
# Moonlight 120Hz for Apple TV

**v0.3.1 public beta — unsigned IPA and source release**

An unofficial fork of [Moonlight iOS/tvOS](https://github.com/moonlight-stream/moonlight-ios) that enables experimental 120 Hz HDMI output for game streaming on compatible Apple TV 4K hardware.

No jailbreak is required. This is not an official Moonlight or Apple release.

## Wait, what? Apple TV supports 120Hz?!

**Yes.** While Apple officially supports up to 60Hz output, tvOS exposes undocumented 1080p and 1440p 120Hz display modes through its private CADisplay API. This fork bypasses Moonlight's standard 60 FPS limiter and uses this API to automatically switch the Apple TV's HDMI output to 120Hz when streaming, restoring the original display mode upon disconnecting.

No jailbreak, hardware modifications or custom firmware are required. However, since this relies on undocumented APIs, future tvOS updates could break the functionality. Compatibility with other Apple TV generations remains to be verified.

## Features

- 1080p and 1440p at 120 FPS, subject to available HDMI modes.
- Automatic HDMI display-mode selection and restoration on normal disconnect or backgrounding.
- Optional statistics overlay with HDMI resolution and refresh rate, host HDR status, estimated presentation FPS, local frame drops and thermal-state diagnostics.
- Experimental HDR10 support.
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
| Incoming video / estimated presentation | 120.00 / 119.7 FPS |
| Network frame loss | 0.00% |
| Average network latency | 1 ms (wired Ethernet) |
| Thermal test | Approximately 20 minutes without observed thermal problems |

Normal disconnect and Home/background restoration were reported working after the v0.3.1 fix.

The mode selector also implements 1080p120. Further testing on different Apple TV generations, televisions, host configurations and firmware versions is welcome.

These results represent observations from one development setup, not guaranteed performance benchmarks. Presentation FPS is estimated using video renderer metrics, while the active HDMI mode is read from tvOS rather than independently measured by the television.

**4K120 is not supported.**

## Requirements

- An Apple TV 4K connected to a display that supports 1080p or 1440p at 120 Hz.
- A compatible HDMI cable and TV input. Enable enhanced HDMI settings if necessary.
- A Windows, macOS or Linux computer with a compatible Apple TV sideloading tool.
- A Mac with Xcode and the tvOS SDK if building from source. The development setup used the tvOS 27 SDK.
- An Apple Account for application signing.
- A compatible streaming host, such as Sunshine or an Apollo-derived host. This fork was tested with Vibepollo.
- A compatible game controller.

A wired network connection is recommended.

## Installation

### Option A — Sideload the precompiled IPA

No source compilation or jailbreak is required.

Download the unsigned tvOS IPA from the [Releases page](https://github.com/lajoerkk/moonlight-120hz/releases/tag/v0.3.1-beta.1).

#### Sideloading tools

| Tool | Platform |
| --- | --- |
| [Sideloadly](https://sideloadly.io/) | macOS |
| [ATVLoadly](https://github.com/bitxeno/atvloadly) | Windows, macOS, Linux/OpenWrt (Docker) |

**Note:** Sideloadly is also available for Windows, but according to its [official FAQ](https://sideloadly.io/faq), wireless sideloading to portless Apple TV models requires macOS. Windows users should try ATVLoadly instead.

ATVLoadly also supports automatic app refresh.

#### macOS — Sideloadly

1. Download and install [Sideloadly](https://sideloadly.io/).
2. Connect your Mac and Apple TV to the same local network.
3. On Apple TV, open **Settings → Remotes and Devices → Remote App and Devices**.
4. Keep this screen open while pairing with Sideloadly.
5. Select your Apple TV in Sideloadly.
6. Import the downloaded IPA.
7. Enter your Apple Account details.
8. Set a unique bundle identifier under Advanced Options, for example `com.local.moonlight120`.
9. Click Start to sign and install the application.
10. Enable Developer Mode on Apple TV if prompted.
11. Launch Moonlight 120Hz and pair with your streaming host.

#### Windows, macOS or Linux — ATVLoadly

1. Download [ATVLoadly](https://github.com/bitxeno/atvloadly/releases) for Windows or macOS. Linux users can follow the Docker installation instructions in the [ATVLoadly repository](https://github.com/bitxeno/atvloadly).
2. Connect your computer and Apple TV to the same local network.
3. On Apple TV, open **Settings → Remotes and Devices → Remote App and Devices**.
4. Open ATVLoadly and pair with your Apple TV.
5. Select your paired Apple TV and import the downloaded IPA.
6. Follow ATVLoadly's instructions to sign and install the application using your own Apple Account. A separate account dedicated to sideloading is recommended by the ATVLoadly developers.
7. Enable Developer Mode if prompted.
8. Launch Moonlight 120Hz and pair with your streaming host.

Refer to the respective sideloading tool's documentation for additional setup and troubleshooting.

ATVLoadly installation has not yet been independently validated with this fork. Feedback from Windows and Linux users is welcome.

#### Signing and expiration

- The IPA is distributed unsigned and must be signed before installation.
- Free Apple developer accounts generally require signing renewal every 7 days.
- Paid Apple Developer accounts can provide provisioning validity of up to one year.
- Compatible sideloading tools may support automatic signing renewal.
- Use the same signing account and bundle identifier when renewing or updating the app to preserve existing settings and pairing where possible.
- Install updates over the existing application instead of deleting it first.

IPA sideloading remains experimental. If installation fails, building from source using Xcode is the verified installation method.

### Option B — Build from source using Xcode (macOS only)

1. Install Xcode and the tvOS SDK.
2. Sign in with your Apple Account under **Xcode → Settings → Accounts**.
3. Open Terminal and clone the repository:

   ```sh
   git clone --recursive --branch v0.3.1-beta.1 https://github.com/lajoerkk/moonlight-120hz.git Moonlight120Hz
   cd Moonlight120Hz
   open Moonlight.xcodeproj
   ```

   If you already cloned the repository without submodules, run:

   ```sh
   git submodule update --init --recursive
   ```

4. Connect your Mac and Apple TV to the same local network.
5. On Apple TV, open **Settings → Remotes and Devices → Remote App and Devices**.
6. In Xcode, use **Device Hub** (or **Window → Devices and Simulators** in older versions) to pair with your Apple TV.
7. Enable Developer Mode if prompted.
8. Select the **Moonlight TV** target in Xcode.
9. Under **Signing & Capabilities**:
   - Enable automatic signing.
   - Select your own development team.
   - Set a unique bundle identifier, for example `com.local.moonlight120`.
10. Select the **Moonlight TV** scheme and your physical Apple TV as the run destination.
11. Build and install using **Command + R**.
12. Launch Moonlight 120Hz and pair with your streaming host.

If Xcode reports an LLDB debugger attachment error, navigate to **Product → Scheme → Edit Scheme → Run → Info** and disable **Debug executable**, then try again.

For everyday use, you can select the **Release** build configuration in the same menu.

Xcode does not need to remain open after installation.

Keep personal signing configuration changes local and use the same bundle identifier for subsequent installations.

## Recommended first stream

| Setting | Recommended value |
| --- | --- |
| Resolution | 2560 × 1440 |
| Frame rate | 120 FPS |
| Bitrate | 50 Mbps initially |
| Codec | HEVC |
| HDR | Off |
| Frame pacing | Lowest Latency |
| Statistics Overlay | On while testing |
| Apple TV Match Frame Rate | Off |
| Apple TV Match Dynamic Range | Off |
| Apple TV Request HDR Video | Off |
| Apple TV normal format | A known-good 4K 60 Hz mode |

The host must be capable of providing a 120 FPS stream at the requested resolution.

In Apollo and other hosts with per-client permissions, make sure the newly paired client has the necessary streaming, application launch and controller input permissions.

## Troubleshooting

### The stream is still running at 60 FPS

- Confirm that 120 FPS is selected in Moonlight.
- Select either 1080p or 1440p resolution.
- Disable HDR during initial testing.
- Disable Match Frame Rate and Match Dynamic Range in Apple TV settings.
- Verify that the television supports 120 Hz at the selected resolution and HDMI input.
- Enable the television's enhanced HDMI input setting if required.
- Confirm that the host display or virtual display is configured for 120 Hz or higher.
- Restart the streaming session after changing settings.

Enable the statistics overlay and check the following values:

| Diagnostic | Meaning |
| --- | --- |
| Requested | Resolution and FPS requested by Moonlight |
| HDMI | Active Apple TV display resolution and refresh rate |
| Video stream | Incoming video resolution and FPS |
| Presented (est.) | Estimated video presentation FPS |
| Local drops | Frames dropped locally by the video renderer |
| Thermal | Apple TV thermal state |

If Moonlight requests 120 FPS but HDMI output remains at 60 Hz, the requested 120 Hz HDMI mode may not be available on your setup or the mode switch may have failed.

If HDMI output is 120 Hz but incoming video is only 60 FPS, investigate the host's display, capture and encoding configuration.

Please include a screenshot of the complete statistics overlay when reporting issues.

### Controller input is not working

Check your streaming host's client permissions.

In Apollo, navigate to **Clients → Edit** and make sure controller input is enabled for the Moonlight 120Hz client.

If controller issues occur with HDR enabled, disable HDR and restart the stream.

### The Apple TV remains at 120 Hz after disconnecting

Go to **Settings → Video and Audio → Format** and select a known-good 60 Hz format.

If necessary, temporarily select another supported format and then switch back, or restart your Apple TV.

If the screen remains black, Apple's display-resolution recovery procedure can be initiated by holding Back/Menu and Volume Down for five seconds on a compatible remote.

Restore a known-good display mode before starting another stream.

## Known limitations

- **HDR is experimental.** Although the development setup successfully negotiated HEVC Main 10 HDR and 1440p120 HDR10 output, a later HDR session dropped to approximately 18 FPS and exhibited controller issues. SDR worked normally again after disabling HDR.

- **SDR is recommended for everyday use.**

- **Thermal performance requires further testing.** Approximately 20 minutes of streaming showed no observed thermal issues on the development setup. This does not establish long-term thermal stability.

- The thermal indicator reports Apple's thermal state rather than an actual temperature. Stop streaming if serious or critical thermal stress is reported.

- The 120 Hz workaround relies on undocumented QuartzCore `CADisplay` APIs. Apple may change or remove these APIs in future tvOS updates.

- Display restoration after crashes, force-quit or unexpected application suspension cannot be guaranteed.

- 4K120 is not supported.

- Compatibility with other Apple TV generations, television models and host software configurations requires further testing.

- This is a tvOS-focused beta. Other upstream features and platforms have not been comprehensively regression-tested.

## Reporting issues

Please report fork-specific issues using the [GitHub issue tracker](https://github.com/lajoerkk/moonlight-120hz/issues), rather than the upstream Moonlight repository.

Include the following information where possible:

- Moonlight 120Hz release version
- Apple TV model and generation
- tvOS version
- Television or monitor model
- Streaming host software and version
- Physical or virtual host display
- Stream resolution, frame rate, bitrate and codec
- HDR enabled or disabled
- Whether the issue also occurs at 60 FPS
- Screenshot of the statistics overlay
- Installation method

For thermal testing, include the streaming duration and observed thermal states.

For display restoration issues, describe exactly how the streaming session was exited.

Please redact IP addresses, credentials, host identifiers and other personal information from screenshots and logs.

Testing and feedback from owners of different Apple TV generations are particularly welcome.

## Credits and license

- [Moonlight](https://github.com/moonlight-stream/moonlight-ios) and its contributors — the original streaming client and foundation for this fork.
- [Lacrowx/OpenNOW](https://github.com/Lacrowx/OpenNOW) — inspiration for the private HDMI mode-switching approach.
- [Original Reddit discussion](https://www.reddit.com/r/appletv/comments/1xxsmux/the_4th_gen_apple_tv_can_output_120hz1440p/) — inspiration for investigating 120 Hz output on Apple TV.
- [bartleman — Moonlight PR #719](https://github.com/moonlight-stream/moonlight-ios/pull/719) — tvOS 27 UIScene lifecycle compatibility.

This fork retains upstream copyright notices and the GNU GPL v3 license in [LICENSE.txt](LICENSE.txt).

Changes for this fork were made in December 2026. Other included components remain subject to their respective licenses.

This is an independent project and is not affiliated with or endorsed by Apple, NVIDIA or the official Moonlight project.
