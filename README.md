# 태합입지전 V DX 비공식 한국어 패치

Windows판 `태합입지전 V DX` 버전 `1.0.1.0`의 지원 원본 지문과 일치하는 설치본을 위한 비공식 한국어 패처입니다. 텍스트, UI 이미지, 글꼴, 한글 작명 입력과 한국어 레이아웃 보정을 포함합니다.

> 이 프로젝트는 비공식 팬메이드 패치이며 KOEI TECMO GAMES의 공식 제품 또는 지원물이 아닙니다.

## 다운로드

현재 공개 안정판은 [v1.0.0](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases/tag/v1.0.0)입니다.

- 패치 ZIP: [Taiko5DX_Korean_Patcher_v1.0.0.zip](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases/download/v1.0.0/Taiko5DX_Korean_Patcher_v1.0.0.zip)
- ZIP 크기: `175,678,823` bytes
- ZIP SHA-256: `10358123838408C95E9EA313D714020410D83CD829FEC0AB6FEE50CC2A71A87F`
- 압축 해제 후 EXE 크기: `182,531,210` bytes
- 압축 해제 후 EXE SHA-256: `943840C0C828C0E1C42A1BDB8E420BBC15C3CC3DBD2BFA151F753D032F12C2C4`

GitHub가 자동으로 표시하는 `Source code (zip)` 또는 `Source code (tar.gz)`가 아니라 위의 패치 ZIP을 받으십시오.

## v1.0.0 — 최초 공개 배포

- 일본어 텍스트와 시스템 문구 한국어화
- UI 이미지와 글꼴 한국어화
- 한글 작명 입력과 저장 경로 보정
- 인물 설명문 및 긴 한국어 문구의 레이아웃 보정
- 원본 검증, 자동 백업, 원본 복원과 중단 작업 복구를 제공하는 Windows GUI 패처
- 패치 대상 209개 파일의 크기와 SHA-256 검증

상세 검증 내역은 [v1.0.0 릴리스 노트](RELEASE_NOTES.md)를 참조하십시오.

## 지원 환경

- 게임 버전: `1.0.1.0`
- 지원 원본 `Taiko5DX.exe` SHA-256: `A1DE1F677DD5E2961DE825B01F8F86643852EC7B68FB8D49345E853FEDB5AA26`
- 패처 환경: Windows x64
- 패처 형식: self-contained 단일 EXE로 별도 .NET 설치 불필요

패처는 대상 209개 파일의 크기와 SHA-256을 모두 확인한 뒤에만 적용합니다. 파일이 누락됐거나 다른 모드로 변경된 설치본, 지원 지문과 다른 버전은 덮어쓰지 않습니다.

## 설치

1. 게임과 런처를 완전히 종료합니다.
2. 패치 ZIP을 내려받아 별도 폴더에 모두 압축 해제합니다. ZIP 안에서 EXE를 직접 실행하지 마십시오.
3. `Taiko5DX_Korean_Patcher.exe`를 실행합니다.
4. `Taiko5DX.exe`와 `data` 폴더가 함께 있는 게임 최상위 폴더를 선택합니다.
5. `지원되는 원본 게임 확인 완료`가 표시되는지 확인합니다.
6. `한글 패치 적용`을 누르고 완료 메시지가 나올 때까지 기다립니다.
7. 패처를 닫고 평소 사용하는 런처에서 게임을 시작합니다. 패처는 게임을 자동 실행하지 않습니다.

## 원본 복원과 중단 작업 복구

원본 파일은 게임 폴더 밖의 `%LOCALAPPDATA%\Taiko5DXKoreanPatcher\Backups`에 자동 백업됩니다.

- 원본 복원: 게임과 런처를 종료하고 같은 패처에서 게임 폴더를 선택한 뒤 `원본 복원`을 누릅니다.
- `중단된 작업 복구 필요`가 표시되면 게임을 실행하지 말고 `중단 작업 복구`를 먼저 누릅니다.
- 게임 업데이트나 파일 무결성 검사 전에는 원본 복원을 권장합니다.
- 게임 버전이 바뀌면 새 호환 공지가 나오기 전까지 기존 패처를 적용하지 마십시오.

## 주의사항

- 정식 게임 설치본이 별도로 필요합니다.
- 이 배포 EXE는 디지털 서명되지 않아 Windows 보안 경고가 표시될 수 있습니다. 공식 Releases에서 받은 파일인지와 SHA-256을 확인하십시오.
- 보안 프로그램을 끄지 마십시오. 탐지되면 실행 전에 파일 해시를 확인하고 Issues로 제보하십시오.
- 네트워크 경로, junction 또는 symlink가 포함된 경로, 지원 지문과 다른 파일은 거부됩니다.
- 중요한 저장 데이터는 패치와 별도로 백업하는 것을 권장합니다.

PowerShell에서 다운로드 파일의 해시를 확인할 수 있습니다.

```powershell
Get-FileHash .\Taiko5DX_Korean_Patcher_v1.0.0.zip -Algorithm SHA256
```

## 오류 제보

[Issues](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/issues)에 패처 버전, 게임 버전, 화면 상태와 오류 메시지를 적어 주십시오.

`%LOCALAPPDATA%\Taiko5DXKoreanPatcher\Logs`의 최신 JSON 로그에는 로컬 경로가 포함될 수 있으므로 사용자명과 경로를 확인하고 가린 뒤 첨부하십시오.

## 배포 및 권리

공식 배포본은 이 저장소의 [GitHub Releases](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases)에서만 제공합니다. 다른 경로에서 받은 파일의 최신성, 무결성, 호환성 및 정상 동작은 보장하지 않습니다.

이 프로젝트는 비공식 팬메이드 한국어 패치입니다. 게임, 상표, 로고와 원본 데이터의 권리는 KOEI TECMO GAMES 및 각 권리자에게 있습니다.

README 구성은 [nobu16-korean-patch](https://github.com/parsifal295/nobu16-korean-patch)의 사용자 안내 방식을 참고했습니다.
