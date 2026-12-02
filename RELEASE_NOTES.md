# Moonlight 120Hz v0.3.1 — Public Beta 1

First public source beta of the unofficial 120 Hz Moonlight fork for Apple TV.

## Highlights

- 1080p/1440p 120 Hz HDMI mode selection, subject to display capability.
- 120 FPS stream negotiation and automatic display-mode switching.
- Improved original-mode restoration on normal disconnect and backgrounding.
- Optional overlay with HDMI mode, host HDR, estimated presentation FPS, local frame drops and thermal state.
- tvOS 27 scene lifecycle compatibility, and the Moonlight 120Hz app name.
- Experimental HDR10 support; **SDR is recommended**.

## Development validation

Apple TV 4K (3rd generation), tvOS 27.2.1, Samsung The Frame (2020), Vibepollo host, RDR2 using DirectX 12. A 1440p SDR gameplay sample reported 120.00 incoming FPS, 119.7 estimated presented FPS, zero local drops in that sample, 0.00% network drops and 1 ms average network latency. Approximately 20 minutes of streaming showed no observed thermal issues. Longer tests and additional hardware validation are needed. The counters are not independent panel measurements.

## Known issues

- HDR120 can negotiate successfully but later drop to approximately 18 FPS and exhibit controller issues. Disable HDR if affected.
- Restoration after crashes or force-quit is not guaranteed. Restore a known-good 60 Hz format before starting another stream if necessary.
- No 4K120 support. Private display APIs may change or stop working with firmware updates.
- Source release only; build and sign with your own Apple account using the README. No signed IPA is provided.

Thanks to upstream Moonlight, Lacrowx/OpenNOW, and bartleman (Moonlight PR #719). This is an independent GPL-3.0 fork. Please report issues with hardware details and redacted diagnostic information.
