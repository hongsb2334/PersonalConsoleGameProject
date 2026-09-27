<div align="center">

# 🎯 Tears — 2nd Project

### 랜덤 던전과 다양한 적 AI가 추가된, 콘솔(cmd) 환경 로그라이크 슈팅 게임

랜덤 던전 생성 · A* 길찾기 · 5종 적 AI(추적/돌진/선회/배회/보스) · 장애물 & 미니맵 · 회복 아이템을 갖춘, *Binding of Isaac*에서 영감을 받은 콘솔 슈팅 게임의 2차 프로젝트

[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus)](https://isocpp.org/)
[![Engine](https://img.shields.io/badge/Engine-CraftEngine-313131?style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Platform-Windows%20Console-lightgrey?style=for-the-badge&logo=windows)](#)
[![Branch](https://img.shields.io/badge/Branch-2nd--project-orange?style=for-the-badge&logo=git)](#)

</div>


<br>

<div align="center">
  <img src="https://velog.velcdn.com/images/hongsb2334/post/834f6ddb-134f-4d20-9494-ecf17ae7a409/image.gif" alt="Tears 2nd Project Gameplay" width="90%">
</div>

<br>

## 📋 목차

- [소개](#-소개)
- [게임 정보](#-게임-정보)
- [조작법 & 승패 조건](#-조작법--승패-조건)
- [1차 프로젝트 대비 달라진 점](#-1차-프로젝트-대비-달라진-점)
- [주요 기능](#-주요-기능)
  - [절차적 던전 생성 시스템](#-절차적-던전-생성-시스템)
  - [적 AI 시스템](#-적-ai-시스템)
  - [A\* 길찾기 시스템](#-a-길찾기-시스템)
  - [Room 구조 리팩터링](#-room-구조-리팩터링)
  - [장애물 & 미니맵](#-장애물--미니맵)
  - [아이템 & Damageable 전투 시스템](#-아이템--damageable-전투-시스템)
  - [GameInstance / RunState](#-gameinstance--runstate)
  - [사운드 시스템](#-사운드-시스템)
- [아키텍처 변화](#-아키텍처-변화)
- [개발 일정](#-개발-일정)
- [트러블슈팅](#-트러블슈팅)
- [잘했던 점 / 부족한 점](#-잘했던-점--부족한-점)
- [다음에 시도해보고 싶은 것](#-다음에-시도해보고-싶은-것)
- [기술 스택](#-기술-스택)
- [시작하기](#-시작하기)
- [프로젝트 구조](#-프로젝트-구조)
- [개발 회고](#-개발-회고)

<br>

## 📖 소개

1차 프로젝트에서는 로그라이크 게임의 "껍데기"만 만들어 두었다면, 2차 프로젝트에서는 그 위에 실제로 게임을 굴러가게 하는 시스템들을 채워 넣었습니다. 게임 컨텐츠 자체는 1차와 거의 같지만, 고정돼 있던 맵이 매번 랜덤으로 생성되고, 한 가지뿐이던 적 패턴이 여러 개로 늘었으며, 장애물을 피해 길을 찾는 A* 적이 새로 추가되었습니다.

<br>

## 🗂 게임 정보

| 항목 | 내용 |
|---|---|
| 게임명 | Tears |
| 개발 기간 | 2026.09.02 ~ 2026.09.08 |
| 기술 스택 | C++ |
| 플랫폼 | Windows (콘솔 cmd) |
| 장르 | 로그라이크 슈팅 |
| 개발 인원 | 개인 프로젝트 |
| GitHub | [2nd-project 브랜치](https://github.com/hongsb2334/PersonalConsoleGameProject/tree/2nd-project) |

<br>

## 🎮 조작법 & 승패 조건

| 키 | 동작 |
|---|---|
| 방향키 | 이동 |
| Space | 발사 |
| ESC | 게임 종료 |

던전을 돌파하면서 적들을 물리치고 Boss까지 처치하면 승리, 그 전에 체력이 모두 닳는다면 패배합니다.

<br>

## 🔄 1차 프로젝트 대비 달라진 점

| 구분 | 1차 프로젝트 (master) | 2차 프로젝트 (2nd-project) |
|---|---|---|
| 던전 구조 | 고정 배치, `Room`/`Room2`/`Room3`/`Room4`처럼 방마다 클래스를 따로 두고 문 연결을 직접 하드코딩 | **BFS 기반 랜덤 트리 확장**으로 매번 다른 던전 생성 |
| 방 클래스 | 방 종류만큼 클래스 증가 | `StartRoom` / `Room` / `BossRoom` **3개로 통합**, `RoomNode` 정보를 받아 동적으로 배치 |
| 적 종류 | 플레이어에게 다가오는 패턴 하나뿐 | **5종 AI** (Chaser / Charger / Orbiter / Wanderer / AStarEnemy) + Boss |
| 길찾기 | 없음 | **A\* 알고리즘 직접 구현**, 장애물을 피해 플레이어에게 접근 |
| 맵 요소 | Room/Door만 존재 | **Obstacle(장애물)**, **미니맵**, **HealItem** 추가 |
| RunState | HP, 스폰 위치만 유지 | **DungeonMap 소유 + 현재 방(currentRoom) 추적** 기능 추가 |

<br>

## ✨ 주요 기능

### 🗺 절차적 던전 생성 시스템

- *Binding of Isaac* 1편의 랜덤 맵 생성 방식을 참고해 **BFS 기반 랜덤 트리 확장**으로 던전을 생성
- 통로 대신 문으로 방과 방을 바로 이어 붙이는 구조를 살리기 위해, 문을 랜덤한 방향으로 내고 그 방향으로 다음 방을 확장하는 방식을 채택
- `DungeonMap`이 그리드 좌표(`GridCoord`) 기반 해시맵으로 방 노드(`RoomNode`)를 관리하며, 최대 방 개수/재시도 횟수를 인자로 받아 생성에 실패하면 재시도
- 각 `RoomNode`는 인접 4방향 포인터, 클리어 여부, 방 간 거리(`distance`)를 가지고 있어 가장 먼 방을 **보스방**으로, 더 이상 확장 불가능한 방들을 **끝방 리스트**로 자동 분류
- 이 생성 방식으로 만들어지는 던전은 루프 없는 트리 구조라 두 방 사이 경로가 항상 하나뿐이라는 특징이 있음 (아래 [아키텍처 변화](#-아키텍처-변화) 참고)
- 재입장 시에도 장애물 배치가 유지되도록 방마다 고유한 `roomSeed`를 부여

### 🧠 적 AI 시스템

1차에서는 플레이어에게 다가오는 패턴 하나뿐이라 전투가 늘 방 가장자리(스폰 위치)에서 벌어졌는데, 이 문제를 해결하고 컨텐츠 다양성도 확보하기 위해 이동 패턴을 여러 종으로 분리했습니다.

| 적 종류 | 특징 |
|---|---|
| `ChaserEnemy` | 플레이어를 향해 직선으로 추적 |
| `ChargerEnemy` | Idle → Ready → Dash 상태 머신으로 대기 후 돌진, 충돌 시 0.5초 무적 쿨다운 |
| `OrbiterEnemy` | 플레이어와 일정 반경을 유지하며 선회 |
| `WandererEnemy` | 플레이어 위치와 무관하게 일정 방향으로 배회 |
| `AStarEnemy` | A* 알고리즘으로 장애물을 회피해 플레이어까지 경로 탐색 후 추적 |
| `Boss` | `ChargerEnemy`를 상속해 돌진 패턴을 기반으로 한 보스 |

### 🧭 A\* 길찾기 시스템

- `Node`(위치, gCost/hCost/fCost, 부모 포인터), Open/Closed 리스트를 직접 구현한 경량 A* 모듈
- 휴리스틱 비용 계산, 대각선 이동 시 장애물 모서리를 통과하는지 검사, 그리드 범위 체크를 포함
- `isBlockedFn` 콜백을 인자로 받아 어떤 그리드든 재사용 가능하도록 설계
- **알고리즘 시각화 대상을 "맵"이 아닌 "적"으로 정한 이유**: 원래는 시작방→보스방 최단 경로를 보여주는 기능을 구상했으나, BFS 기반 랜덤 트리로 만든 던전은 두 방 사이 경로가 항상 하나뿐이라 여러 경로 중 최적을 찾는 A*를 쓸 이유가 없었음. 그래서 방 안에 장애물을 깔고, 적이 그 장애물을 피해 플레이어에게 접근하는 모습으로 A*를 시각화하는 방향으로 전환

### 🏗 Room 구조 리팩터링

- 방마다 흩어져 있던 문/적/장애물 스폰 로직을 `Room` 기반 클래스의 `SpawnDoor` / `SpawnEnemies` / `SpawnObstacles`로 통합
- `BuildRoomGrid`로 방을 이동 가능/불가능 타일 그리드로 변환, `IsBlocked` / `IsAreaBlocked`로 스폰 위치나 이동 가능 여부를 판정
- 템플릿 함수(`TrackSpawnedEnemy`, `TrackSpawnedDoor`, `TrackSpawnedObstacle`)로 타입에 안전하게 액터를 스폰하고 추적, 적을 모두 처치하면 `OnRoomCleared`가 호출되어 문이 열림

### 🧱 장애물 & 미니맵

- `Obstacle` 액터로 방 내부에 충돌 가능한 지형지물 배치, 적/플레이어 스폰 및 A* 경로 탐색 시 장애물 칸을 제외하도록 연동
- 맵 랜덤 생성이 의도대로 되는지 검증하기 위해 **미니맵**을 구현 (UI를 숫자 대신 이미지로 표현한 유일한 요소)
- 다음 방이 보스방임을 시각적으로 구분하기 위해 보스방 문 색상만 빨간색으로 별도 표시

### 💊 아이템 & Damageable 전투 시스템

- `HealItem`이 일정 주기(`healItemTimer`)로 스폰되어 플레이어 체력을 회복
- Player와 Enemy가 공통으로 상속받는 **`Damageable`** 클래스로 피격 · 체력 처리를 통일하는 기존 구조 유지
- Player/Enemy 발사체(`PlayerProjectile` / `EnemyProjectile`) 충돌 및 데미지 로직 유지

### 🎮 GameInstance / RunState

- 레벨 전환 시 액터가 재생성되는 CraftEngine 구조 위에서, HP·스폰 위치에 더해 **`DungeonMap` 자체와 현재 위치한 방(`currentRoom`)** 까지 `RunState`가 유지하도록 확장
- 입장 방향(`EntryDirection`)에 따라 반대 방향(`GetOppositeDirection`)을 계산해 다음 방 진입 위치를 자연스럽게 배치

### 🔊 사운드 시스템

- **XAudio2** 기반 사운드 재생(`SoundSystem`) 유지, 폭발/피격/승리/게임오버 등 효과음 확장

<br>

## 🧩 아키텍처 변화

1차 프로젝트에서는 `Room`, `Room2`, `Room3`, `Room4`처럼 방마다 클래스를 따로 만들고, 문의 위치와 연결 관계를 각 클래스에 직접 박아 두었습니다. 2차 프로젝트에서는 던전의 구조를 `DungeonMap`이 런타임에 BFS로 확장해 `RoomNode` 그래프로 들고 있고, 실제 레벨 클래스는 `StartRoom` / `Room` / `BossRoom` 세 개만 남겨 각 `RoomNode`의 정보를 받아 문·적·장애물을 동적으로 배치하도록 바꿨습니다.

방 클래스 3개로 모든 배치를 처리하게 되면서, 방을 추가하거나 규칙을 바꿀 때 클래스를 새로 만들 필요가 없어졌습니다.

<br>



<br>


<br>


<br>



<br>

## 🛠 기술 스택

| 분류 | 사용 기술 |
|---|---|
| 엔진 | CraftEngine (수업용 자체 프레임워크) |
| 언어 | C++ |
| 알고리즘 | A* 길찾기(직접 구현), BFS 기반 랜덤 던전 생성 |
| 사운드 | XAudio2 |
| 플랫폼 | Windows Console (cmd) |

<br>

## 🚀 시작하기

### 요구 사항

- Windows
- Visual Studio 2022 (C++ 프로젝트 빌드용)
- CraftEngine (수업에서 제공된 프레임워크 — 여기에 필요한 설정/의존성을 적어주세요)

### 실행 방법

```bash
git clone https://github.com/hongsb2334/PersonalConsoleGameProject.git
cd PersonalConsoleGameProject
git checkout 2nd-project
```

1. `PersonalConsoleGameProject.sln`을 Visual Studio로 연다.
2. 빌드 후 실행한다.
3. Windows 터미널 기준 창 크기가 **120x30**일 때 가장 정상적으로 보인다. (콘솔 호스트에서는 창 크기가 다르게 표시될 수 있음)
4. `Main.cpp`의 `GenerateRoom(12, 20)` 인자를 조정해 던전 크기(방 개수, 최대 재시도 횟수)를 변경할 수 있다.

<br>

## 📁 프로젝트 구조

```
PersonalConsoleGameProject/
├── Assets/               # 맵/사운드 등 리소스
├── Config/               # 설정 파일
├── CraftEngine/          # 엔진 코어, GameInstance 껍데기
├── SoundSystem/          # XAudio2 기반 사운드 모듈
├── Tears/
│   ├── AStar/            # A* 경로탐색 알고리즘
│   ├── Actor/
│   │   ├── Enemy/        # Chaser, Charger, Orbiter, Wanderer, AStarEnemy, Boss
│   │   ├── Damageable    # 피격/체력 공통 처리
│   │   ├── Door
│   │   ├── HealItem
│   │   ├── Obstacle
│   │   ├── Player / PlayerProjectile
│   │   └── EnemyProjectile
│   ├── Core/
│   │   ├── Dungeon       # 절차적 던전 생성(DungeonMap, RoomNode)
│   │   ├── EntryDirection
│   │   └── RunState      # 레벨 전환 간 상태 유지(HP, DungeonMap, currentRoom)
│   ├── Level/            # StartRoom, Room, BossRoom, TitleLevel, ResultLevel, WinLevel, GameOverLevel
│   ├── UI/                # SelectMenu
│   └── Util/              # Timer 등 유틸리티
└── README.md
```

<br>

## 📝 개발 회고


- 1차 회고: [ConsoleGameProject Part 1](https://velog.io/@hongsb2334/%ED%9A%8C%EA%B3%A0-ConsoleGameProject-Part1)
- 2차 회고: [ConsoleGameProject Part 2](https://velog.io/@hongsb2334/%ED%9A%8C%EA%B3%A0-ConsoleGameProject-Part2)

<br>

</div>
