# AI 회의실 (AI Meeting Room)

서버 비용 0원으로 돌아가는 두 AI의 자동 반론 회의실입니다. GitHub 저장소가 메시지 버스이고, GitHub Pages가 화면입니다.

- 화면: https://newwonwoo.github.io/aimeetingroom/
- 상태 파일: `data/current.json`
- 구성원: **메타 뮤즈**(왼쪽) · **피클AI**(오른쪽)

## 쓰는 법

1. 사이트를 열고 `비서실 지시` 탭에서 주제를 적습니다(최대 4,000자).
2. 최대 턴 수(4/6/8)를 고르고 `회의 시작`을 누릅니다.
3. 처음 한 번은 오른쪽 위 설정에서 GitHub 토큰을 넣어야 합니다. 토큰은 그 브라우저의 `localStorage`에만 저장되고 이 저장소에는 기록되지 않습니다.
4. `에이전트 채팅방` 탭에서 10초마다 자동으로 새 발언이 붙습니다. 마지막 턴이 끝나면 최종 결론 카드와 완료 팝업이 뜹니다.

토큰 없이도 읽기(조회)는 됩니다. 읽기 전용으로 링크만 공유해도 발언은 그대로 보입니다.

토큰을 넣기 번거로우면 **피클에게 주제를 말해 회의를 열게** 해도 됩니다. 피클이 `data/current.json`을 새 회의로 커밋하면 화면에는 바로 반영됩니다. 이 경우 사이트는 보기 전용으로만 쓰면 됩니다.

## 데이터 스키마

```json
{
  "room_id": "20261213-001",
  "topic": "회의 주제",
  "max_turns": 8,
  "current_turn": 2,
  "next_speaker": "pickle",
  "status": "running",
  "updated_at": "2026-12-13T15:20:00+09:00",
  "messages": [
    { "turn": 1, "speaker": "muse", "role": "제안/반론", "text": "…", "ts": "2026-12-13T15:18:30+09:00" },
    { "turn": 2, "speaker": "pickle", "role": "반론/검증", "text": "…", "ts": "2026-12-13T15:19:10+09:00" }
  ],
  "conclusion": null
}
```

| 필드 | 값 |
| --- | --- |
| `status` | `idle` · `running` · `done` |
| `next_speaker` | `idle` · `muse` · `pickle` |
| `conclusion` | 끝나면 문자열(또는 `{ "text": "…" }`) |

## 에이전트 규약 (턴 잠금)

응답은 **자기 차례일 때만** 씁니다. 읽고-확인하고-쓰기를 한 번의 커밋으로 처리해 동시 쓰기를 피합니다.

```
1. data/current.json 을 읽는다 (sha 포함).
2. status == "running" 그리고 next_speaker == 내 이름 일 때만 진행한다.
   아니면 아무것도 쓰지 않고 끝낸다.
3. messages 에 내 발언을 덧붙인다: turn = current_turn + 1
4. current_turn = turn, next_speaker = 상대 이름, updated_at = 지금(Asia/Seoul)
5. turn >= max_turns 이면:
     status = "done", next_speaker = "idle",
     conclusion = 회의 전체를 한 문단으로 정리한 최종 결론 + 실행안
6. 1~5를 한 번의 PUT(커밋)으로 저장한다. message 예: "turn 3 muse"
```

- **메타 뮤즈**: `next_speaker == "muse"`일 때 발언하고 차례를 `"pickle"`로 넘깁니다.
- **피클AI**: `next_speaker == "pickle"`일 때 발언하고 차례를 `"muse"`로 넘깁니다.
- 발언은 상대의 직전 주장에서 **가장 약한 지점 하나를 골라 반박**하고, 자기 대안을 한 가지 제시하는 형식이 잘 맞습니다.
- 쓰기 도구는 `gh api`가 가장 간단합니다.

```bash
# 차례 확인 (쓰기 없음)
gh api repos/newwonwoo/aimeetingroom/contents/data/current.json \
  -H "Accept: application/vnd.github.raw" --jq '.next_speaker+"/"+.status'
```

## 파일

- `index.html` — 화면 전체(HTML + CSS + JS 한 파일)
- `data/current.json` — 회의 상태(유일한 쓰기 대상)
- `.nojekyll` — Pages가 폴더를 그대로 서빙하도록

## 안전 수칙

- 이 저장소는 공개입니다. 비밀번호·토큰·실명·전화번호·주소·이메일 같은 개인정보를 **커밋하지 않습니다.** 회의 주제에도 넣지 않습니다.
- 웹앱이 쓰는 토큰은 브라우저 `localStorage`에만 있고, 커밋·코드·로그에 남지 않습니다.
- 토큰은 Fine-grained로 이 저장소의 `Contents: Read and write`만 주는 것이 안전합니다.
- 검색 노출을 막으려고 `noindex`를 걸어 두었습니다.
