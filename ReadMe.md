# Project E — Elemental Tower Defense

> 4원소 승급 시스템과 시너지 조합을 갖춘 전략 타워 디펜스 게임

타워를 건설하고 원소를 부여하여, 끝없이 밀려오는 몬스터 웨이브를 막아내는 **2D 픽셀 아트 타워 디펜스** 게임입니다.

[![Built by Hadeulsoft](https://img.shields.io/badge/Built%20by-Hadeulsoft-blueviolet)](https://hadeul.com)
[![Website](https://img.shields.io/badge/Website-hadeul.com-blue)](https://hadeul.com)

---

## Overview

Project E는 [하들소프트(Hadeulsoft)](https://hadeul.com)에서 개발한 전략 타워 디펜스 게임입니다. 단순한 타워 배치를 넘어, 4가지 원소(불·물·전기·땅)의 승급 시스템과 원소 간 시너지 조합을 통해 깊이 있는 전략적 플레이를 제공합니다.

### Key Features

- **4원소 승급 시스템** — 타워 레벨 3 도달 시 원소 승급으로 특화된 전투 스타일 선택
- **원소 시너지 조합** — 6가지 원소 조합이 추가 디버프와 보너스 데미지를 발생
- **전략적 장애물 배치** — A* 경로탐색 기반, 장애물로 몬스터 이동 경로를 유도
- **무한 웨이브 시스템** — 점진적 난이도 상승과 5웨이브마다 보너스 보상
- **정령 소환 시스템** — 레벨 4 이상 원소 타워에 정령이 등장하여 특수 스킬 발동
- **다양한 몬스터 타입** — 5종 몬스터와 강화형 어태커 몬스터로 변화하는 전장

---

## Game Mechanics

### Tower System

| 타워 | 비용 | 특성 | 원소 승급 |
|------|------|------|-----------|
| **활 타워** | 80G | 빠른 공속, 장거리 단일 타격 | 전기 ⚡ · 물 💧 |
| **대포 타워** | 250G | 느린 공속, 스플래시 데미지 | 불 🔥 · 땅 🪨 |
| **에너지 타워** | 420G | 균형형, 넓은 사거리 | — |
| **장애물** | 110G | 경로 차단, 접촉 데미지 | — |

타워는 최대 **7레벨**까지 성장하며, 레벨 3에서 원소 승급 분기를 선택합니다.

### Elemental Synergy

두 가지 원소 디버프가 동시에 적용된 몬스터에게 시너지 효과가 발동합니다.

| 조합 | 효과 |
|------|------|
| 🔥 + 💧 불 + 물 | 슬로우 20% + 10 데미지 |
| 🔥 + 🪨 불 + 땅 | 스턴 2초 + 20 데미지 |
| 🔥 + ⚡ 불 + 전기 | 데미지 15% 증가 |
| 💧 + 🪨 물 + 땅 | 방어력 감소 + 15 데미지 |
| 💧 + ⚡ 물 + 전기 | 스턴 1.5초 + 30 데미지 |
| 🪨 + ⚡ 땅 + 전기 | 데미지 50% 증가 |

### Monster Types

| 몬스터 | 속도 | 특징 |
|--------|------|------|
| Gouel | 느림 | 기본형 |
| Slime | 보통 | 일반형 |
| Boar | 빠름 | 돌진형 |
| Wolf | 매우 빠름 | 고속형 |
| Skull | 빠름 | 고체력형 |

웨이브가 진행될수록 몬스터 HP가 `10 + (레벨 - 1) × 2`로 증가합니다.

---

## Architecture

```
게임 흐름
  StartScene (메인 메뉴)
    → MainScene (인게임)
      → 타워 선택 & 방향 설정
      → 그리드 배치 (TileMaster)
      → 웨이브 시작 (MonsterManager)
      → A* 경로탐색 (SinglePathF)
      → 전투 & 원소 시너지 판정
      → 웨이브 클리어 → 다음 웨이브
```

### Code Structure

```
Assets/Scripts/
├── Core/           # GameManager, GameCore, TileMaster, TowerDataManager
├── AI/             # A* 경로탐색, PathAgents, TileMapIndicator
├── Object/         # Tower, Monster, Bullet, ObjectPool, Obstacle
├── Skills/         # 원소 스킬 (Fire, Water, Electronic, Earth)
├── UI/             # UIController, BuildIndicator, DamageText
└── StartMenu/      # StartManager
```

---

## Tech Stack

| Category | Technologies |
|----------|-------------|
| **Engine** | Unity 2D |
| **Language** | C# |
| **Pathfinding** | A* (커스텀 구현) |
| **Rendering** | 2D Pixel Art, Sprite Animation |
| **Optimization** | Object Pooling, Particle System |
| **Data** | CSV 기반 타워 데이터 관리 |

---

## Screenshots

> *Coming soon*

---

## About

이 프로젝트는 [하들소프트(Hadeulsoft)](https://hadeul.com)에서 개발한 포트폴리오 프로젝트입니다.

하들소프트는 AI, 게임, 소프트웨어 개발 전문 기업으로, 도메인 특화 AI 솔루션과 엔터프라이즈 시스템을 구축합니다.

- **홈페이지**: [hadeul.com](https://hadeul.com)
- **서비스**: AI 솔루션 · 게임 개발 · 소프트웨어 개발 · IT 컨설팅
- **문의**: [hadeul.com/inquiry](https://hadeul.com/inquiry)

### Developer

| | |
|---|---|
| **소속** | 하들소프트 개발팀 |
| **담당** | 양동건 책임연구원 |
| **이메일** | ydg@hadeul.com |

## License

This project is proprietary software. All rights reserved.

---

<p align="center">
  <b>Developed by <a href="https://hadeul.com">하들소프트 (Hadeulsoft)</a></b><br>
  AI · Game · Software Development<br><br>
  <a href="https://hadeul.com">🌐 hadeul.com</a>
</p>
