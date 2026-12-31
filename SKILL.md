---
name: weibo-batch-privacy
description: Use Chrome DevTools MCP inside an already-logged-in Weibo browser tab to safely batch-set all (or selected) Weibo posts to private ("仅自己可见", visible.type=1) with single-item smoke test, 418 rate-limit cooldown handling, single-threaded pacing, and independent full-list verification. Trigger when the user asks to hide all Weibo posts, 批量隐藏微博, 微博设为仅自己可见, or clean up old Weibo visibility.
---

# Weibo Batch Privacy (Chrome DevTools MCP)

> Safe, local-only workflow by **LynxFlow** (`https://www.lynxflow.co` / `https://blog.lynxflow.co` / TG: `https://t.me/Lx_groups`). No third-party credentials or cookie exports required — runs strictly inside the user's own logged-in Chrome tab.

## Iron Rules
1. **User logs in personally**: Open `https://passport.weibo.com/sso/signin` and wait for the user to log in. Never ask for passwords, SMS codes, or QR tokens.
2. **Smoke-test 1 post first**: Always test `/ajax/statuses/modifyVisible` on a single `idstr` and verify `status === 200` and `visible.type === 1` before looping.
3. **One ID per request**: Weibo's `/ajax/statuses/modifyVisible` rejects comma-separated `ids` with `400 param error`.
4. **Respect `418`/`429` immediately**: Stop on the first `418`/`429`/`403`, schedule a 3-minute cooldown, probe page 1 read-only, then resume **single-threaded** with `~650ms` delay in batches of `40–45`.
5. **Independent full audit at the end**: Re-fetch all pages of `/ajax/statuses/mymblog` and confirm `nonPrivateCount === 0`.

## Exact Workflow

### 1. Detect logged-in user & count posts
```js
async () => {
  const uid = window.$CONFIG?.user?.idstr || window.$CONFIG?.user?.id;
  const r = await fetch(`/ajax/statuses/mymblog?uid=${uid}&page=1&feature=0`, { credentials: 'include' });
  const j = await r.json();
  return { uid, total: j.data?.total, count: j.data?.list?.length };
}
```

### 2. Single-post smoke test
```js
async (id) => {
  const xsrf = decodeURIComponent((document.cookie.match(/XSRF-TOKEN=([^;]+)/) || [])[1] || '');
  const r = await fetch('/ajax/statuses/modifyVisible', {
    method: 'POST',
    credentials: 'include',
    headers: { 'Content-Type': 'application/json;charset=UTF-8', 'X-XSRF-TOKEN': xsrf },
    body: JSON.stringify({ ids: id, visible: 1 })
  });
  return { status: r.status, body: await r.text() };
}
```

### 3. Paced batch update (45 items/run, 650ms delay)
Fetch all pages, filter `visible.type !== 1`, update sequentially with `setTimeout(650)`, and break immediately on `418`/`429`/`403`.

### 4. Final verification
Re-fetch all pages and assert `totalFetched === privateCount && nonPrivateCount === 0`.
