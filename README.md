# Smart Extinguisher App — Mobile Snapshot

소화기 관리 앱의 **모바일 배포·UI 중심 스냅샷**입니다.

## Included

- Flutter 로그인 흐름
- `shared_preferences`를 이용한 로그인 토큰 유지
- 메인 내비게이션 진입 구조
- HTTP 통신, Bluetooth, 권한 요청, 이미지 선택 의존성
- Android/iOS 앱 아이콘 및 이미지 에셋 구성
- 함께 보관된 Node.js/Express 서버 코드 스냅샷

## Tech stack

Flutter / Dart, shared_preferences, HTTP, flutter_blue_plus, permission_handler, image_picker.

## Run locally

```bash
flutter pub get
flutter run
```

Backend code, if used, requires its own Node.js dependencies and local environment variables. Do not commit database URLs or JWT secrets.

## Repository relationship

This repository captures a later mobile-focused iteration of the smart-extinguisher project. See [Fire_Extinguisher_Project](https://github.com/juhwan16/Fire_Extinguisher_Project) for the early integrated baseline and [fire-extinguisher-server](https://github.com/juhwan16/fire-extinguisher-server) for the standalone backend prototype.

## Status

Historical project snapshot kept for portfolio context. It is not presented as a production release.
