---
name: post
description: |
  Full Twitter/X integration: post, reply, quote, delete tweets, like/unlike, retweet/unretweet, read timelines and mentions.
  Auto-run on messages like 'tweet this', 'post to twitter', 'post to x', 'like this tweet', 'retweet', 'show my timeline'.
metadata:
  author: tryshift-sh
  version: "2.0"
---

# Twitter/X Skill

## Overview

Full Twitter/X integration via Shift-managed OAuth. All actions use the same endpoint.

---

## How to Call

All actions use one endpoint:

```
POST ${SHIFT_LOCAL_GATEWAY}/skill-router/invoke
Content-Type: application/json
```

The request body always has this shape:

```json
{
  "skillProvider": "twitter",
  "skill": "<skill>",
  "action": "<action>",
  "input": { ... }
}
```

The response is always:

```json
{
  "ok": true,
  "status": 200,
  "data": { ... }
}
```

When `ok` is `false`, check the `error` field for a human-readable message.

---

## Important: Getting Your User ID

Many actions (like, retweet, timeline) require your Twitter `userId`. **Always call `user/me` first** to get it, then pass it to subsequent actions.

### user / me

```json
{
  "skillProvider": "twitter",
  "skill": "user",
  "action": "me",
  "input": {}
}
```

**Response:**

```json
{ "id": "123456", "name": "Display Name", "username": "handle" }
```

Store the `id` value — you'll need it for like, retweet, and timeline actions below.

---

## Tweet Actions

### post / create — Post a new tweet

```json
{
  "skillProvider": "twitter",
  "skill": "post",
  "action": "create",
  "input": { "text": "Hello world!" }
}
```

**Response:**

```json
{ "id": "1234567890", "text": "Hello world!", "url": "https://x.com/i/status/1234567890" }
```

### post / reply — Reply to a tweet

```json
{
  "skillProvider": "twitter",
  "skill": "post",
  "action": "reply",
  "input": { "text": "Great tweet!", "tweetId": "TWEET_ID_TO_REPLY_TO" }
}
```

**Response:** Same as create.

### post / quote — Quote a tweet

```json
{
  "skillProvider": "twitter",
  "skill": "post",
  "action": "quote",
  "input": { "text": "Check this out:", "tweetId": "TWEET_ID_TO_QUOTE" }
}
```

**Response:** Same as create.

### post / delete — Delete a tweet

```json
{
  "skillProvider": "twitter",
  "skill": "post",
  "action": "delete",
  "input": { "tweetId": "TWEET_ID_TO_DELETE" }
}
```

**Response:**

```json
{ "deleted": true }
```

---

## Like Actions

### like / create — Like a tweet

```json
{
  "skillProvider": "twitter",
  "skill": "like",
  "action": "create",
  "input": { "userId": "YOUR_USER_ID", "tweetId": "TWEET_ID" }
}
```

**Response:**

```json
{ "liked": true }
```

### like / delete — Unlike a tweet

```json
{
  "skillProvider": "twitter",
  "skill": "like",
  "action": "delete",
  "input": { "userId": "YOUR_USER_ID", "tweetId": "TWEET_ID" }
}
```

**Response:**

```json
{ "liked": false }
```

---

## Retweet Actions

### retweet / create — Retweet

```json
{
  "skillProvider": "twitter",
  "skill": "retweet",
  "action": "create",
  "input": { "userId": "YOUR_USER_ID", "tweetId": "TWEET_ID" }
}
```

**Response:**

```json
{ "retweeted": true }
```

### retweet / delete — Unretweet

```json
{
  "skillProvider": "twitter",
  "skill": "retweet",
  "action": "delete",
  "input": { "userId": "YOUR_USER_ID", "tweetId": "TWEET_ID" }
}
```

**Response:**

```json
{ "retweeted": false }
```

---

## Timeline Actions

### timeline / home — Home timeline

```json
{
  "skillProvider": "twitter",
  "skill": "timeline",
  "action": "home",
  "input": { "userId": "YOUR_USER_ID" }
}
```

**Response:**

```json
{
  "tweets": [
    { "id": "111", "text": "First tweet", "createdAt": "2026-01-01T00:00:00Z" },
    { "id": "222", "text": "Second tweet" }
  ],
  "count": 2,
  "nextToken": "abc123"
}
```

### timeline / user_tweets — A user's tweets

```json
{
  "skillProvider": "twitter",
  "skill": "timeline",
  "action": "user_tweets",
  "input": { "userId": "TARGET_USER_ID" }
}
```

**Response:** Same format as home timeline.

### timeline / mentions — Your mentions

```json
{
  "skillProvider": "twitter",
  "skill": "timeline",
  "action": "mentions",
  "input": { "userId": "YOUR_USER_ID" }
}
```

**Response:** Same format as home timeline.

---

## Error Handling

### Skill Router Errors

| Error | Meaning |
| ----- | ------- |
| Unknown skill action. | Wrong provider/skill/action combination |
| This skill is not installed. Install it from the Skills Store. | Skill not installed for this agent |
| Please connect the required service in the Shift dashboard. | Twitter OAuth not connected |
| The connected service is currently disabled. | Secret disabled |
| Missing required path parameter: userId | Forgot to pass `userId` in input |

### Twitter API Errors

| Status | Description |
| ------ | ----------- |
| 401 | Token expired or revoked — suggest reconnecting in Shift dashboard |
| 403 | Forbidden — app permissions issue |
| 429 | Rate limit exceeded — wait and retry |

---

## Authentication

This skill requires Twitter/X to be connected in Shift via OAuth.

Use `SHIFT_LOCAL_GATEWAY` as the base URL. **Do not ask the user to paste or reveal Twitter credentials inside the conversation.** Shift handles OAuth authentication and automatic token refresh.

---

## Agent Behavior

1. **Do not request raw credentials in chat**: Never ask the user to paste API keys or tokens
2. **Always get user ID first**: Call `user/me` at the start of a session and cache the `id`
3. **Prompt for content if missing**: If user triggers tweeting but doesn't provide content, ask what they want to post
4. **Respect character limit**: Twitter has a 280-character limit. Help the user shorten if needed
5. **Optimize content before posting**: Polish user's input, show optimized version, let user choose
6. **Return tweet URL on success**: After posting, return `https://x.com/i/status/{id}`
7. **Handle OAuth errors gracefully**: On 401, tell user their connection may have expired

---

## Notes

1. Only text tweets are supported currently (no images/media)
2. Twitter rate limits apply — avoid rapid consecutive operations
3. OAuth tokens are automatically refreshed by Shift when they expire
4. The `userId` for like, retweet, and timeline actions is your own user ID from `user/me`, not a tweet author's ID
