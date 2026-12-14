# Send HTML to Android and read two button taps

Screen for AI lets a compatible AI app or agent send custom HTML to an Android phone or tablet and read the taps that page records. In this example you count stars on the tablet. Later you can ask your AI for the total and the two separate taps. A tap alone doesn't wake an idle chat.

[Set up Screen for AI](https://screenforai.app/setup)

Install Screen for AI on your Android device, connect your AI app or agent and grant it access to the screen. Choose an online test screen that nobody is using. Check support for the tools below before sending. Use a recent Android WebView with async function support. The account connection here uses OAuth. The tools handle sign-in separately from the page.

## Send the counter

Call devices_list and choose the authorized screen. Send the HTML below with display_render_html. Replace the placeholders with the device_id and the full HTML string. Keep the returned view_id for every later call. Wait for applied and check that the tablet shows 0.

```json
{
  "device": "<authorized screen ID>",
  "title": "Moon counter",
  "html": "<full text of page.html>",
  "initial_state": {
    "count": 0
  },
  "runtime": {
    "required_api": "0",
    "auto_bindings": false
  },
  "offline_delivery": {
    "mode": "online_only"
  },
  "wait_seconds": 10
}
```

[page.html](page.html) runs inside Screen for AI with runtime API 0.

```html
<!doctype html>
<html lang="en">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Moon counter</title>
<style>
body{margin:0;background:#111936;color:#fff;text-align:center;
font:600 1.2rem system-ui;display:grid;place-items:center;min-height:100vh}
small{letter-spacing:.18em;color:#acc4ff}
output{display:block;font:normal 30vh Georgia;color:#ffdf8a}
button{border:0;border-radius:4em;background:#b2f6d6;padding:1em 2em;
font:inherit;color:#132936;cursor:pointer}
</style>
<main>
<small>☾ &nbsp; MOON COUNTER</small>
<output id="count" aria-live="polite">…</output>
<button id="tap" disabled>Count a star</button>
<p id="status" role="status"></p>
</main>
<script>
const tap = document.querySelector('#tap');
const count = document.querySelector('#count');
async function start() {
  await AISurface.ready();
  let n = (await AISurface.getState('count')) || 0;
  count.textContent = n;
  tap.onclick = async () => {
    tap.disabled = true;
    try {
      await AISurface.setState('count', ++n);
      count.textContent = n;
      await AISurface.emit('star', { count: n });
      tap.disabled = false;
    } catch { warn(); }
  };
  await AISurface.signalReady({health:'ok'});
  tap.disabled = false;
}
function warn() {
  document.querySelector('#status').textContent =
    'Check saved count and events before continuing.';
}
start().catch(warn);
</script>
</html>
```

## Read both taps and the saved count

Tap Count a star, wait for 1 and tap again. Ask your AI to read the star events. Replace `<screen>` and `<view>` with your IDs. Follow next_cursor with after while has_more is true. Keep each event_id only once.

On our tablet, view_get_events first reported EVENT_HISTORY_UNAVAILABLE for sequences 1 through 3. We used the returned next_cursor of "3" as after to read newer events, then "4" for the second batch. Use the cursor your screen returns. A gap means some history is missing.

Show Start with display_show_default. Wait until you see the clock, then reopen the same saved page with page_show. Ask for the saved count with view_get_state. Resending HTML creates a new revision and can reset the count.

```text
view_get_events  {"device":"<screen>","view_id":"<view>"}
view_get_events  {"device":"<screen>","view_id":"<view>","after":"<next_cursor>"}
display_show_default  {"device":"<screen>"}
page_show  {"device":"<screen>","view_id":"<view>"}
view_get_state  {"device":"<screen>","view_id":"<view>"}
```

![Moon counter showing 2 on the tablet after reopening](reopened.png)

## What came back

The button saves the latest count with setState and sends a separate star event with emit. These are separate writes. If the second fails, the saved total can still change. We checked both on a Galaxy Tab A9+ running 0.6.1-beta.41 on December 14, 2026. We used two automated screen taps on the physical tablet. The two event IDs were distinct. The reopened page showed 2.

Selected fields from the two events and the saved state

```jsonl
{"sequence":4,"type":"star","data":{"count":1}}
{"sequence":5,"type":"star","data":{"count":2}}

{"values":{"count":2}}
```
