# ComfyUI 워크플로 분석 정리

이 문서는 `COMFY/workflows` 안의 ComfyUI workflow JSON을 기준으로 각 파일의 용도, 입력/출력, 크기 설정, 영상 길이 관련 설정을 정리한 것이다.

## 읽는 법

- `명시 제한`은 workflow JSON 안에 실제로 들어 있는 노드 값이다.
- `실사용 제한`은 모델, VRAM/RAM, ComfyUI 노드 구현에 따라 달라지는 값이다. JSON에 최대값이 없더라도 큰 이미지나 긴 영상은 OOM이 날 수 있다.
- `frame_load_cap: 0`은 Video Helper Suite 기준으로 프레임 로드 제한을 걸지 않은 상태로 보인다.
- `custom_width/custom_height: 0`은 입력 비디오 원본 크기를 사용한다는 의미로 보인다.
- 영상 길이는 `프레임 수 / FPS`로 계산했다. 예: 81프레임, 16fps는 약 5.06초.

## 빠른 분류

| 분류 | 파일 |
| --- | --- |
| 이미지 업스케일/디테일 | `ControlNet Tiled Upscale Auto.json`, `ControlNet Tiled Upscale Manual.json`, `SDXL Upscale App.json`, `SeedVR2 Low VRAM Upscaler.json`, `Super Upscalers.json`, `SuperComfy Detail Faces.json`, `SuperComfy Upscale Node.json`, `SuperComfy Z-Image Basic Detailer.json`, `Z-Image Turbo Detailer.json` |
| 이미지 생성/편집 | `FLUX2dev-t2i.json`, `Flux 2 Klein Distilled Edit.json`, `Flux 2 Klein Distilled Face Swap Pro.json`, `Flux 2 Klein Distilled Manual Face Swap.json`, `Z-Image Turbo.json` |
| 이미지/텍스트 기반 영상 | `LTX-2 HD I2V Audio CFG.json`, `LTX-2 HD T2V Distilled+.json`, `Wan 2.2 - FLF+.json`, `Wan 2.2 - SVI 2.0 Pro.json`, `Wan 2.2 I2V - FLF+.json`, `Wan 2.2 Image to Video.json`, `Wan 2.2 T2IV Walkthrough.json`, `Extend Any Video (Wan 2.2 SVI).json` |
| 영상 기반 인물/얼굴 변환 | `Wan Animate - Character Swap - RunPod - RTX Pro 6000.json`, `Wan Animate - Face Only.json`, `Wan Animate - Head Swap - RunPod - RTX Pro 6000.json`, `Wan Animate - Head Swap.json` |

## 파일별 정리

| 파일 | 용도 | 입력 | 출력 | 크기/길이 설정 |
| --- | --- | --- | --- | --- |
| `ControlNet Tiled Upscale Auto.json` | SDXL + Tile ControlNet으로 이미지를 단계적으로 자동 업스케일. | `Control Image` 이미지. | Preview 이미지. | 내부 `ImageScale` 512x512. 커스텀 업스케일 노드에 1MP, 4MP, 16MP 단계가 들어 있음. 비디오 아님. |
| `ControlNet Tiled Upscale Manual.json` | 수동 단계형 Tile ControlNet 업스케일. 1MP -> 4MP -> 16MP 가이드가 노트에 있음. | `Control Image`, `Base Image`. | Preview 이미지. | `Mega Pixel Override` 기본 1, 커스텀 노드 기본 16MP. 비디오 아님. |
| `Extend Any Video (Wan 2.2 SVI).json` | 기존 비디오를 Wan 2.2 SVI로 연장. | `hi.mp4`, 강제 16fps, 프레임 제한 없음. | `extended_video` 저장, `high_noise_video` 임시 preview. | 입력 크기 원본 사용 후 High Noise max 640, Low Noise max 1280. SVI chunk 81프레임, 16fps 기준 약 5.06초 단위. Anchor Frame Index 69. |
| `FLUX2dev-t2i.json` | FLUX.2 dev 텍스트 이미지 생성. | 텍스트 프롬프트. | Preview 이미지. | `ImageSizeCalculator` 3:4, max 2048, 16배수. latent 기본 1024x1024. 비디오 아님. |
| `Flux 2 Klein Distilled Edit.json` | Flux 2 Klein 기반 이미지 편집. | 이미지 `example.png`, 프롬프트. | Preview 이미지. | JSON상 별도 고정 크기 제한 노드는 보이지 않음. 입력 이미지 기반. 비디오 아님. |
| `Flux 2 Klein Distilled Face Swap Pro.json` | Flux 2 Klein + 포즈/얼굴 검출 기반 자동 얼굴 합성. | 얼굴 이미지, 몸 이미지. | Preview 이미지. | 커스텀 전처리 노드에 size 1280 값이 있음. 비디오 아님. |
| `Flux 2 Klein Distilled Manual Face Swap.json` | 수동 마스크 기반 Flux 2 Klein 얼굴 합성. | 얼굴 이미지, 마스크된 몸 이미지. | Base/Upscaled Preview 이미지. | 별도 고정 해상도 제한값은 노출되지 않음. 마스크 영역과 입력 크기 의존. 비디오 아님. |
| `LTX-2 HD I2V Audio CFG.json` | LTX 2.3 이미지+오디오 기반 영상 생성/업샘플. | 이미지 `image (13).png`, 오디오 `.flac`, 프롬프트. | `ltx2-base`, `ltx2-upsample` MP4 preview. | 입력 이미지에서 공통 aspect ratio 계산. VideoCombine은 frame_rate 입력이 연결되어 있고 위젯 기본값은 8fps로 남아 있음. 명시 길이 제한은 JSON에서 확인되지 않으며 오디오/커스텀 LTX 노드 설정에 의존. |
| `LTX-2 HD T2V Distilled+.json` | LTX 2 텍스트 기반 오디오 포함 영상 생성. | 텍스트 프롬프트. | `ltx2` H.265 MP4 preview. | 커스텀 LTX 노드 값: 16:9, size 960, 50fps, 8초로 보임. 노트: 입력 max 1024, min 512, 결과는 2x 업스케일. 960은 1080p 목표. 정적 장면은 25fps, 움직임은 50fps 권장. |
| `SDXL Upscale App.json` | SDXL Tile ControlNet 기반 앱형 업스케일. | 이미지 `lowq.webp`. | Preview 이미지. | `ImageScaleBy` 3배, tile split 1280x1280 overlap 128, merge 1024x1024 overlap 128. 비디오 아님. |
| `SeedVR2 Low VRAM Upscaler.json` | SeedVR2 저 VRAM 이미지/프레임 업스케일. | 이미지 `example.png`. | Preview 이미지. | SeedVR2 target/max resolution 2048, tile size 2048, 2x2 tiles, overlap 0.1. OOM 시 tile size 감소 권장. 비디오 파일 출력은 없음. |
| `Super Upscalers.json` | SeedVR2 타일 업스케일 + SDXL 디노이즈 + 최소 해상도 보정. | 이미지 `example.png`. | Pass 1/2/3 Preview 이미지. | 타일 rescale 512x512. 노트: 8K 이상 업스케일 가능, 64GB+ RAM/pagefile 권장. 비디오 아님. |
| `SuperComfy Detail Faces.json` | SD 1.5 기반 얼굴 디테일 보정. | 이미지 `example.png`. | Before Preview, SaveImage. | 얼굴 디테일용 내부 scale 512x512. 비디오 아님. |
| `SuperComfy Upscale Node.json` | SuperComfy 커스텀 노드로 SDXL Tile 업스케일. | 이미지 `example.png`. | Preview 이미지. | 기본 입력 예시 1440x1796. `Upscale to Megapixels` 기본 16MP. 노트 권장: 4-64MP, 64MP 초과는 느림/컬러 매칭 문제 가능. 4-8배 증가가 적당. |
| `SuperComfy Z-Image Basic Detailer.json` | Z-Image Turbo 기반 2x 디테일/업스케일. | 이미지 `example.png`. | Preview 이미지. | `ImageTile+` 2x2, overlap 128, `ImageScaleBy` 2x. 비디오 아님. |
| `Wan 2.2 - FLF+.json` | Wan 2.2 시작/끝 프레임 I2V. | Start Frame, End Frame. | High noise preview, 최종 `wan2.2-i2v` 저장. | High Noise size max 480, Final size max 1280, 16배수. Frame Count 81, 16fps 기준 약 5.06초. |
| `Wan 2.2 - SVI 2.0 Pro.json` | Wan 2.2 SVI 2.0 Pro로 비디오를 여러 chunk로 확장. | 시작 이미지. | base/extended high/low preview 비디오. | Frames Per Chunk 81, 16fps 기준 chunk당 약 5.06초. High Noise max 480, Final max 1280. 여러 Extend 그룹으로 긴 결과를 이어붙이는 구조. |
| `Wan 2.2 I2V - FLF+.json` | Wan 2.2 시작/끝 프레임 이미지 투 비디오. | Start Frame, End Frame. | High noise preview, 최종 `wan2.2-i2v` 저장. | Frames Per Chunk 81, 16fps 기준 약 5.06초. High Noise max 480, Final max 1280, 16배수. |
| `Wan 2.2 Image to Video.json` | Wan 2.2 단일 이미지 기반 I2V. Low Pass/Upscale Pass 토글 포함. | 이미지 `example.png`, 프롬프트. | `wan_highnoise`, `wan_lownoise`, `wan` preview 비디오. | Set Frame Count 81. high/low preview는 16fps 기준 5.06초, 최종 `wan`은 32fps 설정이라 같은 81프레임 기준 약 2.53초. 입력/HD 이미지 크기를 16배수로 반올림. |
| `Wan 2.2 T2IV Walkthrough.json` | Wan 2.2 T2V/T2IV 생성과 Z-Image 디테일링 walkthrough. | 텍스트 프롬프트. | `wan` MP4 preview, 이미지 preview. | Empty Wan Latent 848x480 batch 81. 16fps 기준 약 5.06초. 기본 16:9 max 480, 상세/최종용 max 1280 또는 1920 계산 노드 포함. |
| `Wan Animate - Character Swap - RunPod - RTX Pro 6000.json` | Wan Animate 캐릭터 전체 교체, RunPod/RTX Pro 6000용. | 캐릭터 이미지, 입력 비디오. | `wanimate` 저장, `preprocess_results` preview. | 입력 비디오는 원본 FPS/크기 사용, frame cap 0. 출력 16fps. ImageSizeCalculator 4:3 max 1280, preprocess scale max 1280. 81프레임 초과 시 context options 켜라는 노트. Context length 80, overlap 40. |
| `Wan Animate - Face Only.json` | Wan Animate 얼굴만 교체. | 얼굴 이미지, 입력 비디오 `hi.mp4`. | `wanimate` 저장, preprocess preview. | 입력은 force_rate 16fps, skip_first_frames 32, frame cap 0. 9:16 max 1280, preprocess max 1920. 출력 16fps. 81프레임 초과 시 context options 권장. |
| `Wan Animate - Head Swap - RunPod - RTX Pro 6000.json` | Wan Animate 머리 교체, RunPod/RTX Pro 6000용. | 캐릭터 이미지, 입력 비디오. | `wanimate` 저장, preprocess preview. | 입력 원본 FPS/크기, frame cap 0. 출력 16fps. 4:3 max 1280, preprocess max 1280. Context length 80, overlap 40. |
| `Wan Animate - Head Swap.json` | Wan Animate 머리 교체 일반 버전. | 캐릭터 이미지, 입력 비디오. | `wanimate` 저장, preprocess preview. | 입력 원본 FPS/크기, frame cap 0. 출력 16fps. 4:3 max 1280, preprocess max 1920. 81프레임 초과 시 context options 권장. |
| `Z-Image Turbo Detailer.json` | Z-Image Turbo + 4x Nomos 업스케일 모델로 이미지 디테일 보정. | 이미지 `pasted/image.png`. | Preview 이미지. | 입력을 max 2048로 스케일 후 4x 업스케일 모델 사용. 비디오 아님. |
| `Z-Image Turbo.json` | Z-Image Turbo 텍스트 이미지 생성. | 텍스트 프롬프트. | Preview 이미지. | EmptyLatent 512x512, ImageSizeCalculator 1:1 max 1024, 16배수. 비디오 아님. |

## 영상 길이 제한 요약

| 계열 | 확인된 길이 설정 |
| --- | --- |
| Wan 2.2 I2V/T2V 기본 계열 | 대부분 81프레임. 16fps이면 약 5.06초, 32fps이면 약 2.53초. |
| Wan 2.2 SVI 확장 계열 | 81프레임 chunk를 여러 번 이어붙이는 구조. chunk당 약 5.06초이며 Extend 그룹 수만큼 길어질 수 있음. |
| Wan Animate 계열 | 입력 비디오 `frame_load_cap`이 0이라 JSON상 프레임 수 제한은 없음. 다만 노트에 81프레임 초과 시 context options 사용, context frame 최소 48 및 overlap 20 이상 권장. |
| LTX-2 T2V | 커스텀 노드 설정상 50fps, 8초로 보임. 정적 장면은 25fps도 권장됨. |
| LTX-2 I2V Audio CFG | 명시적인 고정 길이는 확인되지 않음. 오디오 입력과 LTX 커스텀 노드 출력 FPS/프레임에 의존. |
| 이미지 전용 업스케일/디테일 계열 | 영상 길이 제한 없음. |

## 크기 제한 요약

- Wan 2.2 계열은 대체로 16배수 해상도를 사용한다. High Noise 단계는 max 480 또는 640, Low/Final 단계는 max 1280이 많다.
- Wan Animate 계열은 최종 계산이 max 1280 중심이고, 일부 전처리 preview는 max 1920까지 스케일한다.
- LTX-2 T2V는 노트 기준 입력 max 1024, min 512, 내부/후처리로 2x 업스케일한다.
- SDXL/ControlNet 타일 업스케일 계열은 MP 단위 목표를 사용한다. 16MP가 자주 쓰이고, SuperComfy Upscale Node는 4-64MP 권장, 64MP 초과는 비권장으로 적혀 있다.
- SeedVR2 Low VRAM Upscaler는 target/max/tile size 2048이 핵심값이다. OOM 시 tile size를 줄이는 방식.
- Z-Image Turbo Detailer는 입력을 max 2048로 맞춘 뒤 업스케일 모델을 적용한다.

## 주의 사항

- `PreviewImage` 또는 `VHS_VideoCombine save_output: false`인 경우 ComfyUI temp preview로만 남을 수 있다. 실제 파일 저장이 필요하면 저장 노드나 `save_output` 설정을 확인해야 한다.
- 일부 커스텀 노드는 타입명이 UUID처럼 저장되어 있어, 노드 이름만 보고는 기능을 알기 어렵다. 이 문서는 연결된 입력/출력 이름과 위젯 값으로 용도를 추정했다.
- 워크플로 안 노트에는 64GB RAM/pagefile, BF16 offloading, context frame 감소, VAE encode/decode tile size 감소 같은 OOM 대응이 반복적으로 등장한다. 긴 영상이나 1280 이상 해상도에서는 VRAM보다 시스템 RAM이 먼저 병목이 될 수 있다.
