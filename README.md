# WJ-A925-Reverse-Engineering

Reverse engineering and firmware modification guide for the WJ-A925 karaoke speaker (JieLi BR25).

## Results

This project fixes the behavior of an inexpensive karaoke speaker that started with excessively loud audio and unwanted microphone effects. The following modifications were successfully tested on the owner's hardware in December 2026:

- Lower initial music volume: 20 → 8.
- Lower system announcements and startup sounds: original levels 10/18 → 2.
- Clean microphone sound by default, without echo or reverb.
- A simplified voice-effects cycle: **clean → deep → high → clean**. The unwanted presets and echo-only controls are skipped.

The original Bluetooth functionality, microphone receiver, and device identity are retained by the design. The original effect resources do not need to be removed from flash. This is a modification of the existing firmware, not a replacement firmware or a new mainboard.

**Scope:** one tested hardware and firmware revision. The model name alone is not enough to establish compatibility. This repository contains independently written technical documentation and a diagnostic sketch, not the manufacturer's firmware, disassembly listings, machine-code excerpts, precomputed replacement instructions, a patching utility, or a device-specific chip key. Use your own lawfully acquired speaker's backup and respect applicable law and licensing terms. The documented addresses and functional findings are not a ready-made firmware patch.

## 1. Identify the hardware

| Item | Tested unit |
| --- | --- |
| Product | WJ-A925 |
| PCB | HS-WJ-A826_V3.0 |
| Main SoC marking | JieLi AF24C104735-65E4 |
| Confirmed bootloader family | BR25 (AC636N/AC696N/AC608N) |
| Likely exact SoC | AC6965E, not independently confirmed |
| Flash | SPI NOR on SPI0, ID `0xcd7013`, 512 KiB |
| Service connector used | USB-A (normally a USB flash-drive host) |
| Successful USB enumeration | BR25 UBOOT1.00, VID:PID `4C4A:2542` |

No usable normal USB device was found through the USB-C charging connector. Bluetooth offered audio/control profiles but no usable firmware-management interface in our tests. Neither was required for the successful service-mode entry.

## 2. Tools and materials

- Arduino Pro Mini, ATmega328P, **3.3 V / 8 MHz**.
- FT232RL USB-to-UART adapter configured for 3.3 V logic, for programming and serial communication with the Arduino.
- Two 680 Ω resistors, two 3.3 kΩ resistors, breadboard and jumper wires.
- Two USB-A male plugs/breakouts with accessible signals; a two-pole, two-position, preferably break-before-make switch (DPDT).
- Multimeter to verify continuity, polarity, and voltages.
- Windows PC, Python 3 (3.12 used), Arduino IDE.
- [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) by kagaimiq.
- [jl-misctools](https://github.com/kagaimiq/jl-misctools) by kagaimiq.
- [pi32v2-isa](https://github.com/jvitkauskas/pi32v2-isa) for instruction decoding and assembly.

**Hardware precautions:** work with the speaker switched off while assembling the harness. Treat its Li-ion battery and the USB port's 5 V supply with care. Do not connect PC or Arduino power to the speaker's USB VBUS. Do not use 5 V GPIO signals, and never connect Arduino and PC data drivers at the same time. Verify the pin mapping and absence of shorts before plugging in the equipment. Do not infer signal names from the colors of homemade cables.

## 3. USB_KEY adapter wiring

The FT232RL powers and communicates with the Arduino; it is **not** connected directly to the speaker. Connect FT232RL TXD to Pro Mini RXI, RXD to TXO, ground to ground, and verified 3.3 V supply to VCC (not RAW). Use a manual reset when uploading if your UART adapter does not provide suitable auto-reset wiring.

The service harness switches the speaker's two USB data signals between the Arduino and the PC. Ground is common. Both USB VBUS contacts remain isolated.

```text
                           DPDT (two independent poles)
Arduino D8 -- 680R ------o A1
                          o COM1 ---------------- speaker USB D-
PC USB D- ---------------o B1

Arduino D9 -- 680R ------o A2
                          o COM2 ---------------- speaker USB D+
PC USB D+ ---------------o B2

Arduino D10 -- 3k3 -- D8     (pull-up on Arduino side of 680R)
Arduino D11 -- 3k3 -- D9     (pull-up on Arduino side of 680R)

Arduino GND = PC USB GND = speaker USB GND
PC USB VBUS: NOT CONNECTED
Speaker USB VBUS: NOT CONNECTED
```

| USB 2.0 Type-A contact | Signal | Connection |
| --- | --- | --- |
| 1 | VBUS (5 V) | Isolate |
| 2 | D− | DATA; D8 through 680 Ω in position A |
| 3 | D+ | CLK; D9 through 680 Ω in position A |
| 4 | GND | Common ground |

Use a connector pinout appropriate to the exact orientation of your plug. Verify continuity at the switch and both ends of the harness. With power disconnected, make sure VBUS is not connected to either data signal, ground, or the other VBUS. When selecting the PC position, the Arduino branches must be disconnected. Keep the USB data wires short and close together.

## 4. Arduino and service-mode entry

The BR25 boot ROM recognizes a 16-bit USB_KEY sequence: `0x16EF`, most significant bit first. D+ is the clock; D− is data. Each bit is sent with the data set first, clock low for about 10 µs and high for about 10 µs. After the frame, both data drivers are released, while the external pull-ups are active briefly to observe acknowledgement.

An ACK candidate is both lines going low for approximately a millisecond or two. A permanently low line pair is **not** proof of an ACK. Internal AVR pull-ups alone are inadequate for reliable detection with USB pull-downs present.

The actual diagnostic sketch is included at the end of this guide. It sends only the boot-mode signal; it cannot write flash. Select **Arduino Pro or Pro Mini → ATmega328P (3.3 V, 8 MHz)**. Open Serial Monitor at 38400 baud, New Line.

1. With the target disconnected, run `vcc` and `selftest`. Check the actual supply with a multimeter; the AVR's VCC estimate is approximate. No target should give H/H and no LOW. A deliberately grounded target-side data pair, **only through the two installed 680 Ω resistors and with no PC or speaker connected**, should give L/L and sustained LOW. Remove the test jumpers.
2. Connect the verified service harness and set the switch to Arduino.
3. Start with the speaker off. Send `go`, then press and hold the speaker's POWER button.
4. When `[ACK?]` appears, switch the data signals promptly to PC while continuing to hold POWER. Arduino releases D8–D11 to high impedance after stopping.
5. The successful result on our speaker required **holding POWER throughout the whole service session**, including every read and write operation. Releasing it caused the USB device to disappear.
6. Confirm enumeration as `BR25 UBOOT1.00`. An unknown USB device, descriptor error, or sustained LOW alone is not success. If necessary, stop, disconnect, recheck and repeat the entry sequence. The apparent ACK-to-PC timing is sensitive; there is no guarantee of an indefinitely open connection window.

PowerShell detection:

```powershell
Get-PnpDevice -PresentOnly |
  Where-Object { $_.InstanceId -match 'VID_4C4A|VEN_BR25' } |
  Format-List Status,FriendlyName,InstanceId
```

The boot ROM appears as a USB mass-storage device (drive D: in our session). **Cancel any Windows request to format, initialize, repair, or scan the drive.** It is a service protocol, not an ordinary filesystem. Identify the correct drive letter each time.

## 5. Read and verify the original firmware

Download jl-uboot-tool from its upstream repository and open PowerShell in its folder. Install its requirements:

```powershell
python -m pip install -r requirements.txt
```

The examples below use D:. Substitute the actual UBOOT drive letter, not the letter of another disk. Use an elevated terminal if Windows denies raw-device access.

Read a full backup (keep POWER held):

```powershell
python jluboottool.py --device '\\.\D:' --chip BR25 'read 0 0x80000 backup_A.bin'
python jluboottool.py --device '\\.\D:' --chip BR25 'read 0 0x80000 backup_B.bin'
Get-Item backup_A.bin,backup_B.bin | Format-Table Name,Length
Get-FileHash backup_A.bin,backup_B.bin -Algorithm SHA256
```

Both files must be exactly 524288 bytes, and their SHA-256 hashes must match. If the device disconnects between commands, enter service mode again before proceeding.

The loader's quick-info output identifies BR25, the flash ID, and the chip-specific cipher key. Record your own key privately. Note that the public USB_KEY handshake constant (0x16EF) is entirely different from the individual chip's flash cipher key. The loader is uploaded into RAM; the read commands do not change flash.

Keep multiple offline copies of the original backup. Never run `erasechip`, `burnchipkey`, or any unrelated command. Do not proceed to modification until a complete reliable backup exists.

For another flash density, determine the correct size from the actual flash ID and datasheet; do not assume 512 KiB.

## 6. Extract and identify the application

Download jl-misctools and install its Python dependencies as required. The unpacker uses PyYAML and crcmod; these were already installed with jl-uboot-tool in our setup. From the jl-misctools folder, with the original dump available as backup_A.bin:

```powershell
python firmware/fwunpack_newfw.py --dirname unpacked backup_A.bin
Get-FileHash unpacked/files/app.bin -Algorithm SHA256
```

The output includes `decrypted.bin`, `files/app.bin`, configuration files and tone resources. The unpacker obtains the flash cipher key from the firmware configuration; verify it agrees with the key reported by your own device.

For the tested stock application:

- `app.bin` size: `0x60E22` (396834 bytes).
- SHA-256 of **extracted stock app.bin**, not the complete raw flash:
  `2ee7ca87eeb91dceb33105561ab163a9ad9a6f9e414caaad591b0cb6e8f9662a`.
- Its location in the decrypted full image is `0x2100`. Thus an application offset X corresponds to decrypted flash offset X + 0x2100.
- Parent JLFS header at `0x2000`, application header at `0x2020`.

If these details differ, **stop**. The offsets below are research observations, not universal patch locations, and must not be used on a different application without a new reverse-engineering analysis. The full raw flash contains device-specific and mutable data; comparing the extracted application is more useful than expecting identical full-dump hashes across units.

We compared application code with available JieLi SDK examples and decoded its Pi32v2 instructions using pi32v2-isa. The initial volume settings and microphone modes are implemented in application code. Changing stored volume values alone did not prevent the original startup behavior; and lowering the music volume alone did not lower the power-on announcement.

## 7. Lower music and system announcement volume

All addresses in sections 7–9 are hexadecimal offsets in the decrypted app.bin, not raw encrypted flash addresses. These research notes identify functional behavior and locations; they deliberately omit original instruction bytes and precomputed machine-code replacements. Independently disassemble and inspect your own lawfully acquired firmware before making an edit. Do not copy offsets blindly to another firmware version.

| App offset | Observed function and intended change |
| --- | --- |
| 0x3C1B8 | Initial music level: 20 → 8 |
| 0x3C1BC | Initial tone level: 10 → 2 |
| 0x3C4DE | Alternate tone level: 18 → 2 |
| 0x3C4E4 | Default tone level: 10 → 2 |
| 0x3C60C | Fixed tone-volume getter |
| 0x3F40E | Tone-volume handling in volume-up path |
| 0x3F478 | Tone-volume handling in volume-down path |

These are firmware volume steps, not percentages or dB. The two volume controls are independent. Changing the system-announcement paths was necessary to quiet the startup message.

## 8. Clean microphone sound on startup (keep original effects)

The original initialization routes a fresh microphone start through event 291 into the echo-enabled mode. The successful modification preserves the original echo defaults for optional manual use, bypasses pitch processing initially, and executes the existing clean-mode operations (zero echo delay and decay). The manual echo-on event uses the alternative restart event 197.

| App offset | Research finding / intended behavior |
| --- | --- |
| 0x34F2A–0x34F58 (end exclusive) | Preserve delay/decay, bypass pitch, choose existing clean path on startup |
| 0x3F8D8 | Event 197 joins common initialization with cleared mode flags |
| 0x3FB46 | Event 291 initializes clean flags |
| 0x3FBC2 | Route manual echo-on restart to event 197 |

An implementation must preserve instruction boundaries, application size and control-flow correctness. Use disassembly to confirm the function and branch destinations. Do not write to flash until the resulting image has been independently validated.

The intermediate configuration was confirmed on the speaker: quieter startup and clean default voice.

## 9. Optional: keep only three voice modes

This is an additional modification of the intermediate configuration from sections 7–8.

The mode selector now advances clean (1) → deep (2) → high (3) → clean (1). Deep voice keeps the existing pitch value 130; high voice uses pitch 70, neutral formant 100, and the same pitch algorithm as deep voice. These are DSP parameters, not measured frequencies. All three modes keep echo disabled. Startup resets the mode index to clean. Dedicated echo-only events and the echo-delay volume selector are disabled; the microphone/accompaniment volume selector remains available.

| App offset | Research finding / intended behavior |
| --- | --- |
| 0x3F9AA | Three-mode cycle |
| 0x34E70 | Clean: delay and decay zero, pitch bypass |
| 0x34F4A | Reset selected voice to clean during startup |
| 0x34E8E | Deep: echo delay zero |
| 0x34E9E | Deep: echo decay zero |
| 0x34ECA | High: formant 100 |
| 0x34ECE | High: use pure pitch-shift algorithm |
| 0x34ED0 | High: pitch 70 |
| 0x3F8D2 | Alternate restart also uses clean flags |
| 0x3FA6C | Skip echo-delay volume adjustment |
| 0x3F7F2 | Ignore echo delay up (event 284) |
| 0x3F7F4 | Ignore echo delay down (event 285) |
| 0x3F80A | Ignore echo toggle (event 296) |

The last three addresses are jump-table entries, not instructions. The table base is 0x3F7CC, with 16-bit little-endian halfword-relative offsets. Those echo-only events can be directed to the normal return at 0x3FCCE.

The three voice modes were subsequently confirmed to work on the owner's speaker. Not every possible input, call state, or hardware revision has been tested. The information above is a description of the observed implementation and tested behavior, not a byte-for-byte patch.

## 10. Rebuild the encrypted flash image correctly

**Do not write app.bin directly to flash.** The application is stored inside an encrypted JLFS structure with nested checksums. The following documents the manual reconstruction procedure using the public jl-misctools functions, not a downloadable patcher.

1. Start with a current complete raw backup and its corresponding decrypted image. Preserve both unchanged.
2. Copy your modified app.bin into the decrypted image at 0x2100; keep its size unchanged.
3. Recalculate CRCs from the inside outward. In these two 32-byte JLFS headers, the stored header CRC is a little-endian uint16 at header + 0, and data CRC is a little-endian uint16 at header + 2. Use `jltech.crc.jl_crc16`. **Before modifying anything, reproduce all four original CRCs against the unmodified decrypted image as a sanity check.**
4. Update the child data CRC over 0x2100 through 0x2100 + 0x60E22 (end exclusive), then the child header CRC over 0x2022 through 0x2040.
5. Update the parent data CRC over 0x2020 through 0x62F22 (end exclusive), then the parent header CRC over 0x2002 through 0x2020.
6. Compare the old and new decrypted images and list every changed byte. Only the application edits and these header CRC fields should differ.
7. For every affected aligned 32-byte block at absolute flash offset B, use `jltech.cipher.jl_sfc_cipher(buffer, B, 32, 0x2000, your_chip_key)`. This function uses a position-dependent XOR transform. Start with a copy of the original raw image, decrypt that block, verify it matches the original decrypted block, replace the block with its modified plaintext, and apply the same function again to encrypt it. Copy the encrypted block back into the candidate raw image. Leave all other blocks untouched.
8. Confirm the result is 0x80000 bytes and that the changed raw byte positions are identical to the changed plaintext byte positions. Unpack the candidate with the same unpacker; require valid checksums and verify that the extracted application exactly matches your independently validated intended modification.
9. Preserve every byte from 0x6D000 to the end of flash, and all other unrelated regions, including device configuration, Bluetooth identity, VM records, and original resources.

The outer data CRC is calculated over a length of `0x60F22 - 0x20` starting at 0x2020. All mentioned ranges are specific to this firmware layout. For another layout, derive headers, lengths and encryption base again.

## 11. Program only changed sectors, then verify

Writing is optional and carries a real risk of bricking the speaker. Read-only exploration through section 6 is independent of this step.

On this unit, the erase sector size is 4096 bytes. Do not write unaligned partial sectors: jl-uboot-tool's write command erases the addressed region first and does not preserve unrelated data inside an erased sector. Extract a complete 4096-byte sector from your verified candidate image at each affected 4 KiB-aligned address. Keep the corresponding original sectors. Before any write, take a fresh full backup of the current flash and check it still matches the expected application.

| Modification | Expected changed sector starts, in write order |
| --- | --- |
| Stock → lower volume + clean default (sections 7–8) | 0x37000, 0x3E000, 0x41000, 0x02000 |
| Clean default → three modes (section 9) | 0x36000, 0x37000, 0x41000, 0x02000 |

Always calculate the sector list from your actual images and reject unexpected changes. The header/CRC sector at 0x02000 is written last. This does not make the process power-failure-safe.

For illustration, after generating and checking a complete 4096-byte replacement sector for 0x37000, the commands are:

```powershell
python jluboottool.py --device '\\.\D:' --chip BR25 'write 0x37000 sector_37000.bin' 'read 0x37000 0x1000 verify_37000.bin'
Get-FileHash sector_37000.bin,verify_37000.bin -Algorithm SHA256
```

The hashes must match before continuing. Use the actual sector address and corresponding file for each step. The example is not an invitation to erase a sector without a valid replacement file and backup.

**Keep POWER held and the service connection stable throughout.** If the connection fails, stop and inspect the situation rather than repeatedly writing blindly. After the final sector, read all 512 KiB again and compare the SHA-256 to your complete intended candidate image. Only then release POWER, disconnect the harness, and test normal operation at a safe listening level.

To roll back, re-enter UBOOT, carefully compare the current flash with the desired known-good backup, restore only the modified complete sectors from your own backup, header sector last, and verify. Never replace the device identity with another unit's firmware. Recovery is not guaranteed after hardware failure or a chip-key change.

## 12. Troubleshooting and lessons learned

- USB-C enumeration and Bluetooth scanning were dead ends on this unit.
- A 5 V reading on an alleged data wire was a harness mapping issue to investigate, not a valid data-line signal. Verify pinouts and voltages before connecting Arduino.
- The initial Arduino self-tests detected pull-down states but did not prove the actual boot ROM acknowledged. Measuring the duration and checking for successful enumeration were essential.
- Windows sometimes reported a device-descriptor failure. A successful USB connection was confirmed only when BR25 UBOOT1.00 and its storage endpoint appeared.
- Holding POWER was essential for keeping the service device available on our hardware.
- Music volume and system announcements use different firmware settings.
- Configuration-only or VM-only edits were insufficient for the desired persistent startup behavior. The final result required small, verified application-code changes.

## 13. Credits and further reading

- [JieLi AC690X Familiarization, issue #12](https://github.com/christian-kramer/JieLi-AC690X-Familiarization/issues/12) — community USB_KEY/ACK experiments.
- [jl-uboot-tool: entering UBOOT](https://github.com/kagaimiq/jl-uboot-tool/blob/main/docs/how-to-enter-uboot.md) — boot-mode background. Our working clock/data mapping is explicitly stated above.
- [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) — flash reading and writing.
- [jl-misctools](https://github.com/kagaimiq/jl-misctools) — JLFS, firmware extraction, CRC and scrambling functions.
- [pi32v2-isa](https://github.com/jvitkauskas/pi32v2-isa) — open instruction reference and disassembler.

This is an independent, unofficial repair and customization project, not affiliated with the manufacturer. The hardware experiments and application changes described here concern the owner's speaker. Other units and firmware revisions are not guaranteed compatible.

## Appendix: Arduino USB_KEY diagnostic sketch

This is the actual v3 diagnostic sketch used during the service-entry experiments. Its serial messages are in Czech: `[ACK?] Prepni na PC!` means switch to PC; `[STOP] Nepotvrzeny LOW` means unconfirmed LOW; `zadny LOW` means no LOW. The detector accepts a remaining LOW interval of 700–2500 µs (upper bound excluded) after the initial observation; this is a heuristic, not a boot-ROM guarantee.

<details>
<summary>Show Arduino sketch (copy into jl_usbkey_br25_v3.ino)</summary>

```cpp
// WJ-A925 / JieLi BR25 USB_KEY - diagnosticka verze 3
// Arduino Pro Mini ATmega328P, 3.3 V / 8 MHz
// D8 -> 680R -> USB D- (DATA), D9 -> 680R -> USB D+ (CLK)
// D10 -> 3k3 -> D8, D11 -> 3k3 -> D9 (pred 680R).
// USB VBUS NEPRIPOJOVAT. PC a Arduino nesmi ridit USB linky soucasne.
// Pouze USB_KEY, zadny zapis ani mazani flash.
#include <Arduino.h>
#include <avr/interrupt.h>
#include <string.h>

#if !defined(__AVR_ATmega328P__) || F_CPU != 8000000UL
#error "Zvol Arduino Pro or Pro Mini / ATmega328P (3.3V, 8 MHz)"
#endif

const uint8_t DATA = _BV(PB0); // D8
const uint8_t CLK  = _BV(PB1); // D9
const uint8_t PU   = _BV(PB2) | _BV(PB3); // D10/D11
const uint8_t LINE = DATA | CLK;
const uint8_t ALL  = LINE | PU;
const uint16_t KEY = 0x16EF;
const unsigned long TIMEOUT_MS = 20000UL;

bool running = false;
bool lastAck = false;
bool probeMode = false;
unsigned long lowUs = 0, rejected = 0, lastShortUs = 0;
const uint8_t NO_LOW = 0, SHORT_LOW = 1, ACK_WINDOW = 2, STUCK_LOW = 3;
const unsigned long ACK_MIN_US = 700, ACK_MAX_US = 2500;
unsigned long started = 0, frames = 0, frameUs = 0;
char command[24];
uint8_t commandLen = 0;

void releaseAll() {
  DDRB &= ~ALL;   // vstupy jako prvni
  PORTB &= ~ALL;  // vypnout vnitrni pull-upy
}

void enablePullups() {
  PORTB |= PU;
  DDRB |= PU;
}

// Vnitrni reference 1.1 V: pouze orientacni mereni napajeni.
unsigned long readVcc() {
  uint8_t saved = ADMUX;
  ADMUX = _BV(REFS0) | _BV(MUX3) | _BV(MUX2) | _BV(MUX1);
  ADCSRA |= _BV(ADEN);
  delay(3);
  ADCSRA |= _BV(ADSC);
  while (ADCSRA & _BV(ADSC)) {}
  uint16_t n = ADC;
  ADMUX = saved;
  return n ? 1125300UL / n : 0UL;
}

bool voltageOK() {
  unsigned long mv = readVcc();
  Serial.print(F("[vcc] ~"));
  Serial.print(mv);
  Serial.println(F(" mV"));
  if (mv < 3000 || mv > 3600) {
    Serial.println(F("[STOP] Vyzadovano napajeni 3.3 V. Zkontroluj multimetrem."));
    releaseAll();
    return false;
  }
  return true;
}

uint8_t sendFrame() {
  uint8_t saved = SREG;
  cli();
  enablePullups();
  PORTB &= ~LINE;
  DDRB |= LINE;
  unsigned long t0 = micros();

  for (int8_t bit = 15; bit >= 0; --bit) {
    if (KEY & (1U << bit)) PORTB |= DATA;
    else                   PORTB &= ~DATA;
    PORTB &= ~CLK;
    delayMicroseconds(10);
    PORTB |= CLK;
    delayMicroseconds(10);
  }

  // Uvolnit DATA a CLK, ale ponechat vnejsi pull-upy behem ACK.
  DDRB &= ~LINE;
  PORTB &= ~LINE;
  frameUs = micros() - t0;
  // Po ramci znovu povolit preruseni, aby micros() fungovalo
  // i pri sledovani delsim nez jeden pretek Timer0.
  SREG = saved;
  delayMicroseconds(100);
  lowUs = 0;
  if ((PINB & LINE) != 0) {
    releaseAll();
    return NO_LOW;
  }

  // Merime zbyvajici dobu soucasneho LOW po prvnim vzorku.
  // Vnejsi pull-upy zustavaji po celou dobu zapnute.
  unsigned long lowStart = micros();
  while ((PINB & LINE) == 0 && micros() - lowStart < ACK_MAX_US) {}
  lowUs = micros() - lowStart;
  bool stillLow = (PINB & LINE) == 0;
  releaseAll();

  if (stillLow || lowUs >= ACK_MAX_US) return STUCK_LOW;
  if (lowUs < ACK_MIN_US) return SHORT_LOW;
  return ACK_WINDOW;
}

void showHelp() {
  Serial.println(F("Prikazy: help | state | vcc | selftest | probe | go | stop (x)"));
}

void showState() {
  Serial.print(F("[state] "));
  Serial.println(running ? F("USB_KEY cyklus") : F("D8-D11 Hi-Z"));
  Serial.print(F("[state] ramcu: "));
  Serial.print(frames);
  Serial.print(F(", posledni ACK: "));
  Serial.println(lastAck ? F("ANO") : F("NE"));
}

void stopRun() {
  running = false;
  releaseAll();
  Serial.println(F("[STOP] D8-D11 Hi-Z"));
}

void reportLow(uint8_t kind) {
  Serial.print(F("[LOW] zbyvajici doba obou LOW: "));
  Serial.print(lowUs);
  Serial.println(F(" us"));
  Serial.print(F("[LOW] typ: "));
  switch (kind) {
    case SHORT_LOW: Serial.println(F("kratky impuls")); break;
    case ACK_WINDOW: Serial.println(F("kandidat casovani ACK")); break;
    case STUCK_LOW: Serial.println(F("trvale/dlouhe LOW (neni potvrzeny ACK)")); break;
    default: Serial.println(F("zadny LOW")); break;
  }
}

void doSelftest() {
  if (!voltageOK()) return;
  // Klidova kontrola vnejsich pull-upu. Bez cile ma byt H/H.
  enablePullups();
  delay(1);
  uint8_t idle = PINB & LINE;
  releaseAll();
  Serial.print(F("[selftest] D- / D+ v klidu: "));
  Serial.print((idle & DATA) ? 'H' : 'L');
  Serial.print('/');
  Serial.println((idle & CLK) ? 'H' : 'L');
  uint8_t kind = sendFrame();
  lastAck = kind == ACK_WINDOW;
  frames = 1;
  Serial.print(F("[selftest] delka ramce 16 bitu: "));
  Serial.print(frameUs);
  Serial.println(F(" us (cil cca 320-370 us)"));
  reportLow(kind);
  Serial.println(F("[selftest] Bez cile: H/H a zadny LOW. Se zkratem ZA 680R: L/L a trvale LOW."));
  Serial.println(F("[state] D8-D11 Hi-Z"));
}

void handleCommand() {
  if (!strcmp(command, "stop") || !strcmp(command, "x")) {
    stopRun();
    return;
  }
  if (running) {
    Serial.println(F("[BUSY] Nejprve stop."));
    return;
  }
  if (!strcmp(command, "help")) showHelp();
  else if (!strcmp(command, "state")) showState();
  else if (!strcmp(command, "vcc")) voltageOK();
  else if (!strcmp(command, "selftest")) doSelftest();
  else if (!strcmp(command, "go") || !strcmp(command, "probe")) {
    if (!voltageOK()) return;
    probeMode = !strcmp(command, "probe");
    Serial.println(probeMode ? F("[PROBE] Stop pri prvnim LOW; limit 20 s") :
                               F("[GO] USB_KEY 0x16EF; kratke LOW se ignoruje; limit 20 s"));
    Serial.flush();
    frames = 0;
    lastAck = false;
    rejected = 0;
    lastShortUs = 0;
    started = millis();
    running = true;
  } else {
    showHelp();
  }
}

void setup() {
  releaseAll();
  Serial.begin(38400);
  Serial.println(F("WJ-A925 BR25 USB_KEY v3 (Pro Mini 3V3/8MHz). Vsechny linky Hi-Z."));
  voltageOK();
  showHelp();
}

void loop() {
  while (Serial.available()) {
    char c = (char)Serial.read();
    if (running && c == 'x') {
      commandLen = 0;
      stopRun();
    } else if (c == '\r' || c == '\n') {
      if (commandLen) {
        command[commandLen] = '\0';
        commandLen = 0;
        handleCommand();
      }
    } else if (commandLen < sizeof(command) - 1) {
      command[commandLen++] = c;
    } else {
      commandLen = 0;
    }
  }

  if (!running) return;
  if (millis() - started >= TIMEOUT_MS) {
    Serial.println(F("[TIMEOUT] Bez kandidata ACK."));
    Serial.print(F("[LOW] Odmitnute kratke impulzy: "));
    Serial.println(rejected);
    Serial.print(F("[LOW] Posledni kratky: "));
    Serial.print(lastShortUs);
    Serial.println(F(" us"));
    stopRun();
    return;
  }
  ++frames;
  uint8_t kind = sendFrame();
  if (kind == NO_LOW) return;
  if (kind == SHORT_LOW && !probeMode) {
    ++rejected;
    lastShortUs = lowUs;
    return;
  }
  running = false;
  releaseAll();
  lastAck = kind == ACK_WINDOW;
  if (lastAck) Serial.println(F("[ACK?] Prepni na PC!"));
  else Serial.println(F("[STOP] Nepotvrzeny LOW."));
  reportLow(kind);
  Serial.print(F("[state] ramcu: "));
  Serial.println(frames);
  Serial.print(F("[LOW] Odmitnute kratke impulzy: "));
  Serial.println(rejected);
  Serial.println(F("[state] D8-D11 Hi-Z. ACK potvrdi az USB detekce v PC."));
}

```

</details>
