# 재궁뿡둥

소프트 핑크(`#fdddf2`), 화이트(`#ffffff`), 토프(`#a89b8e`), 브라운(`#897a6b`) 톤과 리본(🎀) 카드 애니메이션을 적용한 공유형 사진·쪽지 아카이브 웹 앱입니다.

## 주요 기능

- **리본 카드 목록**: 등록된 항목은 내용 대신 🎀 리본 카드로 표시되며, 클릭해야 상세 모달이 열립니다.
- **[뿡야뿡야] 작성**: 글만 남기거나 사진을 함께 업로드할 수 있으며, 브라우저 Canvas에서 이미지 크기를 압축해 전송합니다.
- **수정 및 삭제**: 모달에서 기존 글·사진을 수정하거나 삭제할 수 있고, 삭제 시 Google Drive 파일도 함께 휴지통으로 이동합니다.
- **GAS 백엔드 연동**: GitHub Pages 정적 화면에서 `fetch()`로 Google Apps Script 웹 앱(`doGet` / `doPost`)을 호출합니다.

## 시스템 구성

| 계층 | 역할 | 세부 항목 |
|---|---|---|
| 프론트엔드 | 정적 UI 및 애니메이션 | GitHub Pages (`index.html`, `.nojekyll`) |
| API 프록시 | CRUD 및 파일 처리 | Google Apps Script Web App (`Code.gs`) |
| 메타데이터 저장 | 항목 목록 관리 | Google Sheets (`Ppyong` 시트, A~F열) |
| 이미지 저장 | 원본/압축 사진 보관 | Google Drive 폴더 (`16lczcbZYFEiB2chiMG4-HWbYiHKjnW2j`) |

## 시트 스키마 (`Ppyong`)

1행 헤더 기준 열 구성입니다.

- `A`: `ID`
- `B`: `TYPE` (`text` 또는 `photo`)
- `C`: `CONTENT`
- `D`: `PHOTO_FILE_ID`
- `E`: `PHOTO_URL`
- `F`: `CREATED_AT`

## 배포 및 연결 방법

1. **Google Sheets & Drive 준비**: `Ppyong` 시트 헤더를 맞추고 대상 드라이브 폴더 ID를 `Code.gs`의 `DRIVE_FOLDER_ID`에 입력합니다.
2. **GAS 웹 앱 배포**: Apps Script에서 **배포 → 새 배포 → 웹 앱**을 선택하고, **실행: 나**, **액세스 권한: 모든 사용자**로 배포한 뒤 `/exec` URL을 복사합니다.
3. **프론트엔드 연결**: `index.html`의 `GAS_API_URL`에 복사한 `/exec` URL을 넣고 저장합니다.
4. **GitHub Pages 활성화**: 저장소 **Settings → Pages**에서 `main` 브랜치(`/ (root)`)로 배포합니다.

## 참고 사항

- 닉네임 및 비밀번호 인증이 없는 구조이므로 공유 링크 접근 범위를 함께 관리해야 합니다.
- `Code.gs`를 수정한 뒤에는 **배포 관리 → 새 버전**으로 다시 배포해야 변경 사항이 반영됩니다.
