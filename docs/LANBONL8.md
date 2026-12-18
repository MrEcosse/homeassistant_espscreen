# Lanbon L8 wall switch, 320 × 240 (experimental)

The **Lanbon L8** is a mains-powered wall switch with a touch screen: EU 86 × 86 mm or US 120 × 74 mm, a
240 × 320 panel with an **ST7789V** driver over SPI, **FT6336U capacitive touch** over I2C, an **ESP32-WROVER-B** (a
classic ESP32) with 8 MB of flash and 8 MB of PSRAM, a dimmable backlight, an RGB mood light and, depending on the
model, relays or a dimmer. Many people already run openHASP or ESPHome on it. It has the CYD's resolution and close
to its glass, but capacitive touch and PSRAM, and it lives in a wall, standing up.

The board is **new**: its file is built from ESPHome's own panel preset (`mipi_spi` model `LANBON-L8`),
devices.esphome.io and openHASP's pin tables, and it has been tried on one three-relay L8-HS: the picture stands the
right way up with the right colours, touch works across the glass, the backlight dims, the mood light shows its three
colours, the relays switch from an Override YAML, and the lowest free internal memory with a layout was about 155 KB.
If you have one, [tell others how it went](https://tessera-maxgramser.on-forge.com/community/share?type=installation&board=lanbonl8).

## Install

> **Mains.** The L8 runs on 110-250 V. Disconnect the mains, or slide the screen off its back plate, before
> wiring anything to it. Never flash or test it live.

Choose **Lanbon · 2.8 inch** (L8) in **New screen**, and pick **standing up**: that is how the switch hangs. Follow
[Easy setup](EASY_SETUP.md) for its name, Wi-Fi references and keys, then download the firmware and flash it once over
serial. The L8 has no USB: its plate-to-base header carries **RX, TX, IO0, GND and 5 V** (or 3.3 V, not both). Thin
solid-core wire (from an Ethernet cable) in the header works without soldering. There is no reset pin: hold IO0 to
GND and power the board up to enter the bootloader, erase the flash, power it again and flash the factory image. Use
a USB-to-serial adapter that can supply enough current. After that, updates go over Wi-Fi.

The remote package is `packages/lanbonl8.yaml`; the checkout entry is `checkout/lanbonl8.yaml`. Both combine
`packages/core.yaml` with `packages/boards/lanbonl8.yaml`.

## Layout and capabilities

- Standing up (how it hangs): 240 × 320, one column of four cards, each about 39 × 10 mm, as the CYD standing up.
  Two columns are on offer ("Two columns" below). Lying down: 320 × 240, two columns of three, the CYD's grid.
- The compact look at 145 dpi (400 diagonal pixels over the 70 mm visible diagonal), close to the CYD's density.
- Capacitive touch: no calibration wizard. Pages change with a swipe inward from the left or right edge.
- The backlight is a PWM pin (GPIO5): dimming, standby, night and an alert's flashes.
- The mood light is the **LED** light in Home Assistant.
- **No standby key:** GPIO0, the BOOT pin, is the touch panel's I2C clock.
- 8 MB of flash: no 4 MB flash budget, so the bedside clock draws its own digits.
- PSRAM is on (a classic ESP32 maps 4 MB of it, in quad mode), and with it pictures: covers on the media card, camera
  pictures and an alert's snapshot (features/camera.yaml). No second frame for a snapshot of the screen itself.

## Two columns

The glass holds two columns standing up (a screen may take up to 2 × 6), and the editor's **Grid** gives a screen two
columns of four without a build: cards of about 19 × 10 mm, wider than tall, which suits buttons, switches, scenes and
the like. It is not the board's starting grid because the layout audit (`tests/test_layout_audit.py`) finds a card
two cells wide too narrow there for the controls it draws: a climate card's arrows, a number's or humidifier's slider
and a dual-setpoint thermostat's halves run into each other or under the 7 mm touch floor at 38 mm wide. Give those a
single cell, or let the firmware learn a narrower form for a wide card on small glass.

## Relays

The relays are not in the board file, because the L8 models use the same pins for different things:

| Model | GPIO12 | GPIO14 | GPIO27 |
| --- | --- | --- | --- |
| L8-HS (3 relays, up to 200 W a gang) | relay K3 | relay | relay |
| L8-HD (dimmer) | the dimmer's line (K3) | unused | unused |
| L8-HB (boiler, 16 A) | unused | unused | relay (K3) |

A relay on GPIO12 of a dimmer would drive the dimmer's line, so the board file names none: hardware a board only
sometimes has is a plugin made for that board ([PLUGINS.md](PLUGINS.md)), which is the way to offer them to everyone
later. Until then, a screen names its own in its **Override YAML**
([Hardware-specific YAML overrides](EASY_SETUP.md)). For the three-relay L8-HS:

```yaml
switch:
  - platform: gpio
    name: Relay 1
    pin: GPIO12
    restore_mode: ALWAYS_OFF
  - platform: gpio
    name: Relay 2
    pin: GPIO14
    restore_mode: ALWAYS_OFF
  - platform: gpio
    name: Relay 3
    pin: GPIO27
    restore_mode: ALWAYS_OFF
```

For the L8-HB, the GPIO27 entry alone. They appear in Home Assistant as switches of the screen, and a tile can switch
them like any other entity. `restore_mode: RESTORE_DEFAULT_OFF` brings a light back on after a power cut, if that is
what the room wants. Relay 1 is on GPIO12, a strapping pin, so ESPHome warns about it; openHASP and ESPHome have
driven it on this board for years.

## Mood light

Older units drive the mood light with three PWM lines (red GPIO26, green GPIO32, blue GPIO33), which is what the board
file does. Lanbon's own note says its colour is not even along the strip: that is the hardware. Newer units have a
WS2811 strip of 8 LEDs on GPIO26 instead; such a screen replaces the outputs in its Override YAML with an
`esp32_rmt_led_strip` light on GPIO26.

## Pins

| Part | Pins |
| --- | --- |
| Display SPI | CLK GPIO19, MOSI GPIO23, MISO GPIO25 |
| Display (ST7789V) | CS GPIO22, DC GPIO21, reset GPIO18 |
| Touch (FT6336U) | SDA GPIO4, SCL GPIO0; no interrupt or reset line |
| Backlight | GPIO5 (PWM) |
| Mood light | red GPIO26, green GPIO32, blue GPIO33 (or WS2811 on GPIO26) |
| Relays | GPIO12, GPIO14, GPIO27 (by model, above) |
| Energy pulses (some revisions) | HLW8012 CF on GPIO35; power only, no voltage or current |

## Still to check

- **Other models.** Only the three-relay L8-HS has been tried; the L8-HD (dimmer) and L8-HB (boiler) have the same
  screen, touch and mood light, and their relays are their own Override YAML.
- **Newer units with a WS2811 mood light** ("Mood light" above).
- **The SPI clock.** 40 MHz for now; ESPHome's preset runs the panel at 80 MHz.
- **Two columns standing up** on the wall ("Two columns" above).
- **Pictures** (covers, cameras): how quickly they come on a classic ESP32, whose PSRAM is slower than an ESP32-S3's.
