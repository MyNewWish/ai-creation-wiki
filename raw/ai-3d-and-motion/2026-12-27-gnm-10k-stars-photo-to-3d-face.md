# 10.1K Star！谷歌甩出开源"数字人模具"：一张照片就能生成 3D 人脸，连表情都OK！ (Google GNM at 10.1K stars: one photo to a 3D face with expressions)

> Source: https://mp.weixin.qq.com/s/M55kMMRZrnAjZeW1TivHqg
> Collected: 2026-12-27
> Published: 2026-12-27 (WeChat account 开源星探)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. GitHub metadata for google/GNM at collection: 10285 stars, 950 forks, Apache-2.0.

## Facts the wiki cites

- The repo reached about 10.1K+ Stars after GNM Prediction (12月17日) and the GNM Body preview (12月21日).
- GNM Head uses a single topology of 17,821 vertices (face skin, eyeballs with cornea, iris and pupil, upper and lower teeth and gums, movable tongue). Identity 253 dims (170 head + 3 eyeball + 80 teeth); expression 383 dims (100 left eye + 100 right eye + 150 lower face + 32 tongue + 1 iris); 4 joints (neck, head, left eyeball, right eyeball, axis-angle). Typical parameter range -3 to +3 standard deviations.
- Built-in pretrained semantic samplers: ExpressionSampler takes labels such as happy or surprise; IdentitySampler takes gender and ethnicity attributes; both return parameters, so you don't fill hundreds of coefficients by hand.
- The Fitter supports four scenarios: SINGLE_PERSON_IMAGE, SINGLE_PERSON_IMAGES (shared identity across several photos of one person, each with its own expression), INDEPENDENT_IMAGES, SINGLE_PERSON_VIDEO (shared identity plus temporal smoothing).
- UDIM tiles 1001–1007: 1001 face skin, 1002 left eye interior, 1003 left eye exterior (cornea), 1004 right eye interior, 1005 right eye exterior, 1006 teeth and gums, 1007 tongue; so skin can use 2048×2048 textures and eyes 128×128.
- Privacy: training data from consented 3D scans or synthetic data; released models output untextured geometry only; a Membership Inference Attack (MIA) evaluation checked that the model does not reconstruct specific individuals; runs locally with no telemetry. Training data is mostly adults from North America and Europe.
- Install: pip install -e ".[predict-all]" installs only GNM Prediction with JAX and Mitsuba rendering for the examples. Example scripts include fit_gnm_to_image.py and fit_gnm_to_video.py, with --landmark_preset (vit_large or edge_xxs) and, for video, --max_frames and --fps; without --input they use a bundled synthetic sample. Weights can come from Kaggle via GNMRemoteSource.KAGGLE or a local checkpoint via from_custom_dir. No GPU needed: Mitsuba defaults to the CPU.
- The author's verdict: Body is still a preview, training data skews to Europe and North America, and the output is untextured geometry (no skin colour or hair); compared with FLAME and SMPL, whose licences restrict commercial use, the Apache 2.0 release removes licence negotiations.
