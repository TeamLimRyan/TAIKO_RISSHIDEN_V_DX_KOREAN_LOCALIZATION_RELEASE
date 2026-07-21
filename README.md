# 태합입지전 V DX 비공식 한국어 패치

Windows판 `태합입지전 V DX`용 비공식 한국어 패치 배포 저장소입니다. 텍스트, UI 이미지, 글꼴, 한글 작명 입력과 한국어 레이아웃 보정을 포함합니다.

> [!IMPORTANT]
> **v1.01은 Steam 정식 `Ver.1.2.1.0` / build `9163702` 전용입니다.** 같은 파일명이어도 실행 파일 지문이 다르면 적용되지 않습니다.

> 이 프로젝트는 비공식 팬메이드 패치이며 KOEI TECMO GAMES의 공식 제품 또는 지원물이 아닙니다.

## 다운로드

최신 안정판은 [GitHub Releases의 v1.01](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases/tag/v1.01)에서 받으십시오.

- 다운로드 파일: `Taiko5DX_Korean_Patcher_v1.01.zip`
- ZIP을 별도 폴더에 모두 압축 해제한 뒤 `Taiko5DX_Korean_Patcher.exe`를 실행합니다.
- 파일 무결성은 [SHA256SUMS.txt](SHA256SUMS.txt)와 대조할 수 있습니다.

> [!CAUTION]
> `v1.0.0`은 정식 Steam build `9163702`와 다른 기준본으로 제작되어 배포가 중단됐습니다. 새로 설치하지 마십시오. 이전 배포 이력은 [릴리스 페이지](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases/tag/v1.0.0)에 보존되어 있습니다.

## v1.01 지원 환경

- 게임: Steam 정식판 `태합입지전 V DX`
- Steam App ID: `1842810`
- 게임 버전: `Ver.1.2.1.0`
- Steam public build ID: `9163702`
- 원본 `Taiko5DX.exe` SHA-256: `10C69BAB50D29BAF6311360CAFBF7383716A126A6484D209F5E299E12AB565A2`
- 패처 환경: Windows x64
- 패처 형식: self-contained 단일 EXE로 별도 .NET 설치 불필요

패처는 선택한 게임 폴더의 실행 파일과 패치 대상 파일을 SHA-256으로 검사합니다. 패치 적용 단계에는 Steam 클라이언트 설치, 로그인 또는 실행이 필요하지 않습니다. 압축을 풀거나 다른 PC로 복사한 폴더라도 위 정식 빌드의 파일 지문이 정확히 일치하면 적용할 수 있습니다.

## 설치

1. 게임이 실행 중이면 완전히 종료합니다.
2. `Taiko5DX_Korean_Patcher_v1.01.zip`을 별도 폴더에 모두 압축 해제합니다. ZIP 안에서 EXE를 직접 실행하지 마십시오.
3. `Taiko5DX_Korean_Patcher.exe`를 실행합니다.
4. `Taiko5DX.exe`와 `data` 폴더가 함께 있는 게임 최상위 폴더를 선택합니다.
5. `지원되는 원본 게임 확인 완료`가 표시되는지 확인합니다.
6. `한글 패치 적용`을 누르고 완료 메시지가 나올 때까지 기다립니다.
7. 패처를 닫고 원하는 방식으로 게임을 시작합니다. 패처는 Steam을 설치하거나 게임을 자동 실행하지 않습니다.

일반적인 Steam 설치 경로는 다음과 같습니다.

```text
C:\Program Files (x86)\Steam\steamapps\common\Taiko5DX
```

경로가 달라도 상관없습니다. 선택한 폴더 안에 지원되는 `Taiko5DX.exe`와 `data` 폴더가 있으면 됩니다.

## EXE와 백업 정책

- 정식 `Taiko5DX.exe`는 패치 ZIP에 포함되지 않습니다.
- 패처는 `Taiko5DX.exe`를 지원 버전 확인에만 사용하며 수정하거나 교체하지 않습니다.
- 패치 대상 원본은 게임 폴더 밖의 `%LOCALAPPDATA%\Taiko5DXKoreanPatcher\Backups`에 자동 백업됩니다.
- 한글 패치는 정식 데이터 파일 208개를 교체하고 런타임 보조 파일 `DINPUT8.dll` 1개를 추가합니다.
- 설치 도중 오류가 발생하면 작업 전 상태로 자동 롤백합니다.

## 원본 복원과 중단 작업 복구

1. 게임을 완전히 종료합니다.
2. 같은 패처에서 패치를 적용했던 게임 폴더를 선택합니다.
3. `원본 복원`을 누릅니다.

게임 업데이트 등으로 `Taiko5DX.exe`가 바뀌거나 없어져도 기존 패치의 복원은 가능합니다. 패처는 외부 백업과 실제 패치 대상 파일의 지문을 확인해 데이터 파일을 복원하고 자신이 추가한 `DINPUT8.dll`을 제거합니다. 다만 새로 패치를 **적용**할 때는 지원 EXE의 정확한 지문이 반드시 필요합니다.

`중단된 작업 복구 필요`가 표시되면 게임을 실행하지 말고 `중단 작업 복구`를 먼저 누르십시오.

## 지원하지 않는 경우

다음 환경에는 v1.01을 적용할 수 없습니다.

- Steam `Ver.1.2.1.0` / build `9163702`가 아닌 버전
- `Taiko5DX.exe` SHA-256이 지원 지문과 다른 설치본
- 실행 파일 또는 패치 대상 데이터가 누락·변조된 폴더
- 다른 배포 플랫폼, 체험판 또는 비공식 실행 파일
- 네트워크 경로, junction 또는 symlink가 포함된 경로

게임 업데이트 후에는 새로운 호환 공지가 나오기 전까지 기존 패처를 새로 적용하지 마십시오. 먼저 원본 복원 후 Steam 파일 무결성 검사를 수행하는 것을 권장합니다.

## 파일 무결성 확인

PowerShell에서 다운로드한 ZIP의 SHA-256을 확인할 수 있습니다.

```powershell
Get-FileHash .\Taiko5DX_Korean_Patcher_v1.01.zip -Algorithm SHA256
```

출력값을 [SHA256SUMS.txt](SHA256SUMS.txt)의 값과 비교하십시오.

## 주의사항

- 정식 게임 파일은 이 저장소에서 제공하지 않습니다.
- 배포 패처 EXE는 디지털 서명되지 않아 Windows 보안 경고가 표시될 수 있습니다. 공식 Releases에서 받은 파일인지와 SHA-256을 확인하십시오.
- 보안 프로그램을 끄지 마십시오. 탐지되면 실행 전에 파일 해시를 확인하고 Issues로 제보하십시오.
- 중요한 저장 데이터는 패치와 별도로 백업하는 것을 권장합니다.

## 오류 제보

[Issues](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/issues)에 패처 버전, 게임 버전, 화면 상태와 오류 메시지를 적어 주십시오.

`%LOCALAPPDATA%\Taiko5DXKoreanPatcher\Logs`의 최신 JSON 로그에는 로컬 경로가 포함될 수 있으므로 사용자명과 경로를 확인하고 가린 뒤 첨부하십시오.

## 배포 및 권리

공식 배포본은 이 저장소의 [GitHub Releases](https://github.com/TeamLimRyan/TAIKO_RISSHIDEN_V_DX_KOREAN_LOCALIZATION_RELEASE/releases)에서만 제공합니다. 다른 경로에서 받은 파일의 최신성, 무결성, 호환성 및 정상 동작은 보장하지 않습니다.

이 프로젝트는 비공식 팬메이드 한국어 패치입니다. 게임, 상표, 로고와 원본 데이터의 권리는 KOEI TECMO GAMES 및 각 권리자에게 있습니다.

README 구성은 [nobu16-korean-patch](https://github.com/parsifal295/nobu16-korean-patch)의 사용자 안내 방식을 참고했습니다.
