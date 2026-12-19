# Animation Event Tool

Unity 캐릭터 애니메이션에 이펙트, 히트 판정, 재생 속도 같은 이벤트를 타임라인 방식으로 배치하고, JSON으로 저장해 런타임에서 재생하는 에디터 툴입니다.

> 포트폴리오 열람용으로 공개한 소스 코드입니다. 캐릭터, 이펙트 등의 에셋은 포함되어 있지 않습니다.

## 주요 기능

- **타임라인 에디터**: 애니메이션 클립을 프레임 단위로 탐색하면서 이벤트 트랙을 추가하고 구간을 조절합니다.
- **이벤트 종류**
  - 이펙트: 본 부착, 위치·회전 오프셋, 분리 시점, 비활성화 방식 설정
  - 히트 판정: Ray, Sphere, Box, Capsule 범위와 다단 히트 설정
  - 애니메이션 속도: 구간별 재생 속도 변경
- **이벤트 그룹**: 여러 이벤트를 그룹으로 묶어 관리합니다.
- **JSON 저장/로드**: 프리팹별 이벤트 데이터를 JSON 파일로 저장하고, 런타임에서 같은 데이터를 읽어 재생합니다.
- **보조 툴**: 하위 오브젝트 On/Off 툴, 씬 뷰 기즈모 유틸리티

## 폴더 구조

| 경로 | 내용 |
| --- | --- |
| `AniEventControlTools/AniEventTool/Editor` | 에디터 창, 타임라인, 트랙 GUI, 인스펙터 |
| `AniEventControlTools/AniEventTool/Runtime` | 이벤트 데이터, 트랙 에셋, 런타임 컨트롤러 |
| `AniEventControlTools/SimpleEffectActiveTool` | 하위 오브젝트 On/Off 툴 |
| `AniEventTool_ProjectRelated` | 프로젝트별 이벤트를 추가하는 확장 예시 |
| `GizmoTool` | 범위 표시용 기즈모와 셰이더 |

## 설계

```text
AniEventBase (데이터)  →  AniEventTrack<T> (편집용 에셋)  →  EventTrackGUI<T> (타임라인 표시)
        ↓
AniEventController<T> (런타임 재생)
```

- 데이터, 편집용 트랙, 화면 표시를 분리했습니다.
- 에디터는 `TypeCache`로 트랙 타입을 찾아 이벤트와 연결합니다. 그래서 툴 본체를 고치지 않고 새 이벤트를 추가할 수 있습니다.
- 확장 예시는 `AniEventTool_ProjectRelated`의 `PR_GameEvent`, `PR_GameEventTrack`, `PR_GameEventTrackGUI`를 참고하세요.

## 사용 방법

Unity 2022.3 LTS를 기준으로 합니다.

1. 이 저장소의 폴더를 Unity 프로젝트의 `Assets` 아래에 복사합니다.
2. `AniEventController<T>`를 상속한 컴포넌트를 만들어 `Animator`가 있는 캐릭터 프리팹에 추가합니다.

   ```csharp
   using AniEventTool;

   public class PlayerAniEventController : AniEventController<Player> { }
   ```

3. 프리팹을 `Assets/Resources` 아래에 둡니다.
4. `Preferences > AniEventTool`에서 JSON 저장 경로를 지정합니다. 런타임에서는 `Resources/JsonDatas/<프리팹 이름>`을 읽으므로 `Assets/Resources/JsonDatas`로 지정합니다.
5. `Tools > 애니 이벤트 에디터`를 열고 프리팹과 클립을 선택해 이벤트를 편집합니다.

단축키: `Ctrl+S` 저장, `Delete` 선택한 트랙 삭제

### 선택 사항

| Scripting Define | 설명 |
| --- | --- |
| `USE_UNITASK` | 이펙트 갱신에 코루틴 대신 [UniTask](https://github.com/Cysharp/UniTask)를 사용합니다. UniTask 설치가 필요합니다. |
| `USE_CHJ_SOUND` | 사운드 이벤트를 활성화합니다. 필요한 `SoundManager`는 이 저장소에 포함되어 있지 않습니다. |

## 알려진 제한

- 현재 소스는 Unity 에디터 환경을 기준으로 합니다. 플레이어 빌드를 하려면 런타임 어셈블리의 에디터 전용 코드를 추가로 분리해야 합니다.
- Capsule 히트 범위는 씬 뷰에 정확히 표시되지 않습니다.

## 외부 코드

외부 코드의 출처와 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 정리했습니다.
