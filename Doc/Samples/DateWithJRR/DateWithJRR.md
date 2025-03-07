# 르르와 연애중

## 말머리

`르르와 연애중`, `르르와 연애중 2`, `챠니와 두근두근`, `세구와 연애중` 컨텐츠에 사용된 트리거 샘플입니다.  

간단한 '링크 재생 UI', '선택지 버튼이 있는 자리' 기능이 구현돼있습니다.  

## How to Use

### 0. 준비

#### USharpVideo

비디오 플레이어로 [USharpVideo](https://github.com/MerlinVR/USharpVideo)를 사용했습니다. 때문에 해당 에셋을 먼저 프로젝트에 임포트해야합니다.  

#### Sample Import

![image](https://github.com/user-attachments/assets/25900750-17fa-4057-9675-283911e37da4)

Unity Menu 에서 Window -> Package Manager 를 눌러 Package Manager 창을 엽니다.  

![image](https://github.com/user-attachments/assets/43b30af7-bcd3-40bf-98ca-85ad7b87c775)

프로젝트에 설치된 Package 중 WRChat - Woodon 을 찾습니다.  

![image](https://github.com/user-attachments/assets/ae9fa544-b6c3-4457-9ebc-94d4b938879b)

Sample 탭을 누르고, `르르와 연애중` 샘플을 찾습니다.  
Import를 눌러 샘플을 프로젝트에 임포트합니다.  

![image](https://github.com/user-attachments/assets/e36d2900-a2b4-4cdd-8fad-da6909cfd37a)

설치된 파일 중 `DateWithJRR` 프리팹을 찾아 씬에 배치합니다.  

---

### 1. 설정

![image](https://github.com/user-attachments/assets/0d22f97f-fc5b-4f3c-8e22-f76727cb2049)

오브젝트는 Hierarchy 우측 상단의 검색 기능을 이용하면 쉽게 찾을 수 있습니다.  

#### 문제 데이터 설정

![image](https://github.com/user-attachments/assets/42b9b143-41f7-4554-83d2-4b165d089b73)

위 UI들에 들어갈 이미지를 설정할 수 있습니다.  

![image](https://github.com/user-attachments/assets/2951ed03-c92a-4e89-83ea-22faffc8087b)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트 하나를 찾습니다.  
`DateWithJRR/Trigger/DateWithJRR_Manager/QuizDatas`.  

![image](https://github.com/user-attachments/assets/4e4e83d6-3304-4a4c-9b51-d9d7ebba1b37)

QuizDatas의 자식 오브젝트로 존재하는 `QuizData [1]`, `QuizData [2]`, `QuizData [3]` 은 각각 문제 1번, 문제 2번, 문제 3번 데이터를 의미합니다.  
추가로 사용할 문제 수 만큼 `QuizData` 오브젝트를 복제합니다.  
기존 `QuizData`를 수정해도 됩니다.  

![image](https://github.com/user-attachments/assets/7c1a7266-29c9-47c1-a750-4ac2326716a8)

`QuizData`는 QuizDatas 오브젝트의 자식 오브젝트로 존재해야 합니다.  
QuizDatas의 자식 오브젝트 차례대로 1번 문제, 2번 문제, ... 가 됩니다.  
문제 수는 제한이 없습니다.  

![image](https://github.com/user-attachments/assets/769001dc-17dc-4707-8db4-28dad837997a)
![image](https://github.com/user-attachments/assets/a855af3d-59e3-4520-865f-c97342b69283)

> [!TIP]
> 복제한 `QuizData` 오브젝트들의 이름을 `QuizData [1]`, `QuizData [2]`, ... 같은 네이밍 규칙으로 적용하고 싶다면. 원하는 만큼 오브젝트를 복제한 이후, `QuizDatas` 컴포넌트 중 `Game Object Name Changer`를 우클릭, 나타나는 메뉴 중 맨 아래 `ChangeChildsName`을 눌러보세요.  

![image](https://github.com/user-attachments/assets/f5e5f914-881e-42d8-b309-e6b52cbba7ee)

`QuizData` 에는 여러 가지 옵션이 있습니다.  
그 중 `Sprite`와 `Sprites`, 두 가지 옵션만 보면 됩니다.  

`Sprite`는 스크린에 띄워질 문제지 UI를 설정하는 옵션입니다.  

`Sprites`는 Overlay Canvas로 띄워질 세부 지문 UI를 설정하는 옵션입니다.  
`Sprites`는 샘플 기준 1개 ~ 5개까지 설정할 수 있습니다.  
(5개 초과 혹은 0개만 설정하더라도 문제는 없습니다. 5개를 초과하는 경우 실제로 반영되지는 않습니다.)  

#### 영상 링크 설정

![image](https://github.com/user-attachments/assets/aedec071-b362-4aa3-9ea9-4c11a62897a4)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트 하나를 찾습니다.  
`DateWithJRR/Mesh/WVideoPlayer/WVideoPlayerController/VideoDatas`.  

![image](https://github.com/user-attachments/assets/67d91072-f600-4c45-8663-753d349e1ea5)

VideoDatas의 자식 오브젝트로 존재하는 `VideoData [1]`, `VideoData [1-1]`, `VideoData [1-2]`, ... `VideoData [2]`, ... 는 각각 '문제 1번 질문 영상', '문제 1번의 1번째 선택지 영상', '문제 1번의 2번째 선택지 영상', '문제 2번 질문 영상' 데이터를 의미합니다.  
추가로 사용할 문제와 해당 문제의 선택지 수 만큼 `VideoData` 오브젝트를 복제합니다.  
기존 `VideoData`를 수정해도 됩니다.  

`VideoData`는 VideoDatas 오브젝트의 자식 오브젝트로 존재해야 합니다.  
VideoData의 자식 오브젝트 순서는 UI에 영상 재생 버튼들이 배치되는 순서에 영향을 미칩니다.  
영상 데이터 수 자체에 제한은 없지만, [영상 재생 UI](#영상-플레이어-UI)에 표현될 수 있는 영상 재생 버튼의 수에는 제한이 있습니다. (96개)  
96개보다 더 많은 수의 영상을 넣고 싶다면 [여기를 참고하세요.](#더-많은-수의-영상-재생-버튼이-필요합니다)  

![image](https://github.com/user-attachments/assets/b5e9f51d-91e1-45aa-b8de-3bc61c393804)

`VideoData` 에는 여러 가지 옵션이 있습니다.  
그 중 `Name`와 `VRC Url`, 두 가지 옵션만 보면 됩니다.  

`Name`는 [영상 재생 버튼 UI](#영상-플레이어-UI)에 적혀질 텍스트를 설정하는 옵션입니다.  
예를 들어, 1번 질문 영상이라면 `1`, 3번 질문 2번째 선택지 영상이라면 `3-2` 이렇게 적을 수 있습니다.

`VRC Url`는 재생할 영상의 링크를 설정하는 옵션입니다.  

![image](https://github.com/user-attachments/assets/b46e7994-fad4-44a0-9504-76baf5e180a3)

> [!TIP]
> 만약 개인 서버에 영상을 올리실 계획이시라면, VideoDatas 오브젝트의 `DateWithJRR_EditorTime` 스크립트를 확인해보세요. 해당 스크립트는 `VideoData` 오브젝트의 오브젝트 이름을 가져와 분석하고, 이를 바탕으로 `VideoData`의 `Name` 옵션과 `VRC Url` 옵션을 설정하는 기능을 가지고 있습니다.  

일일이 `Name` 옵션을 설정하고, 영상 링크를 `VRC URL`에 옮겨적어야 하는 수고를 조금이나마 덜어줍니다.  

관심이 있으시다면..  

`VideoData`들의 네이밍 규칙을 앞서 소개한 것과 조금 달리,  
`VideoData [01-00]` (질문), `VideoData [03-02]` 같은 네이밍으로 설정하세요.  

개인 서버에 올릴 영상 파일들을 다음과 같은 규칙으로 업로드 해보세요.  
`{서버 주소}/{문제 번호}/{문제 번호}_{선택지 번호}{확장자}`  

이후 VideoDatas 오브젝트의 `DateWithJRR_EditorTime` 스크립트에서 옵션을 설정합니다.  
`Uri Prefix`에 서버 주소를, `Extension`에 영상 확장자를 적어주세요.  

![image](https://github.com/user-attachments/assets/7aebaae8-d8cd-44bb-8c2e-282871ebeff3)

`DateWithJRR_EditorTime` 스크립트를 우클릭하고 나오는 메뉴에서, 맨 아래 `Update Data` 버튼을 클릭하세요.  

#### 자리 설정

![image](https://github.com/user-attachments/assets/d36594c0-fec5-4a95-be5c-d648536a5424)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트 하나를 찾습니다.  
`DateWithJRR/Trigger/DateWithJRR_Manager/QuizSeats`.  

![image](https://github.com/user-attachments/assets/0f2dae9c-c1d3-4afb-adbb-72beaa020bbb)

QuizSeats 자식 오브젝트로 존재하는 `DWJ_Seat [1]`, `DWJ_Seat [2]`, `DWJ_Seat [3]`, ... 은 각각 자리 1번, 자리 2번, 자리 3번을 의미합니다.  
기본적으로 6개 존재합니다.  
추가로 사용할 자리 수 만큼 `DWJ_Seat` 오브젝트를 복제합니다.  

`DWJ_Seat`는 QuizSeats 오브젝트의 자식 오브젝트로 존재해야 합니다.  
자리 수는 제한이 없습니다.  

> [!TIP]
> 복제한 `DWJ_Seat` 오브젝트들의 이름을 `DWJ_Seat [1]`, `DWJ_Seat [2]`, ... 같은 네이밍 규칙으로 적용하고 싶다면. 원하는 만큼 오브젝트를 복제한 이후, `QuizSeats` 컴포넌트 중 `Game Object Name Changer`를 우클릭, 나타나는 메뉴 중 맨 아래 `ChangeChildsName`을 눌러보세요. 

`DWJ_Seat`를 월드 내 원하는 곳으로 옮기세요.  

![image](https://github.com/user-attachments/assets/6e73693f-26a5-42c7-8605-2d03ea9b9a44)

`DWJ_Seat` 에는 여러 자식 오브젝트가 있습니다.  
그 중 `Buttons`와 `[WSCanvas] SeatScreen`, `[WSCanvas] ExpectedAnswer` 세 가지 오브젝트만 보면 됩니다.  

![image](https://github.com/user-attachments/assets/8f1f88b2-bbdb-4676-b608-0c78a04b5c15)

> [!TIP]
> `DWJ_Seat` 오브젝트는 프리팹입니다. 만약 모든 `DWJ_Seat`에 대해 수정 사항을 적용하고 싶다면, `DWJ_Seat` 프리팹을 열어 수정해주세요. 배치된 모든 `DWJ_Seat`에 반영됩니다.  

![image](https://github.com/user-attachments/assets/b2188307-168f-4aa6-a685-b207c6eb002b)

`Buttons`는 자리마다 배치되는 버튼 오브젝트입니다.  
`Buttons`의 자식 오브젝트로 존재하는 `[Button] SelectAnswer` 가 버튼입니다.  
기본적으로 `Mesh Renderer`가 비활성화 돼 있으며, 이 상태로 오브젝트 자체가 토글 됩니다.  

`Buttons`와 `[Button] SelectAnswer`를 월드 내 원하는 곳으로 옮기세요.  

![image](https://github.com/user-attachments/assets/a5bb3269-5af1-4eb8-ae0b-dce89dfedb27)

> [!WARNING]
> `[Button] SelectAnswer [1]`는 누르면 1번 선택지가, `[Button] SelectAnswer [2]`는 누르면 2번 선택지가 선택되도록 설정되어 있습니다. 각 버튼 오브젝트에서 `Send Evnet On Interact` 컴포넌트의 `Callbacks` 옵션의 첫 번째 요소를 확인해보세요. '`SelectAnswer` + 선택지 숫자'로 적혀있어야 의도대로 동작합니다.  

![image](https://github.com/user-attachments/assets/b4eaee15-b434-4a8d-8fe2-a3e68d7c3532)

`[WSCanvas] SeatScreen`과 `[WSCanvas] ExpectedAnswer`는 각각 자리에서 보이는 자리 스크린, 진행자 입장에서 보는 자리 스크린입니다.  

![image](https://github.com/user-attachments/assets/16c33452-e9e8-4a31-b3c8-25c215eb0363)
![image](https://github.com/user-attachments/assets/da472b23-1ddf-4daa-bc22-6f8fba0ed362)
![image](https://github.com/user-attachments/assets/dec2e328-036d-4ccb-9667-e7fc5fd61712)

만약 스크린에 보이는 텍스트의 색을 바꾸고 싶다면,  
각 스크린의 `[Text] ExpectedAnswerText` 오브젝트에서 `TextMeshPro - Text (UI)` 컴포넌트의 `Vertex Color` 옵션을 수정하세요.  

`[WSCanvas] SeatScreen`과 `[WSCanvas] ExpectedAnswer`를 월드 내 원하는 곳으로 옮기세요.  

#### 카메라 설정

![image](https://github.com/user-attachments/assets/63958b80-dd15-4fa4-9ba1-97b7f4a2ca58)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트 하나를 찾습니다.  
`DateWithJRR/[WCameraManager]/VirtualCameras`.  

![image](https://github.com/user-attachments/assets/3a761f98-4859-47a2-9387-5b32ddf5102c)

VirtualCameras 자식 오브젝트로 존재하는 `[WCameraData] [1]`, `[WCameraData] [2]`, `[WCameraData] [3]`, ... 은 각각 1번 카메라, 2번 카메라, 3번 카메라를 의미합니다.  
기본적으로 '1: 모든 패널을 비춤', '2: 진행자 기준 왼쪽 3명', '3: 진행자 기준 오른쪽 3명' 카메라가 설정되어 있습니다.  
추가로 사용할 카메라 수 만큼 `[WCameraData]` 오브젝트를 복제합니다.  
기존 `[WCameraData]`를 수정해도 됩니다.  

![image](https://github.com/user-attachments/assets/ac2219f8-6758-48a4-9be9-aeb5d845b199)

`[WCameraData]` 오브젝트를 복제하는 경우, 단축키 설정을 바꿔줘야 합니다.  
복제한 `[WCameraData]` 오브젝트의 `WCameraData` 컴포넌트의 `Key Code` 옵션에서 원하는 키를 설정합니다.  

`[WCameraData]`는 VirtualCameras 오브젝트의 자식 오브젝트로 존재해야 합니다.  
카메라 수는 제한이 없습니다.  

![image](https://github.com/user-attachments/assets/fd5d5132-7d84-4fa3-819e-1415e6396b65)

> [!TIP]
> 복제한 `[WCameraData]` 오브젝트들의 이름을 `[WCameraData] [1]`, `[WCameraData] [2]`, ... 같은 네이밍 규칙으로 적용하고 싶다면.  
> 원하는 만큼 오브젝트를 복제한 이후, `VirtualCameras` 컴포넌트 중 `Game Object Name Changer`를 우클릭, 나타나는 메뉴 중 맨 아래 `ChangeChildsName`을 눌러보세요.  

각 `[WCameraData]`를 월드 내 원하는 곳으로 옮기세요.  

> [!TIP]
> 현재 Scene View의 시점을 `[WCameraData]` 카메라로 비추고 싶다면 참고하세요. 특정 오브젝트를 Hierachy에서 선택한 후, Scene View에서 원하는 시점을 바라보고 `Ctrl + Shift + F`를 누르면 해당 오브젝트가 Scene View 시점으로 회전합니다. 물론 `[WCameraData]`의 `CinemachineVirtualCamera` 컴포넌트의 `Lens`.`Vertical FOV` 값에 따라서 조금씩 차이가 있을 수 있습니다. 또한 Unity Editor에서 보이는 카메라 화면은 VRChat 인 게임에서 달라보이기도 합니다. 프로젝트가 어느정도 준비 됐다면, 빌드 테스트를 통해 카메라가 어떤지 확인해보세요.

#### 텔레포트 설정

![image](https://github.com/user-attachments/assets/4a870d4c-ba9d-451c-9ee0-525a5d42985f)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트를 찾습니다.  

`DateWithJRR/[TP] Spawn to Main`.  
(주연시 맵 기준, 스폰에서 메인 룸으로 향하는 텔레포트)  

`DateWithJRR/[TP] Main to Staff`.  
(주연시 맵 기준, 메인 룸에서 스태프 룸으로 향하는 텔레포트)  

![image](https://github.com/user-attachments/assets/993b18e6-1243-4bf9-8e58-9700fb77b80d)

버튼 / 콜라이더와 텔레포트 위치를 월드 내 원하는 곳으로 옮기세요.  

버튼 / 콜라이더 : `TP 오브젝트/[Pivot]/[TeleportTo] Mesh`  
텔레포트 위치 : `TP 오브젝트/[Pos] TP Pos`  

#### 단축키 설정

![image](https://github.com/user-attachments/assets/36639cde-19fa-4d81-8a9a-ee27ad4aecb2)

풀 스크린 토글 단축키  
`DateWithJRR/Trigger/DateWithJRR_Manager/Fullscreen/[Key] Fullscreen Toggle`  
`[Key] Fullscreen Toggle` 오브젝트에서 `Send Event On Key Input` 컴포넌트의 `Key Code`를 원하는 키로 설정하세요.  

카메라에 관한 단축키 설정은 [여기](#카메라-설정)를 참고하세요.  

#### 대기 화면 UI, 크레딧 UI 설정

![image](https://github.com/user-attachments/assets/5ae418e1-06d8-4821-9108-fec05f5642b7)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트를 찾습니다.  

![image](https://github.com/user-attachments/assets/aae11179-0dc7-422e-93bb-b7482dd59aae)

`DateWithJRR/Trigger/DateWithJRR_Manager/Hider/[SpriteList] Hider`.  
각 스크린에 표시될 대기 화면 UI를 설정할 수 있습니다.  
`[SpriteList] Hider` 오브젝트에서 `Sprite List` 컴포넌트의 `Sprites` 옵션의 첫 번째 항목을 원하는 대기화면 UI로 설정하세요.  

![image](https://github.com/user-attachments/assets/476638a3-8e0b-42ee-9b75-caa25ea6d45a)

`DateWithJRR/Trigger/DateWithJRR_Manager/Credit/[SpriteList] Credit`.  
각 스크린에 표시될 크레딧 UI를 설정할 수 있습니다.  
`[SpriteList] Credit` 오브젝트에서 `Sprite List` 컴포넌트의 `Sprites` 옵션의 첫 번째 항목을 원하는 대기화면 UI로 설정하세요.  

---

### 2. 컨텐츠 진행 / UI 설명

기능 조작 / 오퍼레이터를 기준으로 설명합니다.  
[`[TP] Main to Staff` 텔레포트 버튼](#텔레포트-설정) 등을 이용해 스태프 룸으로 진입합니다.  

![image](https://github.com/user-attachments/assets/aa897da3-31f6-4c59-a165-1d0eac40ee6e)

왼쪽부터 설명합니다.  

#### 주르르 (진행자) 설정 UI

![image](https://github.com/user-attachments/assets/68bbd5e6-e770-437a-ab8a-49e1f6087f86)

선택한 플레이어는 [세부 지문 UI](#문제-데이터-설정)가 보이지 않게 됩니다.  
그 외 기능은 없습니다.  

`주연시 1` 컨텐츠 진행 당시, 주르르님 화면에서는 OBS를 통해 투표 기능 UI을 따로 띄웠었습니다.  
투표 UI와 세부 지문 UI가 겹쳐보이지 않도록 하기 위해 필요했던 기능입니다.  

#### 영상 플레이어 UI

![image](https://github.com/user-attachments/assets/6cd57380-e98f-4fbe-8ec1-c2a274871053)

미리 설정해둔 [영상 링크](#영상-링크-설정)들을 버튼을 눌러 재생할 수 있는 기능입니다.  
UI 상단에 위치한 USharpVideo와 연결되어 있습니다.  

#### 대기 / 선택 UI

![image](https://github.com/user-attachments/assets/0fb958a8-c9fa-490f-a26b-69a8ef4939f9)

각 자리에 선택지 선택 버튼을 활성화 할지 여부를 결정하는 기능입니다.  

`대기` UI 버튼: 각 자리의 선택지 선택 버튼을 비활성화하고, 선택한 선택지도 초기화합니다.  
`선택` UI 버튼: 각 자리의 선택지 선택 버튼을 활성화합니다.  

#### 세부 지문 UI

![image](https://github.com/user-attachments/assets/6106f790-58ff-4f16-883b-5f0ce42da26f)

`위쪽 노란 텍스트`: 현재 선택된 문제 번호를 표시합니다. 컨텐츠 진행 도중 메모로 사용하기 좋습니다.  

`<` `<<` `>` `>>` 버튼: 문제 번호를 설정합니다.  

`아래쪽 노란 텍스트`: 현재 선택된 선택지 번호를 표시합니다. `0`은 표시하고 있지 않음을 의미합니다.  

`1` ~ `5` 버튼: 각 선택지 번호를 선택하는 버튼입니다. 선택 시 해당 선택지의 세부 지문이 UI로 표시됩니다.  
`X` 버튼: 세부 지문 UI를 끄는 버튼입니다.  

#### Global Stuffs

![image](https://github.com/user-attachments/assets/ba48cb2e-6d4f-4a8f-a705-a0436be4e6a6)

- `풀스크린 ON`: 모든 플레이어가 강제로 풀 스크린을 키도록 합니다.
- `풀스크린 OFF`: 모든 플레이어가 강제로 풀 스크린을 끄도록 합니다.

참고: 위 두 기능은 Udon Network Event를 이용합니다.  
즉, 월드를 나갔다 들어오면 상태가 저장되지 않습니다.  

- `스크린 UI 토글`: 스크린의 UI를 토글합니다. 스크린 UI가 비활성화 됐다면, 영상 화면이 나옵니다.
- `스크린 대기 화면 토글`: 스크린의 대기화면 UI를 토글합니다. 대기화면 UI가 비활성화 됐다면, 문제지 UI가 나옵니다.
  - `스크린 대기 화면 토글`은 `스크린 UI 토글`에 종속적입니다. `스크린 대기 화면 토글`이 켜져있더라도 `스크린 UI 토글`가 꺼져있으면 보이지 않습니다.
- `크레딧 토글`: 스크린의 크레딧 UI를 토글합니다. 스크린 UI에서 가장 위에 표시됩니다.
  - `크레딧 토글`은 `스크린 UI 토글`에 종속적입니다. `크레딧 토글`이 켜져있더라도 `스크린 UI 토글`가 꺼져있으면 보이지 않습니다.

참고: 위 기능들은 WBool (`[UdonSynced] bool`)을 이용합니다.  
즉, 월드를 나갔다 들어와도 상태가 저장됩니다.  

#### Local Stuff

![image](https://github.com/user-attachments/assets/42be0bfa-d133-47b5-8b10-9bf06085743a)

- `F1 키로 토글` 텍스트: 풀스크린을 로컬로 토글 가능하다는 것을 알려줍니다.
  - 텍스트 그대로, 키보드 `F1` 키로 사용 가능합니다.
  - 단축키 변경은 [여기](#단축키-설정)를 참고하세요.

---

### 3. 기타 참고

#### 컴포넌트 옵션에 UI/이미지/텍스쳐가 안들어가집니다

![image](https://github.com/user-attachments/assets/59f9d553-4619-48f1-8228-86ab6783d607)

이 글에서 언급된 모든 UI 관련 옵션은 `Sprite` 타입 입니다.  
UI/이미지/텍스쳐 옵션 중 `Texture Type`을 `Sprite (2D and UI)`로 설정하고 다시 시도해주세요.  

#### 더 많은 수의 영상 재생 버튼이 필요합니다

![image](https://github.com/user-attachments/assets/a9909547-e26d-4967-998c-aab24c234976)

씬에 배치된 `DateWithJRR` 프리팹에서 오브젝트 하나를 찾습니다.  
`DateWithJRR/Mesh/[WSCanvas] Staff/[Block] Staff/[UIWVideoPlayerController]`.  

해당 오브젝트의 Transform 컴포넌트에서 Height을 조정합니다.  
이후 `DateWithJRR/Mesh/[WSCanvas] Staff/[Block] Staff/[UIWVideoPlayerController]/VideoButtons`의 자식 오브젝트로 존재하는 `[Button] VideoButton ~` 오브젝트들 중 아무 것이나 선택하여, 필요한 만큼 복제합니다.  

#### 영상 재생과 관련한 기록

과거 VRChat 비디오 플레이어에서 Youtube 영상을 틀면 화질이 좋지 않게 나오는 문제가 있었습니다.  
`주연시 1` 컨텐츠 진행 당시, 화질 문제로 인해 개인 서버에 영상을 업로드하고 재생했습니다.  

개인 서버에서 영상을 재생하면 좋은 화질로 재생할 수 있었지만,  
VRChat 플레이어 개인마다 로딩 속도에 큰 차이가 있는 것 같습니다.  

개인 서버를 사용한 `주연시 1`, `주연시 2`, `고연시` 모두 딜레이가 조금씩 생겼습니다.  

최근 들어서는 USharpVideo를 Stream 모드로 설정하고 Youtube 영상을 틀면,  
나름 꽤 좋은 화질로 재생되는 것을 확인할 수 있습니다.  

`챠니와 두근두근` 컨텐츠에서는 컨텐츠 당일 급히 Youtube로 영상을 재업로드하여 사용했습니다.  
영상 앞뒤로 검은 빈 화면을 몇 초씩 추가하여, 혹시 모를 딜레이도 대비했습니다.  

영상 앞뒤로 진행 상 마가 좀 뜨긴했지만, 결론적으로 개인 서버를 사용했을 때보다 좀 더 안정적으로 진행할 수 있었습니다.  

컨텐츠 당일 VRChat / Youtube / 개인 서버 상태에 따라 차이가 있을 수 있습니다.  

## 말꼬리

250305 - 카모뜨린.  
Unity 2022.3.22f1, Woodon v0.1.13  
