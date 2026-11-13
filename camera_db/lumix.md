# LUMIX readout references and scan regions

Updated 2026-11-13. This replaces the withdrawn fixed 17 ms/`Mode:` workaround.
The user's successful trial is a visual sanity check, not a sensor calibration
and not a parameter source. Focal length and optical crop calculations are unchanged.

## Pipeline and reference matching

`models.S1H.readout_scans` separates a reference measurement from the modes that
may use it. A reference records its pipeline, recorded dimensions, image area,
measured rates, time and, where supported, source scan dimensions. A mode records
its own pipeline, dimensions, area, supported rates, source scan dimensions and
reference ID. Native and RAW entries cannot match each other just because their
encoded dimensions are equal.

- BRAW is identified by the BRAW reader. Its `sensor_area_captured` supplies the
  actual scanned region; `crop_size` supplies the recorded region.
- MOV/MP4 video sample descriptions distinguish AVC/HEVC/ordinary ProRes from
  ProRes RAW (`aprn`/`aprh`). ProRes RAW is recognized as RAW, but no scan mapping
  or timing is invented for it in this change.
- Camera-video references require Panasonic file branding, camera EXIF, one AVC/HEVC video track, an exact model (after aliases), output size, image area and capture rate. Ordinary ProRes, ambiguous tracks and legacy `native` project contexts cannot establish this provenance.
- The published values are measurements of specific configurations. Applying one to a clip is estimated because codec profile, sampling and sensor clock are not fully matched. Target FPS lists distinguish integer and fractional rates. BRAW uses sensor rate; for VFR/S&Q, a silent MOV without a capture-rate tag has unknown timing. For ordinary recordings without that tag, the proprietary clip XML must report a progressive rate matching the video track and the file must contain audio samples. Interlaced or missing XML cannot supply this fallback.
- A valid file-recorded line time takes precedence over all references.

## S1H independent measurements

CineD measured native S35 C4K 4096 x 2160 at 23.98p and 59.94p at 13.9 ms,
native 6K 5952 x 3968 at 23.98p at 29.7 ms, and native 5.9K 5888 x 3312 at
23.98p/29.97p at 24.8/21 ms:

https://www.cined.com/panasonic-s1h-lab-test-dynamic-range-and-rolling-shutter-results/

Its S35 4K test is described by slashCAM as practically a 1:1 sensor readout.
Consequently 4096 x 2160 is used as an approximate source scan for that reference,
not as a proven RAW clock measurement:

https://www.slashcam.de/artikel/Test/Panasonic-LUMIX-S1H---Mehr-Bildqualitaet-durch-Tiefpassfilter---alles-.html

DPReview independently measured S35 at 13.8 ms, close to CineD's 13.9 ms. The
configuration uses CineD consistently for S35 and 5.9K; it is not fitted to the
user's trial. DPReview also provides native full-width DCI at 29.97p (20.2 ms)
and UHD at 23.98p/29.97p (25.7/21.2 ms). The source scan sizes for these scaled
4K modes are unknown here, so `scan_size` is null and they cannot scale RAW:

https://www.dpreview.com/reviews/9980762714/panasonic-lumix-dc-s1h-review/

Panasonic's native and BRAW modes, dimensions and rates:

https://pro-av.panasonic.net/en/cinema_camera_varicam_eva/products/s1h/spec/index.html
https://panasonic.jp/dc/products/DC-S1H/feature/fwup.html

## RAW conversion and its limits

For a matching scan/timing family:

`target_time_ms = reference_time_ms * captured_rows / reference_scan_rows`

S1H BRAW 3536 x 2656 at 50p therefore estimates
`13.9 * 2656 / 2160 = 17.0918518519 ms`. BRAW 4128 x 2176 estimates
`13.9 * 2176 / 2160 = 14.0029629630 ms`.

Both results are estimated. Sharing a row clock between processed native video
and 12-bit RAW is an explicit assumption; the reference scan's near-1:1 mapping
is approximate too. No exact RAW timing has been measured by these sources.
PAL rates borrowed from a measured NTSC rate are also estimates. The supported
target rate lists are mode constraints, not claims of measurements at every rate.

## Missing evidence

The two S35 BRAW mappings require both the recorded output and the matching capture rectangle dimensions seen in the source files. Conflicting image area, different capture geometry, missing tags, unsupported frame rate or missing mapping leaves the readout unknown. Full-frame 5.9K BRAW and native PIXEL have no validated scan/row-clock mapping here. The 6K and 5.9K native measurements do not require source scan dimensions.

The coarse FULL table is used only through explicit model, output-size and capture-rate mappings in `full_readout_columns`. A missing cell, DR boost or a value beyond the capture frame period leaves timing unknown. S1H FHD mappings use the corresponding nominal column and supported progressive rates in Panasonic's specification. S5 FULL FHD 59.94p and S5M2X FULL UHD 29.97p are confirmed by the camera clips; GH5M2 FULL C4K 50p also has an independent 13.9 ms measurement. Further columns require evidence linking them to a FULL mode.

https://www.cined.com/panasonic-lumix-gh5-ii-lab-test-rolling-shutter-dynamic-range-and-latitude-test/

This restriction matters outside S1H too: CineD's S5 database distinguishes APS-C
25p/50p and notes that 25p changed from 10.5 to 12.8 ms with newer firmware. Those
measurements do not justify blindly applying a single old 4K60 value to all S5 scans:

https://www.cined.com/camera-database/?camera=LUMIX-S5

The `lumix_readout` object in the existing additional metadata stores the pipeline,
recorded/captured dimensions, range and capture rate through external-IMU loading,
queue snapshots and project serialization so manual-camera lookup uses the same
context. It is readout metadata only and does not change focal geometry.

## FULL mode audit, 2026-11-13

The old coverage probe used 6000 x 3376 for the entire 8K/6K column and integer
24/30/60/120/240 for all system frequencies. Three lost rows were S1H PIXEL.
Use exact recorded dimensions, FULL area, and the supported acquisition rate.
The camera's FULL setting may itself include a fixed crop at high rates.
Readout estimates apply to ordinary progressive recordings. Off-speed acquisition
and playback rates can differ. Existing file times retain priority.

| Camera | FULL reference and scope |
|---|---|
| S5II / S9 | S5II low-rate UHD readout and S9 24p UHD/FHD measurements. S5II uses the same full-width UHD scan in its standard 24–30p family. S9 FHD at 24p is approximately 22 ms. [S5II](https://www.dpreview.com/reviews/panasonic-lumix-dc-s5ii-review/), [scan comparison](https://www.slashcam.de/artikel/Test/Panasonic-LUMIX-S5-II-Sensor-Test--Rolling-Shutter--Debayering-und-Dynamik.html), [S9](https://www.dpreview.com/reviews/panasonic-s9-in-depth-review/). |
| S5IIX | The published measurements separate UHD FULL from APS-C. Ordinary FHD 24p/30p takes about 21.4/21.5 ms, whereas ordinary FHD 60p/120p takes about 10.7/5.2 ms. Use the normal video rows; the separately listed slow-motion rows have different timings. [Measurements](https://horshack-dpreview.github.io/RollingShutter/). |
| S1II / S1RII | The high-rate UHD modes have distinct timing from their low-rate and APS-C modes. Use the standard FULL high-rate references. S1II low-rate DR Boost remains unresolved. S1RII low-rate UHD requires an explicit Expansion state as described below. [S1II measurements](https://horshack-dpreview.github.io/RollingShutter/), [S1RII crop/readout table](https://www.dpreview.com/reviews/panasonic-lumix-dc-s1rii-review/). |
| GH4 | Standard UHD uses a fixed sensor window and measures about 1/45 s. Its compatible low-rate UHD columns are used as coarse estimates. [GH4 scan windows](https://dev.dvinfo.net/micro-43/review-panasonic-dmc-gh4-camera.html/2). |
| GH5II / GH6 / GH7 | Separate UHD from DCI. GH5II UHD measures 14.6 ms vs. 13.7 ms DCI and shares the standard UHD scan through 60p. GH6 UHD measures 13.3 ms at standard rates and 7.3 ms in the 120p family. GH7 uses separate standard/high-rate UHD and FHD references. [GH5II](https://www.dpreview.com/reviews/6043990845/panasonic-lumix-dc-gh5-ii-review/), [GH6](https://www.dpreview.com/reviews/5287495411/panasonic-lumix-dc-gh6-review/), [GH7](https://horshack-dpreview.github.io/RollingShutter/). |
| GX85 | Nominal 24p/30p UHD and 30p/60p FHD measurements support the existing coarse columns. NTSC mappings apply only at their fractional rates. A clip still needs independently identified camera pipeline, area and capture rate. [Measurements](https://horshack-dpreview.github.io/RollingShutter/), [recording formats](https://help.na.panasonic.com/wp-content/uploads/2023/02/DMCGX85_SQW0669_ENG.pdf). |

Measurements published as nominal 24p or 120p alone do not identify the exact
oscillator. In these entries the reference retains the published nominal label;
the target lists only camera-supported rates of that family and always returns
an estimate. The evidence does not establish identical timing across oscillators.

S1RII FULL 3840×2160 AVC/HEVC uses MakerNote 0x00FB (one BYTE) for
Dynamic Range Expansion. Paired 25p and 29.97p originals (firmware 1.2)
record 0 for off and 1 for on. The 0x00EE value is zero in both pairs.
Full-width UHD with Expansion off has a published 24.9 ms reference at
nominal 30/25/24p; only the verified 29.97p and 25p file modes are mapped.
Expansion on has a separate 31.7 ms UHD/30p reference, used only at
29.97p. Missing state, including older project metadata, leaves these
modes unknown. The DCI values use a different scan window.
[DPReview's S1RII readout measurements](https://www.dpreview.com/reviews/panasonic-lumix-dc-s1rii-review/).
