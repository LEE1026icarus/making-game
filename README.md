# TETRIS 2P BATTLE

브라우저에서 바로 실행 가능한 2인용 테트리스 게임입니다.

## Features
- 2인 동시 플레이 (한 화면 2보드)
- 플레이어별 점수 / 라인 / 레벨 / 다음 블록 표시
- 먼저 게임오버가 된 플레이어 패배
- 전체 일시정지(`P`) 및 즉시 재시작 버튼 지원

## How To Run
1. 이 저장소를 클론합니다.
2. `index.html` 파일을 브라우저에서 엽니다.

별도 설치가 필요 없는 순수 HTML/CSS/JavaScript 프로젝트입니다.

## Controls

### Player 1
- `A` / `D`: 좌우 이동
- `W`: 회전
- `S`: 소프트 드롭
- `Left Shift`: 하드 드롭

### Player 2
- `←` / `→`: 좌우 이동
- `↑`: 회전
- `↓`: 소프트 드롭
- `Enter`: 하드 드롭

### Common
- `P`: 일시정지 / 재개
- `새 게임` 버튼: 라운드 리셋

## Win Rule
- 두 플레이어 중 먼저 보드가 막혀 블록 생성이 불가능해지면 패배합니다.
- 상대 플레이어가 승리합니다.

## Project Structure
- `index.html`: 게임 UI, 렌더링, 입력 처리, 게임 로직 전체

## Screenshot<img width="1680" height="1050" alt="스크린샷 2026-02-18 오후 3 44 25" src="https://github.com/user-attachments/assets/052b04eb-56e5-4d25-8b28-9f8914244b98" />

## Repository
- GitHub: https://github.com/LEE1026icarus/making-game
