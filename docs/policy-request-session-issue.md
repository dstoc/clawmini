# Policy Request Session Routing Issue

## The Issue

When a user approves or rejects a policy request using the `/approve <id>` or `/reject <id>` commands, the resulting agent message and execution output are sent to the user's _current_ active session (often the "default" session) rather than the session where the policy request originated.

## Why this happens

This behavior occurs because of how the router state works in `src/daemon/routers/slash-policies.ts`.

When the user issues an approval command (e.g. via a chat message like `/approve req-1`), the message flows through the router pipeline. The initial router state for this turn is determined by `getInitialRouterState` (in `src/daemon/message.ts`), which sets the `sessionId` to the currently active session for the default agent in the chat settings (or overrides if provided). If the user hasn't explicitly switched sessions recently, this typically defaults to the `"default"` session.

Inside the `slashPolicies` router (`src/daemon/routers/slash-policies.ts`), the code handles the `/approve` command. After executing the policy, it sends a user notification and executes a direct message to the agent:

```typescript
const userNotificationMsg: SystemMessage = {
  // ...
  sessionId: state.sessionId, // <--- Using the router state's sessionId
};

// ...

await executeDirectMessage(
  state.chatId,
  {
    // ...
    // state.sessionId is implicitly used or passed down, and the agent session
    // is created using state.sessionId in executeDirectMessage
  }
  // ...
);
```

The issue is that the `PolicyRequest` interface (`src/shared/policies.ts`) does not currently store the `sessionId` of the session that _created_ the request. It stores `chatId`, `agentId`, and `subagentId`, but misses `sessionId`. Because the original `sessionId` is lost when the request is serialized to disk in `RequestStore`, the `/approve` router has no choice but to use the current `state.sessionId`.

## Possible Options to Address the Issue

### Option 1: Store `sessionId` in the PolicyRequest (Recommended)

We can update the `PolicyRequest` interface to store the `sessionId` where the request was generated.

1. **Update Types**: Add `sessionId?: string` to the `PolicyRequest` interface in `src/shared/policies.ts`.
2. **Update Store**: Update the Zod schema in `src/daemon/request-store.ts` to include `sessionId: z.string().optional()`.
3. **Capture Session**: In `src/daemon/api/agent-policy-endpoints.ts`, when calling `service.createRequest`, pass the `ctx.tokenPayload.sessionId` to be saved with the request.
4. **Use Original Session**: In `src/daemon/routers/slash-policies.ts`, override the router state's `sessionId` with `req.sessionId` (if present) before constructing the `userNotificationMsg` and before invoking `executeDirectMessage`. This ensures the output is routed back to the session that asked for it.

### Option 2: Broadcast to all active sessions

Instead of targeting a specific session, the system could broadcast policy approvals and rejections to the main chat and all active sub-sessions. This approach ensures the user always sees the notification regardless of their current context, but it might create noise in unrelated sessions.

### Option 3: Document and indicate the origin session

If this is intended behavior (e.g. to ensure the user sees the output in the session where they typed `/approve`), we should make the origin session clear in the UI and CLI. The pending request message could say `Request from session 'XYZ'`. However, this doesn't fix the problem of the calling agent (in a different session) not receiving the `policy_approved` event it might be waiting for.
