# STM32 head unit interface

Firmware for an STM32F411CE "Black Pill" board that connects a Yaesu FT-9700 head unit to a computer over USB.
The board shows up as a USB serial port and passes bytes straight through to the head unit's serial link and back.
No drivers needed.

![FT-9700 head unit and microphone wired to a Black Pill board, connected over USB to a computer](docs/hardware.svg)

The computer side is [radio-display](https://github.com/cureton/radio-display), which includes this repository as a submodule:
its `display-test` program writes display frames to the head unit and decodes the key, knob and PTT frames the head unit sends back.
The microphone plugs into the head unit as usual, so its PTT and keypad arrive in the head unit's frames.

- **USB:** CDC-ACM serial port, `1209:0001` "FT7900 Radio head adapter" (`/dev/ttyACM0` on Linux); the serial number is the chip's unique ID, so udev rules can tell boards apart
- **Head unit link:** USART2, 19200 baud, 8 data bits, no parity, 1 stop bit
- **Built with:** [libopencm3](https://github.com/libopencm3/libopencm3), no vendor HAL

## How it works

```
             USB CDC OUT ─► ring buffer ─► USART2 TX (PA2) ─► head unit RX
computer ◄─► 
             USB CDC IN  ◄─ ring buffer ◄─ USART2 RX (PA3) ◄─ head unit TX
```

- Data from the host is read from the USB OUT endpoint into a 256-byte ring buffer, and the USART2 transmit interrupt drains it to the head unit.
  If the buffer has no room for a full 64-byte packet, the firmware leaves the packet unread, so USB NAKs and the host waits instead of losing data.
- Bytes from the head unit are received by the USART2 interrupt into a second ring buffer, which is sent to the host on the USB IN endpoint.
- The serial settings the host asks for are ignored: the head unit link always runs at 19200 8N1, whatever baud rate the host program sets.

## Hardware

| Board pin | Connects to | Purpose |
|---|---|---|
| **PA2** | Head unit RX | USART2 TX: display frames to the head unit |
| **PA3** | Head unit TX | USART2 RX: key, knob and PTT frames from the head unit (internal pull-up) |
| **GND** | Head unit ground | Common ground |
| PA11 / PA12 | USB D− / D+ | USB full-speed (the board's USB socket) |
| PA0 | KEY button | Input with pull-up; the LED lights while it is held low |
| PC13 | On-board LED (active low) | Follows PA0 |
| SWDIO / SWCLK / GND | ST-Link | Flashing and debugging |

Check that the head unit's serial levels suit the STM32 before connecting them; the board runs at 3.3 V.
The head unit also needs its own power supply.

The code assumes a **25 MHz HSE crystal**, as on the common Black Pill STM32F411CE boards.

To use USART1 on PB6 (TX) / PB7 (RX) instead, uncomment `#define USE_USART1` in `src/main.c`.

## Building

Requirements: `arm-none-eabi-gcc` with newlib, `make`, and `openocd` for flashing.
On Debian/Ubuntu:

```sh
sudo apt install gcc-arm-none-eabi libnewlib-arm-none-eabi make openocd gdb-multiarch
```

```sh
git clone --recurse-submodules https://github.com/cureton/stm32-head-unit-interface.git
cd stm32-head-unit-interface
make -C libopencm3 TARGETS=stm32/f4      # once
make -C src                              # builds src/usb_cdc.elf / .bin
```

## Flashing

With an ST-Link connected to the SWD pins:

```sh
cd src
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
        -c "program usb_cdc.elf verify reset exit"
```

The board should then show up as **"FT7900 Radio head adapter"** (USB ID `1209:0001`).

## Testing

With the head unit connected, run radio-display's test program, which cycles through the display segments and prints key, knob and PTT changes:

```sh
cd radio-display/display-test
make                 # needs libconfig++-dev
./display_test       # uses the port in config.cfg, /dev/ttyACM0 by default
```

On Linux the serial port belongs to the `dialout` group, so add yourself to it if you get "Permission denied".

The ring buffer has host-side tests:

```sh
make -C src/t test
```

## Source layout

| File | Contents |
|---|---|
| `src/main.c` | Clocks, GPIO, ring buffers, main loop |
| `src/usb_core.c` | USB device setup and polling |
| `src/usb_cdc.c` | CDC-ACM class requests and bulk endpoints |
| `src/usb_descriptors.c` | Device, configuration and string descriptors |
| `src/usart.c` | Interrupt-driven USART driver |
| `src/ringbuf.c` | Ring buffer with a write-notify callback that starts transmission |
| `src/t/` | Ring buffer tests (run on the host) |

## License

No license has been chosen for this repository yet.
