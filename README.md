# Candy Appliance Card for Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/docs/faq/custom_repositories/) [![Validate](https://github.com/spikey1965/ha-candy-appliance-card/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/spikey1965/ha-candy-appliance-card/actions/workflows/validate.yml) [![Release](https://img.shields.io/github/v/release/spikey1965/ha-candy-appliance-card?include_prereleases)](https://github.com/spikey1965/ha-candy-appliance-card/releases/latest) [![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bobgreggr)

A washer and tumble dryer card for **Candy / Haier / Hoover Simply-Fi** machines that use the [Candy integration by bigmoby](https://github.com/bigmoby/home-assistant-candy). The machine is drawn on the card with a progress ring round the door, the time left on its display, and the laundry turning while it runs. You can start, pause and stop the washer from the card.

📖 [Step-by-step guide and live demo](https://mymediabuild.uk/home-assistant-candy-washer-dryer-card/) · ☕ [Buy me a coffee](https://buymeacoffee.com/bobgreggr)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=spikey1965&repository=ha-candy-appliance-card&category=plugin)

![Washer and dryer running](images/running.png)

> **Beta.** I don't own a Candy machine. The card is built from the integration's source code and tested against
> simulated states. If you try it, please [open an issue](../../issues) with your model and what you see.
> Those reports are what will get it out of beta.

Sister card of the [hOn washer & dryer card](https://github.com/spikey1965/ha-hon-appliance-card) (for machines on the hOn app).

## What it does

- Status: Ready, Running (with the wash phase), Paused, Delayed start, Finished, Error, Off
- Time left on the machine's display, the end time, and a progress ring round the door
- Programme, temperature and spin (washer) or dryness level (dryer)
- **Start**: while the washer is Idle, pick a programme (or tap a favourite) and press Start
- **Pause** and **Stop** while a cycle runs (Stop asks first)
- Notes when Remote Control is off, when the machine reports an error, and when the dryer's water tank is full or its filter needs cleaning
- Text in English, Italiano, Français, Español, Deutsch, Nederlands, Polski and Português (see [Languages](#languages))

![Picking a programme](images/start.png)

**Limits that come from the integration and the machine:**
- The buttons only work with **Remote Control** switched on at the machine, and with the integration in **Full Control** mode.
- Candy has no remote resume. A paused cycle has to be carried on from the machine.
- The integration has no dryer controls, so the dryer card shows status only.

## Install

### Marketplace (recommended)

1. Go to **Settings → Marketplace** and click **Add from link**. This asks you to connect GitHub.
2. Paste `https://github.com/spikey1965/ha-candy-appliance-card` and choose the type **Dashboard** if asked.
3. Find **Candy Appliance Card** under **New**, open it and click **Install**. Reload your browser.

Because it's a beta, Marketplace shows a short code such as `f5fa069` instead of a version number, which is normal. To get the numbered beta instead, open the **⋮ menu → Include pre-releases → Include** before you install.

The first time you use Marketplace, tick **I understand the risks and agree** and click **Continue**.

On a version older than 2026.11, Marketplace is still called HACS. Use **Download** in place of Install and **⋮ → Custom repositories** in place of Add from link.

### By hand

Copy `candy-appliance-card.js` to `/config/www/`, then add a dashboard resource
(Settings → Dashboards → ⋮ → Resources): `/local/candy-appliance-card.js?v=0.2.0`, type **JavaScript module**.

## Add the card

```yaml
type: custom:candy-appliance-card
entity: sensor.washing_machine
favourites: [Cotton, Synthetics, Mixed]
```

```yaml
type: custom:candy-appliance-card
entity: sensor.tumble_dryer
```

`entity` is the machine's main sensor (its state is Idle, Running, Finished and so on). The card finds the
other sensors and buttons on the same device by itself, whatever you named the machine.
Without `entity`, it uses the first Candy washer it finds (or dryer, with `appliance: dryer`).

| Option | Default | What it does |
|---|---|---|
| `entity` | first Candy machine | main sensor, e.g. `sensor.washing_machine` |
| `appliance` | from the entity | `washer` or `dryer` |
| `name` | Washer / Dryer (in your language) | card title |
| `language` | your Home Assistant language | `en` `it` `fr` `es` `de` `nl` `pl` `pt` |
| `colour` | blue / orange | accent colour, e.g. `"#4fb3ff"` |
| `favourites` | none | programme names exactly as in the integration's *Wash program* select, shown as quick picks |
| `show_start` | `true` | `false` hides the programme picker |
| `finish` | `white` | machine colour: `white`, `graphite` or `black` |
| `style` | `photo` | `drawn` = a simpler drawing |
| `max_width` | `440px` | |
| `images` | built in | a folder with your own `washer.svg`, `dryer.svg` and `laundry-drum.webp` |
| `entities` | found automatically | overrides if something isn't found, e.g. `phase: sensor.my_washer_wash_cycle_status` |

Keys for `entities`: `phase remaining program temp spin fill finish starts estimate error cycles remote start pause stop select`.

![Black finish](images/black.png)

## Languages

The card speaks English, Italian, French, Spanish, German, Dutch, Polish and Portuguese. It follows the language in
your Home Assistant profile, so there's nothing to set. To pick one for a single card, add `language:`:

```yaml
type: custom:candy-appliance-card
entity: sensor.washing_machine
language: it
```

Any other language shows English. Times follow the language too (24-hour for most of Europe).

- The card translates the status, wash phase and dryness itself, because the integration reports them in English.
- Programme names come from your machine, in the language you chose when you set up the integration.
- The translations aren't checked by native speakers yet. If something reads oddly, or you'd like your language added,
  please [open an issue](../../issues/new/choose) or send a pull request. All the text is in the `I18N` table near the top of the file.

## Troubleshooting

- **No Start/Pause/Stop buttons:** switch Remote Control on at the machine, and check the integration is set to
  Full Control (the buttons don't exist in Read-Only mode).
- **Something shows "—":** open Developer Tools → States, search for your machine, and set that entity under `entities:`.
  Then please open an issue with the entity list so the card can find it next time.
- **Dryer programme shows a number:** that's what the integration reports for dryers.

## Support and requests

I build and look after this card in my spare time.

- If you find a bug, [open an issue](../../issues/new/choose) and fill in the form. A screenshot and the entity list help a lot.
- For another brand or integration, pull requests are very welcome. I can only test machines I own, so I can't promise to add new ones myself. Use the "Support for another machine" form so all the details are in one place.
- If you like the card, a star on GitHub helps other people find it, and you can [buy me a coffee](https://buymeacoffee.com/bobgreggr). There are more free Home Assistant cards and guides at [mymediabuild.uk](https://mymediabuild.uk).

## Thanks

[bigmoby/home-assistant-candy](https://github.com/bigmoby/home-assistant-candy) does all the talking to the machine.
Card by [My Media Build](https://mymediabuild.uk). If it's useful, you can
[buy me a coffee](https://buymeacoffee.com/bobgreggr).

## Licence

GPL-3.0-or-later, see [LICENSE](LICENSE). Copyright (C) 2026 My Media Build. Up to and including v0.2.0 it was released under the MIT licence. Not affiliated with or endorsed by Candy, Haier or Hoover.
