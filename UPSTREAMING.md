# Upstreaming notes: DualSense player LED brightness control

This document tracks the plan for eventually submitting the player LED
brightness patch in `hid-playstation.c` to the upstream Linux HID
subsystem (`linux-input@vger.kernel.org`).

## Status

- [x] Prototyped and built as an out-of-tree DKMS module.
- [x] Tested on real DualSense hardware (see "Manual test log" below).
- [ ] Not yet submitted upstream.
- [ ] Needs review from someone with a DualSense of a *different*
      hardware revision (see "Open questions" below).

## Maintainers / lists to Cc

From `MAINTAINERS`:

```
HID PLAYSTATION DRIVER
M:	Roderick Colenbrander <roderick.colenbrander@sony.com>
L:	linux-input@vger.kernel.org
S:	Supported
F:	drivers/hid/hid-playstation.c
```

Should be sent with `scripts/get_maintainer.sh` re-run against the final
patch to also pick up the generic HID list/maintainer and any relevant
`Reviewed-by`/`Tested-by` trailers gathered during review.

## Draft commit message

```
HID: playstation: Support DualSense player LED brightness control

The DualSense's 5 player indicator LEDs are currently only exposed as
plain on/off LED classdevs (max_brightness = 1). The controller
firmware, however, also supports a global brightness level -- High,
Medium, or Low -- for whichever player LEDs are currently lit, via a
byte in the output report that the driver already defines
(dualsense_output_report_common::led_brightness) but has never
populated.

Wire this up by:

 - Bumping max_brightness of each player LED classdev from 1 to 3.
 - Writing brightness 0 still turns that particular LED off, same as
   before.
 - Writing brightness 1-3 turns that LED on and additionally sets the
   shared brightness level for all currently lit player LEDs (1 =
   dimmest / Low, 3 = brightest / High), converting from the LED
   subsystem's "higher is brighter" convention to the firmware's
   "lower is brighter" encoding.
 - Setting DS_OUTPUT_VALID_FLAG2_LED_BRIGHTNESS_CONTROL_ENABLE
   whenever player LED state is sent, so the firmware applies the
   brightness byte.

Note the hardware only supports a single shared brightness level for
all lit player LEDs, not independent per-LED brightness. This patch
therefore has each of the 5 LED classdevs share one underlying
"brightness" value (ds->player_leds_brightness); whichever classdev
was written to most recently sets it for all of them. This mirrors
the existing on/off bitmask (player_leds_state) already being shared
hardware state exposed through 5 separate classdevs.

Tested on a DualSense controller (product ID 0x0ce6); brightness
levels are clearly visually distinguishable at all 3 steps.

Signed-off-by: <YOUR NAME> <YOUR EMAIL>
```

(Author name/email intentionally left as a placeholder -- fill in
before sending.)

## Design notes / rationale for reviewers

* The firmware protocol details (the `LightBrightness` enum with
  `Bright = 0`, `Mid = 1`, `Dim = 2`, gated by an `AllowLightBrightnessChange`
  bit in the second "valid flags" byte) come from the community
  reverse-engineering effort documented at the Game Controller
  Collective wiki's Sony DualSense data structures page. There is no
  official Sony documentation for this field.
* This is *not* a per-LED brightness control. All lit player LEDs
  share one brightness level. Mapping this onto 5 independent LED
  classdevs is an approximation -- it was chosen over alternatives
  like a custom sysfs attribute because:
  - It keeps the existing on/off semantics of each classdev unchanged
    for anyone not using brightness.
  - It requires no new uAPI beyond widening `max_brightness`, which
    LED subsystem consumers already know how to query and adapt to.
  - A custom attribute would need its own ABI documentation and
    wouldn't compose with existing LED trigger infrastructure at all,
    whereas this way brightness values above 0 at least remain
    meaningful.
  - The main downside: setting brightness on one player LED classdev
    silently changes the brightness of any other currently-lit player
    LEDs too. This should be called out explicitly in the commit
    message / cover letter so it doesn't look like an oversight in
    review.
* Alternative designs worth raising in the cover letter for
  maintainer feedback:
  1. Land as-is (shared brightness via 5 classdevs), clearly
     documented.
  2. Only expose brightness control on one "representative" classdev
     (e.g. player-3/center) and leave the other 4 as plain on/off.
     Less surprising, but asymmetric/confusing API.
  3. Add a separate, non-LED-class sysfs attribute under the hid
     device for the shared brightness. More correct semantically, but
     more upstream-review friction (new ABI) for a fairly minor
     feature.

  Current lean: option 1, since it needs no new uAPI and the
  LED_FUNCTION_PLAYER* classdevs already represent shared hardware
  state (the on/off bitmask) in the same fashion.

## Open questions to resolve before/during submission

* **Hardware revision differences in player LED wiring.** Testing on
  the available DualSense revealed that this particular unit has
  player LEDs 1 and 5 physically wired together, and 2 and 4 wired
  together (only the center LED, player 3, is independently
  addressable) -- i.e. only 3 physical LED zones despite 5 driver-side
  bits. This matches a known DualSense hardware revision change
  documented in community reverse-engineering notes (referred to there
  as "Generation 0x04"), where PlayerLight1+PlayerLight5 and
  PlayerLight2+PlayerLight4 are wired in pairs.

  This is pre-existing behavior of the on/off bitmask handling, not
  something introduced by this patch, but it means brightness
  behavior should ideally be verified on both an older ("Generation
  0x03", fully independent LEDs) and newer DualSense unit before
  submission, in case there's any per-revision quirk in how the
  brightness byte interacts with the paired LEDs. Would help to find
  a tester with an older hardware revision to confirm no regression
  there.
* **Bit position for `AllowLightBrightnessChange`.** The value used
  in this patch (`DS_OUTPUT_VALID_FLAG2_LED_BRIGHTNESS_CONTROL_ENABLE
  = BIT(0)`) is taken from the community wiki reverse-engineering
  notes and confirmed to work in manual testing (see log below), but
  it would be good to double check against other independent
  implementations (e.g. SDL2's DualSense backend, or other user-space
  tools) before submission, in case of any firmware-version-dependent
  differences.
* **DualSense Edge.** Not tested. Should behave identically since it
  shares `dualsense_create()`, but worth a mention/testing call-out in
  the cover letter.
* **`clamp_t()` on the value received in `brightness_set` looks
  redundant but isn't -- keep it, and consider a one-line comment.**
  Traced through `drivers/leds/led-core.c`: the LED core only clamps
  the value to `max_brightness` (via `led_set_brightness_nosleep()`)
  on the plain/no-blink sysfs write path. If a software blink trigger
  is active, or a `LED_SET_BRIGHTNESS`/`LED_BLINK_DISABLE` work-flag
  is already pending when `led_set_brightness()` runs, the *raw*
  unclamped value is stashed in `delayed_set_value` and later handed
  directly to the driver's `brightness_set` callback via
  `set_brightness_delayed_set_brightness()` -> `__led_set_brightness()`,
  bypassing the `min(value, max_brightness)` clamp entirely. So a
  trigger (or even a plain `echo 255 > brightness` racing with one)
  can hand this driver a brightness value above the classdev's
  `max_brightness = 3`. The existing `clamp_t(..., 1,
  DS_OUTPUT_PLAYER_LED_BRIGHTNESS_LOW + 1)` in
  `dualsense_player_led_set_brightness()` is what keeps that from
  producing an out-of-range firmware brightness byte -- it should
  stay, and it's worth adding a short comment above it (or a line in
  the commit message) explaining *why* it's needed despite
  `max_brightness` existing, so reviewers don't mistake it for dead
  defensive code and ask for it to be dropped.

## Manual test log

Hardware: DualSense controller (input65 in sysfs during testing),
appears to be the newer/paired-LED hardware revision.

1. Confirmed module loads and driver reports `max_brightness: 3` for
   `input65:white:player-{1..5}` (vs. stock driver's `1`), confirming
   the patched module is active.
2. Verified on/off + LED-position mapping by toggling each player LED
   individually:
   - `player-1` -> lights leftmost *and* rightmost LEDs together.
   - `player-2` -> lights 2nd-from-left *and* 2nd-from-right together.
   - `player-3` -> lights only the dead-center LED.
   - (`player-4`/`player-5` not individually re-verified, but expected
     to mirror `player-2`/`player-1` respectively given the pairing
     above.)

   This confirms the paired-LED hardware revision behavior described
   above; unrelated to the brightness patch itself.
3. Verified brightness levels on `player-3` (center LED, independently
   addressable):
   - `echo 1 > brightness` -> dim.
   - `echo 2 > brightness` -> visibly brighter than dim.
   - `echo 3 > brightness` -> full brightness.
   - `echo 0 > brightness` -> LED off.

   All 3 non-zero levels were clearly visually distinguishable from
   each other and from off.

## Submission checklist (once ready)

- [ ] Test on a second DualSense unit (different hardware revision if
      possible).
- [ ] Run `scripts/checkpatch.sh` against the final patch.
- [ ] Fill in real `Signed-off-by` line.
- [ ] Run `scripts/get_maintainer.sh` for the final Cc list.
- [ ] Write a short cover-letter-style note (if sending as a series)
      or fold the design rationale above into the commit message body
      if sending as a single patch, explicitly flagging the shared
      brightness design tradeoff for maintainer feedback.
- [ ] Send with `git send-email` to the address(es) from
      `get_maintainer.sh`, Cc `linux-input@vger.kernel.org`.
