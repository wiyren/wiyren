<img src="banner.png" alt="WIYREN: The decision layer for onchain agents" width="100%">

## A neural model for every user

WIYREN sits between an agent and its execution function. It scores each trade or payment before it runs, then makes one decision: run it, or ask the user.

```
agent action  ->  hard limits  ->  user model  ->  run | ask
                                       ^             |
                                       └── answer ───┘
```

### Architecture

| Component | What it does |
|---|---|
| **Per-user neural network** | Trained only on what that user approves and declines |
| **95% confidence gate** | Below the threshold, the agent asks |
| **Champion vs challenger** | A new model must out-predict the live one before it takes over |
| **Automatic rollback** | If the live model gets clearly worse, WIYREN restores the previous version or goes back to asking |
| **Random checks** | 5% of confident actions still go to the user, to test the model |
| **Hard limits** | Spending caps sit outside the model. It cannot override them |
| **Local data** | Answers stay on the machine that runs the SDK |

### Integration

```js
const run = wiyren.wrap(agent.run, {
  user: 'user-123',
  limits: { maxUsd: 500, maxAutoUsdPerDay: 1000 },
  ask: action => showApproveButton(action),
});
```

WIYREN never decides what to buy or whom to pay. It only decides whether to ask.

The code has not been audited. Do not use it to control real funds.
