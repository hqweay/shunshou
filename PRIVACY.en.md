# Privacy Policy

[中文](./PRIVACY.md) · English

> The privacy policy for "Shunshou · Context-Aware Web Toolbox" (browser extension / userscript),
> including a note on analytics for the product website.
> Last updated: 2026-09-20

## In one line

Shunshou does not collect, store, or upload any of your data. There is no account and no server.

## How data flows

- Page content is read and rendered locally in your browser only when **you act on purpose** (clicking an action, clicking "Generate" or "See what you can do on this page" on the "AI" page to let AI configure something, or when you have enabled "auto-run" for that action); auto-run is off by default, enabled per action, and runs only on matching pages that are currently open (it does not run when the site is set to "Quiet" or "Off").
- **Text in input boxes**: also read only when you act on purpose, and **only from the one editable you have focused** (`<input>` / `<textarea>` / contenteditable) — it never scans the page, never reads other fields, and never reads password fields. It feeds your action templates and AI prompts; actions that "work on the focused input box" also **write the result back** into that box (see below).
- **Writing back into an input box**: touches only the editable you have focused, and carries four guards — the page replaced that box mid-way, you typed more while waiting, the box is still mid–IME composition, or it is read-only. **Any of these aborts with a plain-language message and never overwrites what you typed**; on failure the result stays in the message text and is never copied to your clipboard. It is the same class of page write as "Fill input": synthetic, best-effort, and no promise that rich text editors will accept it.
- Writing to notes: content is sent directly to the note service you configure (Orca Note MCP endpoint / SiYuan kernel address / Qua local endpoint), with no third-party relay.
- Saving to Obsidian: content is handed to the **Obsidian app installed on your machine** via an `obsidian://` deep link (the body goes through the system clipboard); it is not sent to any network service and does not pass through us.
- Generating a share card: the image is drawn locally in the browser with Canvas; cover images and the like are fetched from the target page / image host.
- Using **translation (the on-device default)**: the translation is produced **on your own machine by your browser's built-in translation** (desktop Chrome / Edge 138+) — **the text is not sent to any server, does not pass through us, and is not used for training**; the first time you use a given language pair the browser downloads that language pack itself (tens of MB, after which it works offline). Features that genuinely need a large model — polish / summary / AI summary — are not on this path.
- Using **AI extraction** (only after you enable and configure it): page content / your selection is sent to the **model endpoint you choose** (if you configure a local model, it never leaves your machine); it does not pass through us and is not retained by us. Nothing else depends on AI — **translation works out of the box**.
- Using the **AI config assistant / AI suggestions** (only after you enable and configure it): the **intent** you type, the capability list, and (when generated from the in-page Studio) a **structure summary of the current page** (a class / id vocabulary) are sent to the **model endpoint you choose** to draft a config; clicking "**See what you can do on this page**" also sends the **current page's text**, its structure summary, and matching site-adaptation signals over the same channel to suggest candidate actions for the page type. Both read the current page only when you click, do not pass through us, and are not retained.
- Using the **Action Market**: it only downloads JSON configuration (actions / prompts and other pure data) from the catalog URL you subscribe to; it uploads no local information.
- Using **config sync** (only after you turn it on and fill in an address): clicking "Fetch" reads your config from the **Gist address** you entered, and "Update the cloud copy" writes your config back — to **the Gist under your own account**, not through us; what sits in the cloud is **plain text** (encryption is not built yet, and the UI says so). Nothing is requested unless you click.

## Local storage

The following is stored only in your browser locally (`chrome.storage` for the extension, GM storage for the userscript):

- Toolbox configuration (modes / scenes / actions / extraction rules / preferences)
- Connection info and secrets (note-service tokens; the config file stores only references, secrets are stored separately)
- Local scripts (the extraction functions you write yourself)
- Action usage records (click counts / success or failure / duration; no page content, clearable in one click on the "Runs" page)
- Browsing footprint (time on page / site / recent visits; on by default, can be turned off or cleared anytime under "Browsing footprint" on the "Runs" page; sites set to "Off" are not counted)
- **Web highlights** (the text and anchors you marked; stored only on your machine, not part of config export and not part of config sync; capped at 200 per page)
- **Config sync settings** (the Gist address, the device name, an optional GitHub token, and the remote revision recorded on this machine)

Clearing the extension data or the userscript storage removes them.

## What the permissions are for

- `storage`: to save the configuration and secrets above.
- Site access (`host permissions` / `*://*/*`): to show the floating orb on web pages and read the current page's content according to your actions (once you set a site to "Off", no UI is shown there and no page content is read).
- `downloads` (extension): only for "save locally" — when you actively click a save-type action, it writes the file generated in that run (Markdown / text / images) to your Downloads folder; it does not read, list, or manage your existing downloads.
- `userScripts` (extension): to run the "local scripts" you write yourself; when not enabled, the feature only shows a hint.
- `contextMenus` (extension only): the page context menu — right-clicking a web page lists the actions available on that page, and the one you pick runs on **the current page** (same action and same execution path as in the floating orb). Menu contents are held in **local memory** per tab; the background reads no tab URL, title or page content. **Right-clicking inside an input box shows the same group**; our items are **appended to** the browser's native menu rather than replacing it, so copy / paste keep working.
- **Userscript**: it does not use the extension permissions above; instead the userscript manager provides equivalent APIs (GM storage / clipboard / cross-origin requests / notifications / open tab). The manager shows you that grant list at install time.

## Chrome Web Store data-usage declaration

**The only category involved: Website content.**

- **Website content**: the extension reads the visible text / image URLs / links of **only the current page**, and only when **you act on purpose** (clicking an action, or when you have enabled "auto-run" for that action), to produce the result you configured (copy to clipboard, write to your own notes, render a share card). Auto-run is off by default, enabled per action, and runs only on matching pages that are currently open — no background bulk collection; sites set to the "Quiet" tier never trigger (and sites set to "Off" read no page content at all). **On-device translation sends nothing anywhere** — it is produced on your machine by the browser. Among these, "write to notes" and "AI extraction" send content to **a service you configure yourself** (Orca Note / SiYuan kernel / Qua local endpoint / your model endpoint) — it does not pass through us, and we have no server that could receive it; the **AI config assistant** sends your intent, the capability list, and the current page's structure summary to your configured model endpoint only when you click "Generate", and clicking "See what you can do on this page" also sends the current page's text and matching site signals to that same endpoint; "save to Obsidian" instead hands content to the Obsidian app on your machine, so it never leaves your device. Cover images and the like are fetched from the relevant image host only when you generate a share card. **Config sync** (only after you turn it on and fill in an address) sends **your configuration** (without secrets) to **the Gist under your own account** — that is configuration, not page content, and it likewise does not pass through us.
- **Some site-specific actions call that site's own API**: for example, "Bilibili subtitles" (including AI-generated subtitles) calls Bilibili's own API to fetch the subtitles. Such requests go directly to the site you are already viewing and carry that site's existing login state in your browser (so that logged-in users can get the subtitles; when you are not logged in, it only says "login required" and makes no attempt to bypass anything). They do not pass through us and are not sent to any third party.

**No other category is involved, item by item:**

- **Browsing history**: the extension reads the single page you actively act on, only to show the orb and actions (once you set a site to "Off", there is no UI on that site and no page content is read); there is also a **local browsing footprint** (time on page / site / recent visits), on by default, stored only on your machine, never uploaded or exported, and can be turned off or cleared anytime under "Browsing footprint" on the "Runs" page — sites set to "Off" are not counted.
- **User activity**: no network monitoring on pages. Only when you explicitly configure "web operations" such as "click / fill" in an action will the extension dispatch synthetic events (ordinary clicks / input, not background monitoring or rewriting of your actions) to the current page per your configuration; the action usage records on the "Runs" page count only the trigger count / success or failure / duration of **this extension's actions**, stored locally, with no page content, clearable in one click, and never exported.
- **Authentication information**: note-service tokens / model API keys are entered by you and stored only on your machine (exported config files **do not contain secrets**), and are used only to access the service you configured.
- **Personally identifiable information / health / financial and payment info / personal communications / location**: not read, stored, or uploaded.

Shunshou contains no analytics, advertising, or crash-reporting SDK; apart from the actions you trigger, the "Check for updates" you click manually, and the "Fetch / Update the cloud copy" you click yourself, it makes no network requests on its own. The one nuance worth naming is the **on-device translation language pack**: that download is made by **your browser itself** (over the browser's own update channel, not through our servers, and we neither see nor control it) — the extension does not issue that request.

## Third parties

Every "does not collect / does not upload" statement above is about the **extension / userscript itself**: Shunshou bundles no analytics, advertising, or crash-reporting SDK, and the action usage records on the "Runs" page are stored locally and never uploaded. Except for actions you actively trigger and the manual "Check for updates" (which requests only public release info from GitHub Releases), the extension makes no network requests.

## Analytics on the product website (landing page)

This section is about the **product website only**, not the extension / userscript — the extension has no analytics of any kind.

The website at <https://shunshou.leay.net/> uses **Google Analytics (GA4)** to count visits, purely to see how many people are looking at the product. Loading the page makes a request to Google and writes a cookie used to tell visitors apart; what is measured is the **visit itself** (page, referrer, region, device). It does not involve your page content, notes, configuration, or any local data — none of that ever passes through the website.

To opt out: browse the site in a private window, or block Google Analytics (for example with uBlock Origin).

## Contact

Questions? Please use [Issues](https://github.com/hqweay/shunshou/issues).
