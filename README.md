<img src="banner.png" alt="WIYREN: Agents that learn when to ask" width="100%">

## The personal decision layer for onchain agents

AI agents can trade and pay onchain. The hard part is knowing when to ask first. Ask too often and people stop reading. Ask too rarely and the agent may act against their preferences.

WIYREN learns what each user approves or declines, helping your agent decide when to ask and when to act.

### How it works

1. **It starts by asking.** The first 20 actions always need the user's answer.
2. **It learns from each answer.** Every user gets their own model.
3. **It acts only when confident.** Actions the user would likely approve can run. Anything uncertain goes back to the user.
4. **It keeps checking itself.** Some actions it would run automatically are still sent for approval, to test whether it is right.

A daily limit caps how much can run automatically. Large payments, high fees and high slippage always ask first.

WIYREN never decides what to buy or whom to pay. It only decides whether to ask.

### Status

Early prototype. The SDK is not published yet, has not been audited and should not be used with real funds. Nothing is deployed onchain.
