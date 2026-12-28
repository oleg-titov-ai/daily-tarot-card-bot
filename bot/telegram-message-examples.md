# Telegram Message Examples

Safe demo copy for Daily Tarot Card Bot.

No real users, chat IDs, bot tokens, or private data.

The messages below are illustrative copy, not an executed conversation. The inactive [workflow scaffold](../n8n/workflow-placeholder.json) lists subscription and daily-card nodes but does not implement a connected opt-out flow; only show a subscription or opt-out confirmation after the corresponding subscriber-state change has been verified in a demo.

---

## Start / Subscribe Message

```text
👋 Привет, Demo User!

Ты подписан(а) на ежедневную Карту Дня.
Каждое утро я буду присылать тебе карту Таро и её значение.

Готовься к магии. 🃏✨
```

---

## Daily Card Caption Example

This authored Sun caption illustrates the intended tone and disclaimer; it is not generated output from the current workflow scaffold. See [workflow notes](../n8n/workflow-notes.md#public-demo-workflow-nodes) for the pending card-to-payload mapping check.

```text
Сегодняшняя карта — Солнце.

Эта карта несёт энергию ясности, тепла и открытого движения вперёд. День может подсветить то, что раньше казалось запутанным, и дать ощущение внутренней уверенности ☀️✨

В делах и отношениях стоит выбирать простоту: говорить честно, не усложнять и не прятаться за сомнениями. Хороший день для контакта, радости и маленьких побед 🌿🌞

Позволь себе заметить хорошее и не обесценивать собственный прогресс. Сегодня важно идти туда, где больше света, спокойствия и живого интереса 🃏💛

_Только для развлечения и самоанализа. Не является профессиональной рекомендацией._
```

---

## Operator Log / No Subscribers Message

This describes a skipped batch for operators, not a notification to subscribers.

```text
No active subscribers found for daily tarot delivery.
```

---

## User Disabled Message

```text
Ты отписан(а) от ежедневной Карты Дня.
Чтобы снова получать карту, отправь /start.
```
