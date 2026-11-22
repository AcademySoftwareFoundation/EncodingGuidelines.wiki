## 11/22/2026
   * Added a test of whether the monitor is a Piecewise sRGB or pure 2.2 - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/srgb-vs-gamma22/README.html
   * Revised gamut test - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/gamuttests/gamut-tags/gamut-test.html
   * Extensive HDR test page - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/hdr-metadata-display/hdr-display-tests.html
   * Updated HDR Encoding page - https://academysoftwarefoundation.github.io/EncodingGuidelines/enctests/HDR_Encoding.html
   * New Downscaling guide, why straight resizing is typically wrong - https://academysoftwarefoundation.github.io/EncodingGuidelines/Resizing.html
   * New Downscaling test page - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/resize-hdr-compare/resize-hdr.html and https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/resize-compare/resize.html

## 11/16/2026
   * Switched to recommending zscale over swscale - see: [SwsScale docs](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeSwsScale.html#colour-range-accuracy-prefer-zscale-for-range-conversions) thanks to John Joumaa for reporting it: [120](https://github.com/AcademySoftwareFoundation/EncodingGuidelines/issues/120)
   * Updated ffmpeg command line options based on -colorspace flag change in ffmpeg 7.1. See https://academysoftwarefoundation.github.io/EncodingGuidelines/FFmpegChanges.html
   * Added Chroma Siting page - https://academysoftwarefoundation.github.io/EncodingGuidelines/ChromaSiting.html
   * Restructured Intro and Overview for quicker navigation.
   * Added zscale page: https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeZscale.html
   * Added full-range/limited/dithering test page - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/greyramp-fulltv/fullrange.html

## 9/6/2025
   * Added HTJ2K Encoding section - https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeHTJ2K.html
   * Added OpenAPV Encoding section - https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeOpenAPV.html
   * Added Metadata section - https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodingMetadata.html
   * Removed suggestion of using qscale with prores_ks.

## 7/27/2024
   * Adding a VP8 encoding section: https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeVP8.html
   * Changing recommendation for libsvtav1 from -preset 9 to -preset 5, to eliminate some artifacts.
   * Added a web compatibility testing page comparing 4:2:0, 4:2:2 and 4:4:4 with different codecs - https://academysoftwarefoundation.github.io/EncodingGuidelines/tests/codec_web_tests/web_compatibility.html

## 5/15/2024
   * Adding a page on RGB Encoding - https://academysoftwarefoundation.github.io/EncodingGuidelines/RGBEncoding.html
   * Adding a page on Bit-depth analysis - https://academysoftwarefoundation.github.io/EncodingGuidelines/enctests/bitDepth/BitDepthComparisons.html - looking at how well different codecs preserve particular luminance values.
   * Updates to the AV1 docs, fleshing out the libaom codec section -
   * Reorganised the tests into wedge tests, typically used by the documentation and a regular test section which is a slightly faster set of tests rather than wedges.

## 1/14/2024
   * Adding a page breaking down the sws_flags options - https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeSwsScale.html

## 11/18/2023
   * Adding a page describing adding timecode, and also going over [general editorial workflow](https://academysoftwarefoundation.github.io/EncodingGuidelines/EditorialWorkflow.html) (MXF and AAF in particular)

## 11/6/2023
   * Documented the -mov_gamma flag - [#apple-quicktime-gamma-and-bt1886](https://academysoftwarefoundation.github.io/EncodingGuidelines/WebColorPreservation.html#apple-quicktime-gamma-and-bt1886)
   * Updated HDR docs to include PQ encoding [HDR_Encoding](https://academysoftwarefoundation.github.io/EncodingGuidelines/enctests/HDR_Encoding.html)

## 11/3/2023
   * Added DNxHD page (https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeDNXHD.html)

## 10/29/2023 - Release 2
   * Add [HEVC Page](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeHevc.html)
   * Add [H264 Revamp](https://academysoftwarefoundation.github.io/EncodingGuidelines/Encodeh264.html)
   * Add [MJPEG page](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeMJPEG.html)
   * Add [Prores update](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeProres.html)
   * Add [VP9 Page](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeVP9.html)
   * Add [AV1 page](https://academysoftwarefoundation.github.io/EncodingGuidelines/EncodeAv1.html)
   * Added page for other [ffmpeg filters](https://academysoftwarefoundation.github.io/EncodingGuidelines/OtherFfmpegArgs.html)
   * Adding page that describes [Frame sequences](https://academysoftwarefoundation.github.io/EncodingGuidelines/FfmpegInputs.html).
   * Added a testing mode using idiff
   * Updated test charts to 16bit.
   * Update to ffmpeg 6
   * [HLG and PQ HDR creation](https://academysoftwarefoundation.github.io/EncodingGuidelines/enctests/HDR_Encoding.html)
   * HDR media creation


## 2/26/2023 - Initial Release
Imported from https://github.com/richardssam/ffmpeg-tests