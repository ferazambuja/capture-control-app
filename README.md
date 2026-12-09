# Capture Control

Camera testing and image-quality analysis for imaging engineers, camera QA
teams, and researchers.

- **Capture.** Control the camera on a paired iPhone or iPad from Mac over
  local Wi-Fi, or shoot manually on either device.
- **Analyze on Mac.** Inspect RAW and processed images offline. Compare
  renders, measure image quality, and export results.

[Releases](#releases) · [Capture](#capture) · [Analyze on Mac](#analyze-on-mac) · [Example results](#example-results) · [Requirements](#requirements)

[![Paired iPhone Live View on Mac showing a color chart, live focus and exposure controls, and Bayer RAW plus HEIC capture settings.](media/mac-paired-live-view.jpg)](media/mac-paired-live-view.jpg)

**Paired Mac Live View.** The Mac shows the paired iPhone’s automatic preview
beside staged shutter speed, ISO, and Bayer RAW + HEIC settings for the next still.

## Releases

The first download and release notes will appear on [GitHub Releases](https://github.com/ferazambuja/capture-control-app/releases).

## Capture

- **Wireless capture on Mac.** Frame a target in Live View, select a lens and
  output, control focus, exposure and white balance, and save original files
  from a paired iPhone or iPad.
- **Manual capture on iPhone and iPad.** Set shutter speed and ISO, use focus
  peaking, and review RAW and processed variants in **Saved**. Controls, ranges,
  and JPEG, HEIC, Bayer DNG, and ProRAW availability depend on the device and lens.
- **Repeatable sequences.** Run an exposure bracket or ISO sweep, repeat each
  setting, and pause to swap the target or change the lighting. Save plans as JSON.
- **AE/AWB/AF response.** Record asynchronous samples of exposure, white-balance
  gains, and lens position from a paired device. Align traces from repeated
  tests to an event marker such as a lighting change.

### Camera on iPhone

**Camera.** Frame a test target in Live View and use the focus tools to check it.
Open Settings to choose the capture format and exposure.

[![Capture Control on iPhone in landscape, showing a color chart in Live View with the Main Lens selector, focus tools, and shutter.](media/iphone-camera-live.jpg)](media/iphone-camera-live.jpg)

![Capture Sequences editor with a staged Bayer RAW and HEIC edge capture, shutter and ISO settings, and the device disconnected.](media/capture-sequences.webp)

**Capture Sequences on Mac.** One staged slanted-edge step with Bayer RAW + HEIC selected.

## Analyze on Mac

- **Inspect originals.** Probe native Bayer CFA, LinearRAW/ProRAW, and decoded
  RGB. Measure regions and plot channel histograms and strip profiles.
- **Compare outputs.** Review two RAW developments or processed images with
  linked A/B, Blink, and Wipe. Measure signed differences and RMSE on matching
  pixels, with an optional common-validity mask.
- **Characterize sensors.** Measure Bayer temporal noise, dark signal,
  flat-field uniformity, photon transfer (PTC), and exposure/ISO response.
  Locate persistent high or low samples and estimate RAW white balance.
  [See the photon-transfer workflow](#bayer-photon-transfer).
- **Measure targets.** Compute slanted-edge SFR/MTF50 and CIEDE2000 patch
  differences. Measure chart OECF, input-referred temporal noise, and SNR on
  supported processed series.
- **Review and export.** Save setups and reopen results with source identity,
  measurement plane, ROI, and units. Export CSV, JSON, plots, and supported
  PDF reports. Use the native workspace or command-line tools.

![Image workspace with regions on a still life and a strip profile across the card edge.](media/still-life-regions.jpg)

**Image Measurements on Mac.** Inspect regions and draw a strip profile across
an edge in a saved image. [See the measured result](#strip-profile).

In the Mac app, try **Help → Open Example** for Image Measurements, Slanted
Edge, Bayer Response / PTC, or Recording Comparison.

## Example results

### Strip profile

The normalized red-channel profile steps from about **0.23** on the black card
to **0.88** on the ivory card. The plot and table use source-pixel coordinates.
[Download red-channel CSV excerpt](media/still-life-profile.csv)

![Red-channel strip profile and station table for the selected card edge.](media/still-life-profile.jpg)

### Signed luminance difference

Two renders of the same HDR+ scene have a mean absolute luminance difference
of **0.0180** and a signed mean of **0.00070** in normalized linear units.
The comparison uses all **262,144** matching pixels.

![Signed luminance difference map with an orange-blue scale and per-channel statistics in Capture Control.](media/compare-developments.jpg)

Adapted from an HDR+ dataset photograph by Samuel W. Hasinoff and colleagues.
This illustration is shared under CC BY-SA 4.0. [Dataset](https://hdrplusdata.org/dataset.html) · [License](https://creativecommons.org/licenses/by-sa/4.0/)

### Bayer photon transfer

At a fixed ISO, capture a uniformly lit target at several exposures, with
repeated Bayer RAW frames and matching darks at each level. In **Response / PTC**,
plot variance against dark-subtracted signal for each Bayer site and export the
plot and data.

This result uses **40 camera originals** at five levels, including matching dark
frames. Dashed lines show descriptive fits.

![Bayer photon transfer curves showing measured variance, fits, and the per-site result table.](media/bayer-ptc.jpg)

### PDF report and CSV

**Report + Data** exports plots and numerical results. The report page and
tables below show native RGB histograms and channel statistics for two regions
in the synthetic still life.

<img src="media/still-life-report.webp" alt="Exported PDF page with native RGB histograms for ivory board and orange peel." width="560">

**Ivory board**

| Statistic | R | G | B |
| --- | ---: | ---: | ---: |
| Pixels | 16,800 | 16,800 | 16,800 |
| Minimum | 0.8824 | 0.8275 | 0.7647 |
| Maximum | 0.9059 | 0.8588 | 0.8000 |
| Mean | 0.8936 | 0.8447 | 0.7838 |
| Spatial SD | 0.0035 | 0.0048 | 0.0058 |

**Orange peel**

| Statistic | R | G | B |
| --- | ---: | ---: | ---: |
| Pixels | 14,400 | 14,400 | 14,400 |
| Minimum | 0.7647 | 0.3098 | 0.0000 |
| Maximum | 1.0000 | 0.9686 | 0.9020 |
| Mean | 0.9478 | 0.5180 | 0.1092 |
| Spatial SD | 0.0404 | 0.1054 | 0.1580 |

Normalized RGB values are rounded to four decimal places here. The CSV keeps
the original precision. [Download the channel statistics CSV](media/still-life-channel-statistics.csv)

## Requirements

Capture Control targets **macOS 14+**, **iOS 17+**, and **iPadOS 17+**. Current
Mac verification is on Apple silicon. HDR viewing requires macOS 15+ and a
supported rendition.

Developed by **Fernando Voltolini de Azambuja**.
