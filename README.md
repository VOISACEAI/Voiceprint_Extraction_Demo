# VOISACE Voiceprint Extraction | Evaluation Guide

Explore how a voiceprint represents a speaker’s vocal characteristics. These demonstrations illustrate a speaker matching workflow. They provide no accuracy or latency guarantee for a particular device.

[Watch the short demo](https://youtube.com/shorts/ouCN2n3dlX4) · [Multilingual example](https://github.com/VOISACEAI/Voiceprint_Extraction_Demo/blob/main/demos/VLIB-AA3EA49647-Voisace_Voiceprint_Extraction_Demo_-_Multilingual_Demo.md) · [Second example](https://github.com/VOISACEAI/Voiceprint_Extraction_Demo/blob/main/demos/VLIB-3A8F9B122A-Voisace_AI_Voiceprint_Extraction_Demo_02.md)

<!-- VAMP_REPOSITORY_COVER_START -->
<p align="center">
  <img src="GitHub_Cover01.png" alt="Voisace AI Voiceprint Extraction Demo" width="680">
</p>
<!-- VAMP_REPOSITORY_COVER_END -->

## Evaluate speaker matching

Use recordings from consenting participants and keep enrollment and evaluation sessions separate. Choose a threshold on development data and keep it fixed during evaluation.

| Trial | What to record |
| --- | --- |
| Same speaker, different sessions | Count false rejections and divide by the number of same-speaker trials. |
| Different speakers | Count false acceptances and divide by the number of different-speaker trials. |
| Changed microphone or room | Repeat both tests and report trial counts and rates by condition. |

## Plan a device evaluation

[Request a voiceprint evaluation](https://www.voisace.com/contact?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=voiceprint_extraction_readme&requestType=general-inquiry&subject=Voiceprint%20extraction%20evaluation#eval-form). Describe the application, processor, microphone layout, sample rate, latency target and relative cost of each type of error. Keep recordings and biometric data out of public issues.

The [general audio demo](https://www.voisace.com/audio-demo?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=voiceprint_extraction_readme) processes sound and does not verify identity. [Explore embedded acoustic AI products](https://www.voisace.com/products?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=voiceprint_extraction_readme) for device integration options.

[Website](https://www.voisace.com) · [GitHub](https://github.com/VOISACEAI) · [LinkedIn](https://www.linkedin.com/company/voisace) · [Email sales](mailto:sales@voisace.com)

© Voisace. All Rights Reserved.

## VAMP Demo Archive

- 2026-07-08: [Voisace Voiceprint Extraction Demo - Multilingual Demo](https://github.com/VOISACEAI/Voiceprint_Extraction_Demo/blob/main/demos/VLIB-AA3EA49647-Voisace_Voiceprint_Extraction_Demo_-_Multilingual_Demo.md) - `VLIB-AA3EA49647`
- 2026-07-04: [Voisace AI Voiceprint Extraction Demo 02](https://github.com/VOISACEAI/Voiceprint_Extraction_Demo/blob/main/demos/VLIB-3A8F9B122A-Voisace_AI_Voiceprint_Extraction_Demo_02.md) - `VLIB-3A8F9B122A`
