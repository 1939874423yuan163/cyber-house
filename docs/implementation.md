# Reference Implementation Notes

> Sanitized implementation notes for the architecture in `README.md`.
> No hostnames, tokens, private chat content, or personal memory are included.

## 1. Components

```text
Client rooms
  phone web / desktop pet / QQ bridge
        │
        ▼
Room gateway
  - room identity
  - capabilities + privacy
  - presence heartbeat
        │
        ▼
Brain service
  - shared house timeline
  - context builder (room state + memory + handoff)
  - tool policy per room
  - proactive scheduler
        │
        ▼
Memory
  - facts / episodes / relationship
  - searchable events
  - shared conversation log
```

The important boundary: clients are **windows**, not brains. A room may cache display state, but it must not own long-term memory.

## 2. Data Model

```ts
type RoomId = 'phone' | 'desktop' | 'qq';

interface Room {
  id: RoomId;
  name: string;
  can: string[];
  cannot: string[];
  privacy: 'private' | 'guarded' | 'public';
}

interface Turn {
  id: string;
  role: 'user' | 'assistant';
  text: string;
  at: number;
  room?: RoomId;
}

interface House {
  id: 'house';
  turns: Turn[];
}

interface Presence {
  room: RoomId;
  lastSeenAt: number;
}
```

One `house` timeline is shared by every room. Room identity is metadata on a turn, not a separate conversation.

## 3. Request Flow

```text
incoming message
  │
  ├─ resolve room from client
  ├─ mark presence
  ├─ detect room handoff (A → B within 15 min)
  │
  ├─ build context
  │    ├─ persona / rules
  │    ├─ room state (capabilities, limits, presence)
  │    ├─ handoff line (one shot)
  │    ├─ shared house history
  │    └─ long-term memory
  │
  ├─ filter tools by room
  ├─ call model
  └─ append user + assistant turns to house
```

### 3.1 Room Resolution

Clients should send an explicit room field. Fall back to client identity:

```js
function roomForBody(body) {
  if (ROOMS[body.room]) return body.room;
  if (body.client === 'qq') return 'qq';
  if (body.client === 'coopanion') return 'desktop';
  return 'phone';
}
```

### 3.2 Handoff

```js
const prev = memory.lastChatRoom;
const prevAt = memory.lastChatAt || 0;
const handoff = prev && prev !== room && Date.now() - prevAt < 15 * 60 * 1000
  ? { from: prev, to: room }
  : null;
memory.lastChatRoom = room;
memory.lastChatAt = Date.now();
```

The handoff is injected as a short system block, never as a fake user message.

### 3.3 Tool Policy

```js
const blockedByRoom = {
  phone: ['pc_do'],
  qq: ['pc_do', 'pc_result', 'recent_work'],
  desktop: [],
};
```

This is a security boundary as much as a product decision: a chat room cannot gain desktop control just because the same brain is behind it.

## 4. Proactive Messages

Proactive care is where timelines usually split.

Wrong:

```js
pushTurn('assistant', text, 'main', 'proactive'); // phone/QQ never see it
```

Right:

```js
pushTurn('assistant', text, 'house', 'proactive');
memAddEvent({ ..., convId: 'house' });
```

Every proactive message should be readable by every room, with the same memory.

## 5. Memory Hygiene

### 5.1 Test Isolation

Do not extract facts from test conversations. A practical filter:

```js
const testTitle = /上一句|测试|验收|Codex|接话/i;
if (testTitle.test(conversation.title)) return;
```

### 5.2 Fact Revocation

Facts need `validFrom` / `validTo`, not just append-only growth. When a plan is cancelled, invalidate the old fact and remove it from active context.

### 5.3 Pollution Audit

Keep a purge path for:

- facts containing a bad claim;
- conversation turns that created it;
- searchable memory rows;
- proactive logs;
- local client display history.

Back up before purging. Expose a small audit script rather than hand-editing production memory.

## 6. Media Pipeline

### 6.1 Incoming

- Images / GIFs → vision model;
- Voice → ASR;
- Files → text extraction;
- Video links → download job, then transcript / summary / file return.

### 6.2 Outgoing Stickers

The same sticker library should be rendered at different sizes per room:

- Desktop chat: full quality;
- Phone picker: medium thumbnail, full image on send;
- QQ: 200px animated GIF / static thumbnail.

QQ displays images at near-native size; sending a 720px source produces a half-screen sticker. A 200px optimized version preserves animation without dominating the chat.

## 7. Continuity Tests

Use a unique marker and query it from every room.

```text
phone:  remember marker "blue-whale-7319"
qq:     what marker did I ask you to remember?
desktop: what did I say on the phone?
```

All three must return the same marker.

Also test:

1. A proactive message appears in every room's shared history;
2. Switching rooms injects a handoff only once;
3. A test conversation cannot create a fact;
4. A cancelled plan stops appearing in proactive care;
5. A room cannot call tools outside its capability set.

## 8. Failure Modes and Fixes

| Symptom | Root cause | Fix |
|---|---|---|
| Different rooms remember different things | separate contexts or legacy conversation writes | force one house timeline |
| Phone/QQ cannot see proactive care | proactive writes to legacy conversation | write proactive to house |
| Switching devices feels abrupt | no room transition context | add one-shot handoff block |
| A joke becomes a promise | test conversation ingested as fact | isolate test titles, revoke facts |
| QQ sticker fills the screen | sends full-resolution original | per-room media variants |
| Desktop app launch picks the wrong app | start-menu search is ambiguous | explicit app paths / launch aliases |

## 9. Design Rule

> The room may change her senses. It must never change her memory.
