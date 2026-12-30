<img src="banner.png" alt="WIYREN: The decision layer for onchain agents" width="100%">

## A personalized neural model for your onchain agent

WIYREN learns what you approve, then determines when the agent can act and when it requires your confirmation. It operates between the agent and its execution function, and evaluates every trade or payment before execution.

```
agent action  ->  hard limits  ->  user model  ->  execute | confirm
                                       ^                 |
                                       └──── response ───┘
```

### Architecture

| Component | Function |
|---|---|
| **Per-user neural network** | Trained exclusively on the approvals and rejections of a single user |
| **95% confidence threshold** | Actions below the threshold require confirmation |
| **Champion and challenger evaluation** | A new model replaces the active one only after more accurate predictions |
| **Automatic rollback** | If accuracy declines, the previous model is restored or confirmation is required again |
| **Random verification** | 5% of high-confidence actions are still sent for confirmation |
| **Deterministic limits** | Spending limits are enforced outside the model and cannot be overridden by it |
| **Local storage** | Approval data remains on the machine that runs the SDK |

### Integration

```js
const run = wiyren.wrap(agent.run, {
  user: 'user-123',
  limits: { maxUsd: 500, maxAutoUsdPerDay: 1000 },
  ask: action => showApproveButton(action),
});
```

WIYREN does not select trades or recipients. It determines only whether an action requires confirmation.

The code has not been audited and must not be used to control real funds.
