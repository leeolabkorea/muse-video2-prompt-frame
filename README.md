> **AI 영상이 처음이라면 → [첫 장면 키트](first-scene-kit/README.md)**
> Claude가 하나씩 물어보면서 10초짜리 첫 장면을 함께 만듭니다. 붙여 넣는 글과 연습 세 개도 들어 있습니다.

# Muse Video 2 기본 프롬프트 틀 (Claude 스킬)

Meta의 영상 모델 **Muse Video 2** 프롬프트를 '룩(고정) + 컷(샷별 초 단위)' 두 층으로 써 주는 Claude 스킬입니다.
LEEOLAB(리오랩)이 단편 두 편을 만들며 쓴 틀의 기본판이며, Meta 공식 가이드를 바탕으로 실제 작업에서 부딪힌 것을 더했습니다.

- 제작기 영상: https://youtu.be/H29rd17G-Ic
- Meta 공식 가이드: https://dev.meta.ai/docs/skills/muse-video-2-guide.md

## 들어 있는 것

| 파일 | 설명 |
|---|---|
| `muse-video2-prompt-frame.skill` | Claude에 바로 올리는 스킬 파일 |
| `muse-video2-prompt-frame/SKILL.md` | 스킬 본문 (읽어 보거나 직접 고쳐 쓰기용) |

## 설치

**Claude (웹·데스크톱 앱)**
1. 위의 `muse-video2-prompt-frame.skill` 파일을 내려받습니다.
2. Claude 설정의 스킬(Skills) 메뉴에서 파일을 업로드합니다.
3. 채팅에서 "뮤즈 비디오 2 프롬프트 써 줘"처럼 요청하면 스킬이 쓰입니다.

**Claude Code**
`muse-video2-prompt-frame` 폴더를 `~/.claude/skills/` 안에 넣습니다.

## 쓰는 법

장면을 한두 문장으로 설명하면 위층(룩)과 아래층(샷별 컷)으로 나눈 영어 프롬프트를 써 줍니다.

> 예: "2006년 바라나시 새벽 강가, 여행자 1인칭, 10초 4샷으로 프롬프트 써 줘"

---

# Muse Video 2 Prompt Frame (Claude Skill)

A Claude skill that writes prompts for Meta's **Muse Video 2** in two layers: a fixed **look** block pasted into every clip, and a **cut** block with timed shots.
Basic version of the frame LEEOLAB used to make two short films, built on Meta's official prompting guide plus lessons from real production.

**Install:** upload `muse-video2-prompt-frame.skill` in the Skills section of Claude's settings, or copy the `muse-video2-prompt-frame` folder into `~/.claude/skills/` for Claude Code.

---
© LEEOLAB · 리오랩
