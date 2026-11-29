# TinyMCE 8 — XE1 에디터 스킨

이 저장소의 `xe` 브랜치는 YJSoft의 라이믹스용 TinyMCE 8 스킨을 XpressEngine 1용으로 포팅한 버전입니다.

관리자 화면의 쉬운설치에서 설치하거나 배포 ZIP의 스킨 파일을 `modules/editor/skins/tinymce8/`에 놓으세요. 에디터 설정에서 문서 또는 댓글 에디터로 **TinyMCE 8**을 선택하면 됩니다. XE 템플릿 v1과 PHP 5.3 이상을 지원하며, 브라우저에서는 각 에디터가 지원하는 최신 JavaScript가 필요합니다.

기본 배포판은 GPL 라이선스 키로 실행됩니다. 별도 키가 필요한 경우 `config.user.example.html`을 `config.user.html`로 복사해 수정하세요. 스킨 및 번들 라이선스는 `LICENSE.md`와 `THIRD_PARTY_LICENSES.md`를 참고하세요.

## 빌드

`npm ci` 후 `npm run build`를 실행합니다. 배포 ZIP에는 빌드 결과가 포함되어 있습니다.
