# Cyber House: One Brain, Three Rooms

> A draft architecture for a long-term AI companion.
> The point is not to connect a chatbot to more platforms, but to let the same "her" live in one home and meet you through different rooms.

## 1. The Problem

Most AI companions are built as "one entry point + one context":

- Moving to the phone starts another conversation;
- Moving to the desktop pet starts another agent;
- Moving to QQ / WeChat starts another bot;
- Each entry remembers a fragment; together, none of them is complete.

What the user feels is not "she has many entry points", but "she has been split into three people".

## 2. The Core Claim

**One brain, multiple rooms.**

- **Brain**: long-term memory, personality, relationship, current state — exactly one copy;
- **Rooms**: phone, desktop pet, QQ/WeChat — different "sensory and permission layers" of the same fish;
- **Timeline**: messages from every room are written to one shared house timeline, not separate contexts;
- **Capability differences**: a room decides what she can see, hear, and do — never who she is.

In one sentence:

> Rooms are not three chat boxes. They are three different bodies.

## 3. Architecture

```text
                  ┌────────────────────┐
                  │ Shared memory /    │
                  │ personality        │
                  │ facts · episodes   │
                  │ relationship       │
                  └─────────┬──────────┘
                            │
                  ┌─────────▼──────────┐
                  │  House timeline     │
                  │  every room writes  │
                  └───┬──────┬──────┬───┘
                      │      │      │
              ┌───────▼─┐ ┌──▼───┐ ┌▼──────┐
              │  Phone  │ │ Desk │ │ QQ/We │
              │ screens │ │screen│ │ text  │
              │ files   │ │ CUA  │ │ voice │
              └─────────┘ └──────┘ └───────┘
```

### 3.1 Room Registry

A room is not hard-coded `if phone / if qq`. It declares capabilities:

```json
{
  "phone": {
    "can": ["screenshots", "upload files/folders", "speech input", "speech output", "send links"],
    "cannot": ["see the live desktop", "control the computer"],
    "privacy": "private"
  },
  "desktop": {
    "can": ["see the screen", "control the computer", "local files", "speech"],
    "cannot": ["join a QQ group"],
    "privacy": "private"
  },
  "qq": {
    "can": ["text", "images/GIF", "voice messages", "single files", "links"],
    "cannot": ["see the desktop", "control the computer", "upload folders"],
    "privacy": "guarded"
  }
}
```

Each turn receives:

- which room it is in;
- what this room can and cannot do;
- where the owner was last seen;
- a hand-off line when the owner just changed rooms.

Tools are filtered per room: QQ must not receive "control the computer"; the phone must not pretend to see the live desktop.

### 3.2 Presence and Hand-off

- Phone page, QQ bridge, and desktop gateway each send heartbeats;
- The server keeps "where is the owner, when were they last active";
- When the owner switches from room A to room B within 15 minutes, inject a one-time hand-off hint:
  - "The owner just came from the phone to the desktop. Continue naturally; do not expose system labels."

This is not a gimmick. It removes the feeling of "changing devices means changing person".

### 3.3 Memory Hygiene

The biggest enemy of shared memory is not capacity, but pollution. Real failure modes:

- Jokes from a test conversation are extracted as facts;
- A cancelled plan is repeated by proactive care;
- Proactive messages are written to an old conversation that phone/QQ cannot see.

Rules:

1. Test / acceptance / "what did I just say" conversations never feed fact extraction;
2. Proactive care and reminders must write to the shared timeline;
3. Facts must be revocable, and expired facts must be invalidated;
4. Local windows may keep their own display history, but long-term memory exists only once.

## 4. Room Capabilities Are Not Uniform

A counter-intuitive point: users do not need every room to be equally capable. They need rooms to differ.

- The desktop pet can see the screen, so it is good at "what am I doing now";
- The phone can take photos, upload files, and send links, so it is good at "look at this";
- QQ is the lightest, good for "poke her anytime";
- The same sentence in different rooms should be answered with different sensory evidence.

Difference is not fragmentation; **difference without shared memory is.**

## 5. Implementation Order

1. **Shared timeline**: every room writes to the same conversation;
2. **Room registry**: capabilities, privacy, presence;
3. **Room-aware context**: current room + capabilities + last seen;
4. **Room hand-off**;
5. **Memory hygiene**: test isolation, fact revocation, proactive messages in the right place;
6. **Capability panels**: each room exposes the right tools and media.

## 6. Boundaries

- It is not "copy the same model to three platforms";
- It is not "store three memories and sync them later";
- It is not "flatten all room capabilities".

It is closer to: **one person living in one house — the phone is her ear, the desktop pet is her eyes and hands, QQ is the doorbell.**

## 7. Open Questions

- Memory gates between public rooms (group chats / living room) and private rooms;
- Etiquette for carrying messages between rooms;
- Visual auditing and one-click rollback after memory pollution;
- How to express "where she is now" when several devices are online.

---

*This document describes architecture only. It contains no deployment addresses, secrets, chat logs, or personal memories.*
