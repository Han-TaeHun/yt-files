# AGENTS.md

## 응답 언어
- 한국어로 답장한다.

## 저장소 개요
- 이 저장소는 YouTube 영상에서 사용하는 파일 모음이다.
- 주요 디렉터리:
  - `COMFY/`: ComfyUI 설정 문서, RunPod 스크립트, 워크플로 JSON.
  - `EWW/`: Eww 위젯 예제와 관련 shell 스크립트.
  - `MISC/`: 기타 설정 파일.
  - `WHEELS/`: SageAttention wheel 파일.

## 작업 시 주의
- 워크플로 JSON과 wheel 파일은 용량이 클 수 있으므로 필요한 파일만 읽고 수정한다.
- 파일명과 디렉터리에 공백이 포함되어 있으므로 shell 명령에서는 `-LiteralPath` 또는 따옴표를 사용한다.
- 기존 파일 자료의 성격을 유지하고, 관련 없는 포맷 변경은 피한다.
