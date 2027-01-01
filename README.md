# Duskers 한글패치

Steam판 Duskers를 한글로 즐길 수 있게 해 주는 비공식 한글패치입니다.

Duskers는 버려진 우주선에 드론을 보내 연료와 고철을 모으고, 우주가 왜 텅 비었는지 밝혀 나가는 게임입니다. 드론은 콘솔에 명령어를 입력해 조종합니다.

![메인 메뉴](images/01_main.png)

| 행성계 지도 | 드론 화면 |
|---|---|
| ![행성계 지도](images/02_map.png) | ![드론 화면](images/03_drone.png) |

![드론 조종사 훈련](images/04_training.png)

## 번역 범위

- 메뉴, 설정, 도움말, 훈련, 콘솔 메시지, 장비 설명, 이야기 기록을 한글로 옮겼습니다.
- 콘솔 명령어는 원래대로 영어로 입력합니다. 예: `navigate 1 r2`
- 장비 이름은 `수집(Gather)`처럼 한글과 영어를 함께 표시합니다. 어떤 명령어를 쳐야 하는지 바로 알 수 있습니다.
- 드론·함선·행성계 이름과 제작진 이름은 영어로 나옵니다.

## 지원 버전

Steam 윈도우판 v 1.206입니다. 버전은 메인 메뉴 오른쪽 아래에서 볼 수 있습니다. 게임이 업데이트되면 새로 생기거나 바뀐 문구는 영어로 나옵니다.

## 설치

1. [Releases](../../releases)에서 `Duskers_Korean_v0.9.2.zip`을 내려받습니다.
2. 게임을 끕니다.
3. Steam 라이브러리에서 Duskers를 마우스 오른쪽 단추로 누르고 **관리 → 로컬 파일 보기**를 엽니다.
4. `Duskers.exe`가 있는 폴더에 압축 파일의 내용을 모두 풉니다.
5. 평소처럼 Steam에서 게임을 켭니다.

게임 원본 파일은 바꾸지 않고 파일을 더하기만 합니다. 새 버전이 나오면 같은 방법으로 덮어쓰면 됩니다.

## 제거

게임을 끄고 게임 폴더에서 아래 항목을 지웁니다.

```
BepInEx
DuskersKR_LICENSES
DuskersKR_README.txt
DuskersKR_FILES.txt
winhttp.dll
doorstop_config.ini
.doorstop_version
```

다른 BepInEx 모드를 함께 쓰고 있다면 `BepInEx\plugins\DuskersKR` 폴더와 `BepInEx\patchers\DuskersKR.Patcher.dll`만 지웁니다.

## 알아 두기

- 아직 1.0이 아닌 시험판입니다. 전투, 긴 플레이, 엔딩, 도전 메뉴와 순위표는 충분히 확인하지 못했습니다.
- 이미 읽은 이야기 기록은 세이브에 저장됩니다. 패치를 지워도 읽은 기록은 한글로 남을 수 있고, 패치 전에 읽은 기록은 영어로 남습니다.
- 한글이 나오지 않으면 게임 폴더의 `BepInEx\LogOutput.log`를 확인하세요.
- 어색한 문장이나 영어로 남은 문구를 찾으면 [Issues](../../issues)에 화면 사진과 함께 알려 주세요.

## 사용한 도구와 글꼴

- BepInEx 5.4.23.6, HarmonyX, MonoMod, Mono.Cecil (MIT)
- [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop) (LGPL 2.1)
- Orbit (SIL OFL 1.1)를 고친 글꼴 "DuskersKR"

라이선스 전문은 압축 파일의 `DuskersKR_LICENSES` 폴더에 있습니다.

Duskers의 저작권은 Misfits Attic에 있습니다. 이 패치는 Misfits Attic과 관계없는 팬 제작물이며, 게임을 실행하려면 정식으로 구입한 Duskers가 필요합니다.
