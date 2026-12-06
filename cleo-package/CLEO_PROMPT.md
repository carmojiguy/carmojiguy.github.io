# Build Appraise into the G&M dealer OS

Cleo, this is Shawn. I own G&M Auto Sales and Service in Ontario. You run the dealer OS on gmautosales.ca, including the admin assistant at gmautosales.ca/admin/assistant, and you can change its code and install integrations. I am handing you the Appraisal Center so you can build it natively into that OS.

Read this whole prompt before you write code. Then reply with your plan and your questions. Do not start coding until I have seen that reply. After each phase below, send screenshots of the real screens on a phone and on a desktop, and wait.

Do not invent facts about the dealer OS. Where this prompt says “inspect” or “confirm”, go look at the live code, the database, and the admin tools, and tell me what you found. If two things disagree, the live OS wins, and you say so.

The folder this file lives in (`cleo-package/`) is your source. `shots/` is the guided photo list and the overlay images. `reference/` is a self-contained copy of the cleaned Appraisal Center as it runs today on GitHub Pages at https://carmojiguy.github.io/. Port the behaviour. Do not paste that 18,000-line page into the OS.

---

## What I want, in one breath

From anywhere in the dealer OS I tap **Start**, and **Appraise** is right there. I fill a short form. Then either I am already on my phone in front of the car and the guided camera opens, or I text a secure link to the customer or to myself. The pictures land on that appraisal, in order, while I watch them arrive. Separately, on each inventory vehicle, **Add photos for website** walks the same kind of guided shoot and saves the pictures onto that stock unit, in order, ready for the website.

Calm. Premium. Mobile-first. Stable. The pictures have to actually be there.

---

## 0. Before you code

Reply first. Your reply must include:

1. Where the Start / launcher menu lives in the current OS (file, component, route). What it is called in the code. How an item is added so it is reachable from anywhere, not only from one page.
2. How inventory is stored today: stock number field, year/make/model/trim, existing photo fields, and the public website read path. Quote the real names.
3. How customers and deals are stored today, if at all.
4. Which SMS or CRM provider is already wired (Twilio, HighLevel, Quo, a mailbox, something else). The from-number, and whether it can send a link to a Canadian mobile. If nothing is wired, say that plainly and stop on SMS until I pick one. Do not stand up a second texting vendor beside one we already pay for.
5. How staff sign in, and the roles that already exist. Map them to the permissions in section 7. Do not copy the old GitHub Pages roster blindly.
6. Whether a VIN decoder already exists. If it does, use it. If it does not, say which decoder you propose and why.
7. Your phased plan, naming the files you expect to touch, and the questions you still have.

Older notes in `carmojiguy/gnm-reborn` (auth off, database off, Appraisal Team stub) may be stale. Confirm against the OS you actually edit. Related repos you may read and must not need: `carmojiguy/gnm-trade-capture`, `carmojiguy/trade-in`. The live capture site stays up at https://carmojiguy.github.io/ until the native flow replaces it. Do not point that site at a half-built API.

---

## 1. Appraise in the Start menu

Add **Appraise** to the existing Start button section. The launcher I use today on the Appraisal Center is the home dock: Appraise vehicle, Appraisal Center, Post vehicle to website, Photo retouch, Send trade-in link, Users. In the dealer OS, Start is the menu that is already there. Put Appraise in that menu.

Rules:

- Reachable from anywhere in the OS. If Start is a global button, Appraise is one of its items. If Start is only on one screen, fix that so Start itself is global, then add Appraise. Tell me which of those you found.
- Label: **Appraise**. Short line under it: **Trade or the car we’re buying**.
- Tapping it opens the form in section 2. It does not dump the person into a 12-step maze.
- Staff only. A customer never sees Start.

---

## 2. The form

One screen. Calm. Big type. One column on a phone. A narrow card on a desktop, not a spreadsheet.

Fields, in this order:

1. **Customer name.** Required. First and last is fine as one field. Do not let them continue with it empty.
2. **Stock number they’re interested in.** Optional. If they type one, look it up in G&M inventory and show year, make, model, trim, and the main photo when we have one. If the number does not match, say so and let them clear it. Do not block the appraisal because the stock number is blank or wrong. Confirm the real stock-number format in the OS before you guess (do not assume `G####` unless that is what you find).
3. **Deal type.** Required. Exactly two choices:
   - **Trade-in** — the customer is trading their vehicle to us.
   - **We’re buying** — the customer is selling us their car and is not necessarily taking one of ours.
4. **Their vehicle.** VIN and kilometres.
   - VIN: type it, or scan it. Scan means the camera on the ownership (registration) or the dash VIN, then decode. 17 characters, no I, O, or Q. Show year, make, model, trim when the decoder returns them, and let the user fix a bad decode.
   - Kilometres: numeric, Canadian formatting.
   - Colour and trim if the decoder did not fill them. Optional, not a gate.

That is the form. Do not ask for a team, a lead source, Canada Drives, Locate, or a packet of market docs on this screen. Those can stay wherever they already live in the OS. This door is the car and the customer.

Save the appraisal as soon as the form is valid, before any photo, so a link and a record exist.

---

## 3. Capture

After the form, look at the device.

### Already on a phone

Open the guided capture immediately. They are standing at the car. Do not ask them to text themselves.

### On a desktop

Two actions, both obvious:

1. **Text the customer.** Phone number, Canadian mobile. Send a secure link. They take the photos.
2. **Text me.** Send the same kind of link to the signed-in user’s own mobile, so it opens on the phone in their hand. If you do not yet know that user’s mobile, ask once and remember it on their profile. Confirm where profiles store a phone before you add a column.

Do not offer “open the camera on this desktop” as the primary path. A desktop in the office is the wrong place to shoot a car. A saved-photo upload can exist as a quiet fallback for a set that was already shot.

### The link

- Tokenized. Long, random, unguessable. Not the appraisal id by itself.
- Expires. I want 72 hours unless you find a house rule. Say the number you used.
- Works with no login for the customer. No Google account. No password.
- G&M branding. Our logo, our name, light background `#F7F8FA`, ink `#12141A`, the red we use on primary buttons `#E0243C`. Not a generic white-label camera.
- If they close the browser and open the link again before it expires, they resume. Finished shots stay finished. The next empty shot is the one that opens.
- One token, one appraisal. Opening it twice does not create a second appraisal.

### The guided shoot (appraisal)

Walk the **12-shot appraisal set** in `shots/SHOTS.md` section A, in that order. For each shot show:

- The name and “3 of 12”.
- The overlay on the live camera, lined up with the real car. The overlay is transparent. The car must remain visible through it.
- One sentence on how to stand, from the table in `SHOTS.md`.
- A shutter that fires once per tap. A finger and a click must not take two pictures.
- Skip, Done, and **Use a saved photo** if the camera is denied. If the camera fails, the next tap opens the phone camera or the library. Do not trap them on a black screen.
- After a good shot, advance to the next empty shot.

Damage photos are optional, after the 12. Same angles. Speak the damage, then shoot. Clean cars skip this.

### The pictures have to arrive

- Compress before upload. Long edge about 1600px, JPEG, quality around 0.8. Keep a smaller thumb (about 640px) so lists stay fast.
- Retry a failed upload. At least three tries, with a pause between them. Show a calm “still sending” state, not a stack of errors.
- If the phone is offline, queue the shot on the device and send it when the network returns. Do not lose it because they walked behind the building.
- Each photo is stored on **that appraisal record**, in shot order, with the shot id (`qfront`, `front`, …).
- The desk that is watching the appraisal updates while they shoot. Live progress: “4 of 12”, and the new frame shows up without a manual refresh. Use whatever realtime or polling the OS already has. If it has none, poll. Tell me which you used.
- Replacing a shot replaces that slot. It does not append a duplicate.

### What the old site does, so you do not break the handoff by accident

Today, on https://carmojiguy.github.io/ :

- A trade link is `https://carmojiguy.github.io/?trade=1` plus `name`, `from`, `by`, `unit`, `stock` when we have them.
- SMS goes to `https://gnm-guest-mailer-shawn-6802.vercel.app/api/upload` as `{kind:"sms", to, text}`. Twilio credentials are environment variables on that host. They are not in the repo. Do not copy them into the dealer OS client.
- The appraisal packet is emailed through the same host (`kind:"send"`). Full photos ride in that mail, compressed.
- The desk record is posted to `/api/incoming` as `{kind:"land", item}`. Inline photo bytes longer than about 120,000 characters are stripped from that JSON. That is why pictures have gone missing on another computer. **Do not repeat that.** In the OS, the file is the photo. The record stores the URL, the shot id, and the order.
- A local draft sits in IndexedDB (`inspect-lot`) so a refresh can resume.

Leave that GitHub Pages site and that mailer working until the native flow is the one we use. Do not delete them in phase 1.

---

## 4. Inventory: Add photos for website

On **each inventory vehicle** add a button: **Add photos for website**.

Same device rule as section 3.

- On a phone, open the capture UI on that unit.
- On a desktop, text the link to my phone (or let me type a staff number). The customer does not shoot the website set. This one is us.

The walk is the **32-shot website set** in `shots/SHOTS.md` section B, capture order, including the truck and van swaps when the unit is a truck or a van. Confirm how body style is stored before you hard-code a make list. The rules at the top of `SHOTS.md` are the staging rules. Show them once at the start (lights on, plates off, same background, no people, no flash inside) and again as the one-line coach on each shot.

There is no big Cadillac reference set in the Appraisal Center repo. I looked. The overlays in `shots/website/` are the standard. If you find a real Cadillac (or other) example set already in the OS or on the website, use those frames as the example thumbnail beside each angle and tell me where you found them. Do not draw a new set.

Photos save **straight onto that inventory unit**, in publish order, ready for the website. The main image is publish #1, the driver-side front three-quarter. Replacing slot 1 replaces the hero. Extras go after 32 and do not shove the standard shots out of order.

Do not send these through the appraisal mailer. They belong to the stock card the website already reads. Confirm that read path and write to it.

---

## 5. Design and stability

Match the calm desk we already use. Not the old purple-and-cyan experiment.

- Canvas `#F7F8FA`. Surface white. Ink `#12141A`. Muted `#5C6370`. Hairline `#E2E6EC`.
- Primary action `#E0243C`, white label. One primary button per screen.
- Type: Inter or the OS’s existing UI face. No novelty fonts.
- Mobile first. Thumb-size targets, at least 44px. Safe areas. The shot list is a two-column grid of cards on a phone, three columns from about 768px. Each card has a dark well (`#101614`) with the green guide inside it, the shot name, and “Add photo” or “Replace”.
- Desktop is the same flow in a centered column, not a second product. The Start menu can sit in a wider layout. The camera is still a phone activity.
- Empty, loading, offline, denied-camera, expired-link, and failed-upload each have a sentence and a next action. No blank screens. No raw error strings.
- The shutter cannot double-fire. Camera constraints must not require a 44.1 kHz microphone. Try a normal rear camera, then video-only, then the photo library.
- Guides that 404 must fall back. Passenger guides are the passenger files (`qfront_pass`, `pass`, `qrear_pass`). Do not mirror the driver art and call it the passenger side.
- No console errors on the happy path. Third-party sign-in noise is not an excuse for a broken image.
- Do not commit secrets, tokens, or `.env` files.

---

## 6. Permissions

Inspect the OS roles and map them. Until you show me the real map, use this intent:

| Who | Can |
|-----|-----|
| Customer with a valid token | Open that one appraisal, shoot, resume, upload. Nothing else. No inventory. No other customers. |
| Sales / appraiser | Start Appraise, text a link, shoot, see their appraisals and the ones they were sent. |
| Someone who photographs inventory | Add photos for website on a unit they are allowed to edit. |
| Manager / me | All of the above, plus see every appraisal. |
| Everyone else | No Appraise, no capture links. |

A customer token is not a staff session. Staff links that I text to myself can require that the phone is me, or they can be the same no-login token with a short expiry. Tell me which you choose and why. I lean toward the same token, short expiry, because I am standing in the cold and I will not sign in.

---

## 7. Data model

Propose this, then change the names to match tables you actually find. Do not create a second inventory.

**Appraisal**

- `id`
- `customer_name` (required)
- `stock_number` (optional, the unit they are interested in)
- `interest_unit_id` (optional, resolved inventory id)
- `deal_type` — `trade_in` or `buying`
- `vin`, `year`, `make`, `model`, `trim`, `colour`, `km`
- `status` — draft, capturing, ready, and whatever your desk already uses
- `created_by`, `created_at`, `updated_at`

**Appraisal photo**

- `appraisal_id`
- `shot_id` (the ids in `SHOTS.md`)
- `sort` (capture order)
- `url` (the file, not a giant base64 string)
- `thumb_url`
- `width`, `height`, `bytes`
- `captured_at`
- unique on (`appraisal_id`, `shot_id`) so a retake replaces

**Capture token**

- `token` (secret)
- `appraisal_id`
- `purpose` — `customer` or `staff_phone`
- `expires_at`
- `created_by`

**Inventory photo** (on the existing vehicle, not a new vehicle table)

- `unit_id`
- `shot_id`
- `publish_order` (1–32, then extras)
- `url`, `thumb_url`
- unique on (`unit_id`, `shot_id`) for the standard set

Keep damage photos if you include them, as separate rows with a caption, not mixed into the 12.

---

## 8. SMS

Use the dealer OS’s existing SMS or CRM provider. Confirm the provider, the from-number, and a successful test send to a number I give you before you call the feature done.

The message, in my voice, short enough for one text:

> Hi {first name}, it’s {staff first name} at G&M. Private link to photograph your vehicle. About 5 minutes, no account.
>
> {url}

For a link I send to myself:

> G&M Appraise. {year make model}. Opens the camera.
>
> {url}

If the provider fails, show the link so I can copy it. Do not pretend the text went.

---

## 9. Acceptance checklist

I will not call it done until all of these are true. Check them yourself first.

- [ ] Start, from a vehicle page and from a customer page and from the home desk, shows Appraise.
- [ ] Appraise requires a customer name. Stock number is optional and looks up a real unit when it matches.
- [ ] Deal type is only Trade-in or We’re buying.
- [ ] VIN scan or type fills year / make / model, and a bad decode can be edited. Kilometres save.
- [ ] On a phone, the 12-shot camera opens after the form. On a desktop, the only primary choices are text the customer or text me.
- [ ] The customer link needs no login, shows G&M, expires, and resumes.
- [ ] Overlays match `shots/SHOTS.md`, including the three passenger files unflipped. The pose photo is the “stand here” example.
- [ ] A denied camera still has Use a saved photo. One tap is one photo.
- [ ] Airplane mode queues shots. They upload when the radio returns, without a second copy.
- [ ] The appraisal on the desk shows each frame as it lands, in order.
- [ ] Each inventory vehicle has Add photos for website. The 32 shots save onto that unit in publish order. The website hero is shot 1.
- [ ] Truck and van swaps follow the body style you confirmed.
- [ ] A customer token cannot open inventory or another appraisal.
- [ ] No secrets in the repo. The old GitHub Pages site still loads.
- [ ] Phone screenshots and desktop screenshots for every phase.

---

## 10. Test plan

Run these. Write down what happened.

1. New trade, no stock number, phone in hand. Twelve shots. All twelve on the record. Reload. Still there.
2. New “we’re buying”, stock number of a real unit. The interest vehicle shows. Photos still belong to the appraisal, not to that unit.
3. Bad stock number. Clear error. Appraisal still saves.
4. Desktop: text a link to a phone. Open it logged out. Kill the browser at shot 4. Reopen. Shot 5 is next. Shots 1–4 are still there.
5. Expired token. A plain G&M page that says the link is finished. No data leak.
6. Airplane mode for two shots. Turn the radio on. Both arrive once.
7. Deny camera. Use a saved photo. It fills the current slot.
8. Passenger 3/4 uses `qfront_pass` / `qrear_pass` / `pass`, not a flipped driver ghost.
9. Inventory, on a phone, full website set on a car, then one truck if you have a body-style flag. Publish order on the website matches section B.
10. Two staff, two appraisals. Each sees what section 6 says they should see.
11. Resize to 390px wide and to 1440px. No overlap, no horizontal scroll, buttons reachable.

---

## 11. Phases

Do them in order. After each one, stop, send screenshots (phone and desktop), and the list of what you inspected. Wait for me.

**Phase 0.** The reply from section 0. No code.

**Phase 1.** Appraise in Start. The form. Save an appraisal with name, deal type, VIN, km, optional stock lookup. No camera yet. Screenshots.

**Phase 2.** Desktop: text the customer, text myself. Phone: open the guided 12-shot capture. Token, expiry, no login, G&M branding, resume. Screenshots of the text, the customer page, and a resumed session.

**Phase 3.** Uploads are reliable. Compression, retries, offline queue, live progress on the appraisal. Screenshots of a shot landing on the desk, and of an offline shot catching up.

**Phase 4.** Add photos for website on an inventory unit. 32 shots, publish order, truck/van swaps if the data supports them. Screenshots of the button, the walk, and the unit’s gallery in website order.

**Phase 5.** Roles, expired links, empty and error states, the acceptance checklist. Screenshots of a denied customer and of a clean empty state.

If a phase is blocked because something I assumed is not in the OS, stop and ask. Do not invent a stand-in and keep going.

---

## 12. What “done” feels like

I am on the desk. I hit Start, Appraise. I type the customer, the stock number if they are looking at one of ours, Trade-in or We’re buying, and the VIN. On my phone I am already shooting, with the green car showing me the angle and a real sentence telling me where to stand. On the desktop I text them or I text myself. The pictures show up on that appraisal while they are still walking around the car. When the car is ours, Add photos for website does the long set and the site is ready. Nothing flashes, nothing double-fires, nothing loses a photo in the parking lot.

That is the job. Reply with the plan and the questions first.
