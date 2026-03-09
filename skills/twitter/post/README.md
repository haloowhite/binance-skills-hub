# Twitter Post Skill

Post tweets to Twitter/X using your connected account via OAuth.

## Features

- Post text tweets to Twitter/X
- Retrieve your authenticated profile
- Auto-optimize content before posting
- Automatic OAuth token management

## Usage

### Examples

```
tweet this: BTC is pumping, feeling bullish
```

```
post to twitter: Market looking strong today
```

```
post to x: Just shipped a new feature! 🚀
```

## Posting Flow

1. **Trigger Skill** - Use the trigger phrases above
2. **Content Optimization** - Agent auto-optimizes content
3. **Choose Version** - Select optimized version or post original text
4. **Post Success** - Returns tweet URL

### Interaction Example

```
User: tweet this: just shipped my new project

Agent: Optimized content:
       Just shipped my new project! 🚀

       Choose:
       1. Use optimized version
       2. Use original text

User: 1

Agent: Tweet posted!
       Tweet URL: https://x.com/i/status/1234567890
```

## First Time Setup

1. Go to the Shift dashboard
2. Connect your Twitter/X account via OAuth
3. Install this skill on your agent
4. Configure the secret binding

> Twitter OAuth is managed by Shift. You never need to paste API keys or tokens.

## Common Errors

| Status | Description                          |
| ------ | ------------------------------------ |
| 401    | Token expired or revoked             |
| 403    | Forbidden (app permissions issue)    |
| 429    | Rate limit exceeded                  |

## Notes

- Only text tweets are supported currently
- 280-character limit applies
- Twitter rate limits apply
