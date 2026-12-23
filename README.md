# review-shell

The review page at https://thomasp2025.github.io/review-shell/. It is a public page with nothing in
it: it reads the reviews from a private repo and keeps the comments in another, with two tokens that
stay on the device.

`index.html` is built. Its source is in the private repo adscn, under `inbox/`, and
`npm run shell -- --publish` there puts it here. Do not edit it by hand: the next publish replaces it,
and its policy lets only the script it was built with run.

## Nothing secret, ever

No token, no `.env`, no review, no frame of a render and no screenshot of one goes in this repo or in
its issues. Anyone can read them.

## Links

| Address | Opens |
|---|---|
| `#/` | The inbox. |
| `#/archived` | The archived reviews. |
| `#/r/<branch>` | One review, full screen, such as `#/r/review/logo-sting`. It reads that branch alone. |
| `#/tokens` | The two tokens. |

## The two tokens

Both are fine grained (GitHub, Settings, Developer settings, Personal access tokens). Each is for one
repo, picked under "Only select repositories".

| Token | Repo | Contents | Without it |
|---|---|---|---|
| Read reviews | thomasp2025/adscn | Read-only | Nothing shows. |
| Archive and comment | thomasp2025/review-state | Read and write | The list and the reviews work. Archive, delete, answered and comments ask for it. |

The page checks a token before it keeps it. The first is refused if it can write to adscn. The second
is refused if it reaches any private repo but review-state, or can write to a public one. The check
for writing asks GitHub for a branch at a commit that cannot exist, so it never makes anything.

They are kept in the localStorage of `thomasp2025.github.io`, which every page on that address shares.
`Clear tokens` drops both, and the small pictures of the list, which the page also keeps there.

## What a session reads

Everything the page writes is in the private repo thomasp2025/review-state, on `main`.

```
state.json
comments/<branch>/<id>.json
comments/<branch>/<id>.png
comments/<branch>/<id>-clip.webm
comments/<branch>/<id>.webm
```

`<branch>` is the whole review branch, slashes included: `comments/review/logo-sting/`. The json is
written last, so the files it names are there. Files are only added. The one change is `fixed`, the answer
of a session (`npm run review:fixes -- done <id> "<answer>"` in adscn).

### A comment

```json
{
  "version": 1,
  "id": "20261223-193000-k3f9",
  "branch": "review/logo-sting",
  "post": "2026-12-23T17:09:00Z",
  "timestamp": "2026-12-23T19:30:42.118Z",
  "video": "ours-9x16.mp4",
  "timecode": { "seconds": 3.4, "frame": 102 },
  "box": { "x": 120, "y": 640, "width": 480, "height": 210, "videoWidth": 1080, "videoHeight": 1920 },
  "text": "This line sits too low.",
  "files": { "capture": "20261223-193000-k3f9.png", "voice": "20261223-193000-k3f9.webm" },
  "fixed": { "note": "It sits 40 higher now.", "timestamp": "2026-12-23T19:52:10.000Z" }
}
```

| Field | What it is |
|---|---|
| `branch` | The review branch in adscn. |
| `post` | `updated` of the review.json it was made on. Older than the one there now: the comment is on an earlier post. |
| `timestamp` | When it was saved. |
| `video` | The file in the review branch: ours, the reference, or a candidate. When the box covers more than one, the one it covers most, and ours over the reference. `null` when it covers none. |
| `timecode` | The frame, counted from 0 at 30 a second, and its time. `null` on a still. With a clip it has an `end` too, `{ "seconds", "frame" }`, where the clip stopped. The video loops, so `end` can be before the start. |
| `box` | The box in pixels of the video, from its top left, and the size of the video. A box can start anywhere on the page, so it can run past the edges of the video: `x` and `y` can be below 0. `null` when `video` is, and when the comment has no box: then it is about all of it. |
| `text` | The words. Empty when there is only a clip or a voice note. |
| `files` | Beside the json. `capture` is what the box showed on that frame: cut from the video when the box is inside it, else the page. `clip` is there when the box was recorded as it played, 30 seconds at most: webm, or mp4 from a Safari that cannot make webm. `voice` is there when one was recorded: webm, or m4a from a Safari that cannot make webm. |
| `fixed` | Not there until a session answers. `note` is the answer, shown after the words. |

Read them with the REST API:

```sh
gh api "repos/thomasp2025/review-state/contents/comments/review/logo-sting" --jq '.[].name'
gh api "repos/thomasp2025/review-state/contents/comments/review/logo-sting/<id>.json" -H "Accept: application/vnd.github.raw"
```

### The state

```json
{
  "version": 1,
  "branches": {
    "review/logo-sting": { "archived": null, "deleted": null, "answered": "2026-12-23T19:31:05.000Z" }
  }
}
```

Each mark is the time it was made, or `null`. A mark older than `updated` in the review.json of the
branch no longer counts: a new post brings the review back to the inbox, unanswered. `deleted` hides a
review from the page. It removes nothing.
