# fetch doesn't fail on a 401 or a 500

`fetch` only rejects when there is no answer at all, like no internet. "Permission denied" still counts as an answer, so this never shows the message:

```js
fetch(url, { method: "PUT", body }).catch(() => toast("Save failed"));
```

Check `ok` yourself:

```js
const r = await fetch(url, { method: "PUT", body });
if (!r.ok) throw new Error(r.status);
```
