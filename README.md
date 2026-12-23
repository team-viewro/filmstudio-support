# Film Studio: Analog Camera Support

Film Studio is an iPhone camera app for taking and importing photos with film-inspired looks.

- To use the camera, allow camera access when iOS prompts you. You can change this permission in Settings.
- To edit an existing photo, tap Photos in Film Studio (called Recent in version 1.0) and use the system photo picker.
- To make a contact sheet, tap Rolls, load a roll, add up to 24 frames, and tap Finish roll.
- To save an image, allow Film Studio to add photos when prompted. The app saves a separate copy.

For help or to report a problem, [open a support issue](https://github.com/team-viewro/filmstudio-support/issues/new). Include your iPhone model, iOS version, and steps to reproduce. Issues are public, so avoid including private photos or personal information.

[Privacy Policy](PRIVACY.md)

---

## 저장소 안내 (관리자용)

이 저장소는 iOS 앱 **Film Studio: Analog Camera**의 공개 고객 지원 및 개인정보 처리방침 저장소입니다.
앱 소스 코드는 비공개 저장소 `team-viewro/FilmStudio`에 있습니다.

> 위쪽 영어 본문은 사용자에게 보이는 지원 페이지 내용입니다. 저장소 페이지 자체가 지원 페이지 역할을 하므로, 문구를 바꿀 때는 사용자 관점에서 수정해 주세요.

### 구성

| 파일 | 내용 |
|---|---|
| `README.md` | 지원 안내 (카메라 권한, Photos를 통한 기존 사진 편집, 사진 저장 권한, 문의 방법) + 이 관리자용 안내 |
| `PRIVACY.md` | 개인정보 처리방침 (시행일 2026-12-05) |

`PRIVACY.md` 요약:
- 계정이 필요 없고 개인정보를 수집하거나 전송하지 않음. 사진은 기기 내에서 처리
- 카메라 권한, 시스템 사진 선택기(선택한 사진만 접근), 사진 추가 권한(별도 사본 저장) 사용
- 광고, 추적, 서드파티 분석 없음
- GitHub 지원 페이지 이용 시 GitHub의 개인정보 정책이 적용되며, 이슈 내용은 공개됨

### 호스팅

소개 페이지(`index.html`, `ko/index.html`)는 GitHub Pages로 https://team-viewro.github.io/filmstudio-support/ 에 공개합니다. 공개 저장소의 GitHub 페이지(README, `PRIVACY.md` 렌더링)를 그대로 지원 URL / 개인정보 처리방침 URL로 사용하는 구조입니다. 문의는 GitHub Issues로 받습니다.

### 수정 및 배포

- `README.md` 상단 영어 본문 또는 `PRIVACY.md`를 수정해 `main` 브랜치에 커밋/푸시하면 바로 반영됩니다. 별도 빌드는 없습니다.
- 앱의 권한 사용이나 데이터 처리 방식이 바뀌면 `PRIVACY.md` 내용과 시행일(`Effective ...`)을 함께 갱신하세요.
- 앱 화면 이름(예: Photos)이 바뀌면 상단 지원 안내도 맞춰 주세요.
