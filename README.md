# native-korean

AI에게 한국어를 담백한 "-습니다"체로, 영어를 옮긴 듯한 표현 없이 쓰라고 알려 주는 스킬입니다. 화면 문구, 보고, 답변, 메일, 공지처럼 짧은 글을 새로 쓸 때와 이미 쓴 글을 고칠 때 사용합니다.

**English:** An agent skill that tells an AI to compose Korean directly instead of translating from English, in a plain, formal style. It covers UI text, reports, replies, emails and notices, both for new text and for editing. In our own blind test with Claude Opus 5.6, AI judges preferred the text written *without* the skill more often, so treat it as a style choice and not as a proven quality gain.

## 예문

첫 번째 예문은 아래 시험에서 나온 문장이고, 나머지는 지어낸 문장입니다.

| 자리 | 고치기 전 | 고친 뒤 |
|---|---|---|
| 업데이트 화면 | 잠시만 기다려 주세요. 따로 하실 일은 없습니다. 업데이트가 끝나면 앱이 자동으로 다시 열립니다. | 업데이트가 끝나면 앱이 자동으로 다시 열립니다. |
| 로그인 안내 | 계속 진행하기 위해서는 로그인을 해 주셔야 해요. | 로그인이 필요합니다. |
| 확인 창 | 당신의 변경 사항이 저장되지 않았습니다. 정말로 나가기를 원하십니까? | 저장하지 않은 내용이 있습니다. 나가시겠습니까? |
| 오류 메시지 | 문제가 발생했어요. 파일의 크기가 너무 큽니다. 더 작은 파일로 다시 시도해 보시겠어요? | 파일이 너무 커서 올릴 수 없습니다. 더 작은 파일을 선택하세요. |
| 작업 보고 | 데이터 이전 작업이 완료되었으며, 어떠한 데이터의 손실도 발생하지 않았음이 확인되었습니다. | 데이터를 모두 옮겼습니다. 빠진 데이터가 없는 것도 확인했습니다. |
| 원인 보고 | 해당 이슈의 근본 원인은 서버 간 시간의 불일치인 것으로 파악되었으며, 이에 대한 해결책으로 시간 동기화가 적용되었습니다. | 서버마다 시간이 달라서 생긴 문제였습니다. 서버 시간을 맞춰 해결했습니다. |
| 대화: "이거 환불돼?" | 네, 물론입니다! 구매일로부터 7일 이내라면 환불을 받으시는 것이 가능합니다. | 네, 구매 후 7일 안에는 환불됩니다. |
| 대화: "회의록 어디 있어?" | 회의록은 공유 폴더의 1월 폴더에서 찾으실 수 있습니다. 추가로 궁금한 점이 있으시면 언제든지 말씀해 주세요! | 공유 폴더의 1월 폴더에 있습니다. |

예문은 [examples.md](skills/native-korean/examples.md)에 더 있습니다.

## 설치

### Claude Code

```
/plugin marketplace add gujo-skills/native-korean
/plugin install native-korean@gujo-skills
```

한국어 글을 부탁하면 Claude가 알아서 스킬을 불러옵니다. 직접 부르려면 `/native-korean:native-korean` 뒤에 부탁할 내용을 적습니다.

### Codex

```sh
codex plugin marketplace add gujo-skills/native-korean
codex plugin add native-korean@gujo-skills
```

Codex는 처음에 스킬의 이름만 읽으므로 직접 부르는 편이 확실합니다. 입력창에 `$`를 입력하고 native-korean을 선택하세요.

### 다른 AI

[SKILL.md](skills/native-korean/SKILL.md)에서 맨 위의 `---` 사이를 뺀 본문을 복사해 사용자 지침이나 대화창에 붙여 넣으세요.

## 사용

```
회원 탈퇴 확인 창 문구를 써 줘. 탈퇴하면 주문 내역이 바로 지워져.
```

```
이 안내문에서 번역한 것 같은 문장을 고쳐 줘: (글)
```

글을 고칠 때는 고친 글과 함께 고치기 전, 고친 뒤, 이유를 표로 보여 줍니다. 기본 말투는 "-습니다"입니다. 앱에서 해요체를 쓴다면 부탁할 때 함께 적어 주세요.

## 시험 결과

Claude Opus 5.6에게 짧은 글 24편을 스킬 없이 한 번, 스킬을 설치하고 한 번 쓰게 했습니다. 부탁은 12편은 한국어로, 12편은 영어로 했습니다. 그런 다음 Claude Opus 5.6과 Gemini 4 Neon에게 어느 글이 스킬로 쓴 것인지 알리지 않고, 한국 사람이 직접 쓴 것처럼 읽히는 쪽을 고르게 했습니다. 순서를 바꿔 두 번 물었고, 두 번의 답이 다르면 비긴 것으로 셌습니다.

| 고른 AI | 스킬로 쓴 글 | 스킬 없이 쓴 글 | 비김 |
|---|---|---|---|
| Claude Opus 5.6 | 6 | 14 | 4 |
| Gemini 4 Neon | 5 | 15 | 4 |

이 시험에서는 스킬이 글을 더 한국어답게 만든다는 결과가 나오지 않았습니다. 고른 이유로는 앱 문구에 해요체가 더 어울린다는 점과 손님에게 쓰는 글이 딱딱하다는 점이 자주 나왔습니다. 글마다 한 번씩만 썼고 사람이 고르지는 않았으므로, 다른 모델이나 긴 글에서는 결과가 다를 수 있습니다. 담백한 "-습니다"체를 원할 때 사용하세요.

## 비슷한 프로젝트

이 스킬은 금지할 표현의 목록이나 검사 도구 없이, 글을 쓰는 방식을 한 쪽 분량으로 설명합니다. 용도에 따라 아래 프로젝트가 더 잘 맞습니다.

- [fluent-korean](https://github.com/snflkd/fluent-korean): Claude Code의 모든 답변에 늘 적용하는 출력 스타일입니다. 조사와 어미가 빠지지 않은 명확한 문장을 목표로 합니다.
- [better-korean](https://github.com/hyemin-ht-kang/better-korean): 다 쓴 기술 문서를 규칙 목록으로 검사합니다. 팀 규칙을 더할 수 있고 PR 검토에도 쓸 수 있습니다.
- [humanizer-ko](https://github.com/IsaacEryn/humanizer-ko): 글에서 AI가 쓴 티가 나는 유형을 찾아 고칩니다.
- [stop-slop-ko](https://github.com/leeandev/stop-slop-ko): 보고서와 회의록 같은 업무 문서의 문장 부호와 번역투를 고치며, docx, pptx, xlsx 파일도 검사합니다.

## 라이선스

[MIT](LICENSE)
