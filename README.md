<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:D97706,50:92400E,100:1C0A02&amp;height=200&amp;section=header&amp;text=On-Demand%20Traffic%20Light&amp;fontSize=52&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=Six%20LEDs%2C%20one%20button%2C%20an%20ATmega32A%20and%20a%20crossing%20on%20request&amp;descSize=19&amp;descAlignY=61" width="100%" alt="On-Demand Traffic Light Control"/>

<a href="https://github.com/Mahmoud976/On-demand-Traffic-light-control">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1100&amp;color=D97706&amp;center=true&amp;vCenter=true&amp;width=920&amp;height=40&amp;lines=Register+addresses+typed+out+by+hand%2C+no+avr%2Fio.h;A+button+on+INT0+asks+for+a+pedestrian+crossing;Timing+comes+from+Timer0+overflow+counts" alt="Typing animation"/>
</a>

<br/>

![C](https://img.shields.io/badge/C-bare%20metal-B45309?style=for-the-badge&logo=c&logoColor=white)
![AVR](https://img.shields.io/badge/ATmega32A-AVR%208--bit-A71D22?style=for-the-badge&logo=microchip&logoColor=white)
![Studio](https://img.shields.io/badge/Microchip%20Studio-.cproj-1B6E3C?style=for-the-badge)
![Proteus](https://img.shields.io/badge/Proteus-simulation-1B6E3C?style=for-the-badge)

![Kind](https://img.shields.io/badge/kind-course%20project-B45309?style=flat-square)
![Interrupt](https://img.shields.io/badge/INT0-rising%20edge-EA580C?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-2EA44F?style=flat-square)

<br/>

<table align="center">
<tr>
<td align="center"><h2>6</h2><sub>LEDs<br/>2 directions</sub></td>
<td align="center"><h2>1</h2><sub>push button<br/>on INT0</sub></td>
<td align="center"><h2>4</h2><sub>drivers<br/>DIO · timer · LED · button</sub></td>
<td align="center"><h2>0</h2><sub>AVR headers<br/>used</sub></td>
<td align="center"><h2>1</h2><sub>Proteus<br/>schematic</sub></td>
</tr>
</table>

<br/>

**[Overview](#overview) · [Hardware](#hardware) · [Layers](#layers) · [Normal cycle](#cycle) · [On request](#isr) · [Timing](#timing) · [Build](#build) · [Limits](#limits) · [Layout](#layout) · [Author](#author)**

</div>

<br/>

<a id="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Overview&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Overview"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=D97706&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=A+traffic+light+that+lets+the+pedestrian+ask" alt="Section subtitle"/>
</div>

A two-way traffic light for an ATmega32A: six LEDs (three for cars, three for pedestrians) run a fixed green → yellow → red → yellow cycle, and a push button on the external interrupt pin asks for a pedestrian crossing. If the request arrives while the cars have a green or yellow light, the controller stops them, blinks both yellow lights as a warning, gives the pedestrian a green light for a fixed window, blinks again, and returns to the normal cycle.

Everything is register level. There is no `avr/io.h`: `Utilities/registers.h` spells out the I/O addresses (`PORTA` at `0x3B`, `DDRA` at `0x3A`, and so on), and the interrupt vector is defined with the `ISR` macro in `Utilities/../MCAL/Interrupt LIbrary/interrupts.h`.

### 📇 Project card

| | |
|---|---|
| 🏷 **Type** | Course project, embedded systems, December 2022 |
| 🎯 **Target** | ATmega32A at 1 MHz |
| 🧰 **Toolchain** | Microchip Studio (Atmel AVR-GCC 8), `project_two.cproj` |
| 🧪 **Simulation** | `proteus/Traffic_light_System.pdsprj` |
| 🧱 **Layers** | `MCAL/` → `ECUAL/` → `Application/` |
| 📜 **Licence** | MIT |

<br/>

<a id="hardware"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Wiring&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Wiring"/>
</div>

| Part | Pin | Direction | Notes |
|---|---|---|---|
| Cars green LED | `PORTA` pin 0 | output | |
| Cars yellow LED | `PORTA` pin 1 | output | blinks during transitions |
| Cars red LED | `PORTA` pin 2 | output | |
| Pedestrian green LED | `PORTB` pin 0 | output | |
| Pedestrian yellow LED | `PORTB` pin 1 | output | blinks with the cars' yellow |
| Pedestrian red LED | `PORTB` pin 2 | output | |
| Request button | `PORTD` pin 2 | input | INT0, rising edge |

![Circuit](Documentation/circuit.png)

The wiring above is the schematic captured in `Documentation/circuit.png`; the editable simulation is `proteus/Traffic_light_System.pdsprj`.

<br/>

<a id="layers"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Layers&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Layers"/>
</div>

```mermaid
flowchart TD
    MAIN["main.c<br/>APP_init once, APP_start forever"] --> APP["Application/application.c<br/>the light sequence and the ISR"]
    APP --> LED["ECUAL/Led Driver<br/>led_init · led_on · led_off · led_toggel"]
    APP --> BTN["ECUAL/Button Driver<br/>button_init · button_read"]
    APP --> ISR["MCAL/Interrupt LIbrary/interrupts.h<br/>vector names, sei, cli, the ISR macro"]
    LED --> DIO["MCAL/DIO Driver<br/>DIO_init · DIO_write · DIO_read · DIO_toggel"]
    BTN --> DIO
    LED --> TMR["MCAL/Timer Driver<br/>timer_init · timer_start · delay_second"]
    DIO --> REG["Utilities/registers.h<br/>register addresses, written by hand"]

    style MAIN fill:#D97706,color:#fff
    style APP fill:#EA580C,color:#fff
    style LED fill:#F59E0B,color:#fff
    style BTN fill:#F59E0B,color:#fff
    style DIO fill:#B45309,color:#fff
    style TMR fill:#B45309,color:#fff
```

| Module | Real API | What it does |
|---|---|---|
| `MCAL/DIO Driver` | `DIO_init(pin, port, direction)`, `DIO_write(pin, port, value)`, `DIO_read(pin, port, *value)`, `DIO_toggel(pin, port)` | sets `DDRA..DDRD`, `PORTA..PORTD`, reads `PINA..PIND` through switch cases on a port letter |
| `MCAL/Timer Driver` | `timer_init()`, `timer_start()`, `timer_stop()`, `delay_second(uint8_t half_second)` | Timer0 in normal mode, counting overflows until the requested number of half-seconds has passed |
| `MCAL/Interrupt LIbrary` | `EXT_INT_0`, `sei()`, `cli()`, `ISR(vector)` | names the vectors, wraps `sei`/`cli` as inline assembly, and defines the ISR signature |
| `ECUAL/Led Driver` | `led_init`, `led_on`, `led_off`, `led_toggel` | one line each, on top of DIO |
| `ECUAL/Button Driver` | `button_init`, `button_read` | configures the pin as an input; the interrupt does the actual detecting |

Both ECUAL drivers return `OK` or `ERROR` as plain integers; there is no status enum in this project.

<br/>

<a id="cycle"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Normal%20Cycle&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Normal Cycle"/>
</div>

```mermaid
stateDiagram-v2
    [*] --> CarsGreen
    CarsGreen: green() — cars green on, pedestrian red on
    CarsYellow: yellow() — cars yellow blinking, pedestrian red on
    CarsRed: red() — cars red on, pedestrian red on
    CarsGreen --> CarsYellow : about 10 half-seconds
    CarsYellow --> CarsRed : 9 half-second blink steps
    CarsRed --> CarsYellow : about 10 half-seconds
    CarsYellow --> CarsGreen : blink ends, flag cleared
```

The pedestrian green light is **never** shown in the normal cycle: pedestrians only cross when someone presses the button. `normal_mode()` is `green(); yellow(); red(); yellow();` and `APP_start()` calls it forever, so the loop is one continuous cycle with no idle state.

<br/>

<a id="isr"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=A%20Crossing%20on%20Request&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="A Crossing on Request"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=D97706&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=Everything+happens+inside+the+INT0+handler" alt="Section subtitle"/>
</div>

`APP_init()` enables global interrupts, sets `MCUCR` bits 0 and 1 (rising edge on INT0) and `GICR` bit 6 (INT0 enable). The handler is short to read but long to run:

```c
ISR(EXT_INT_0){
    if (flag_no_red)
        if_not_red();
}
```

`flag_no_red` is set while the cars have a green or yellow light, and cleared when the yellow phase ends. `if_not_red()` then:

1. turns the cars' green and yellow off and the pedestrian red on,
2. calls `convert()`, which blinks both yellow lights together for 9 half-second steps,
3. turns the pedestrian red off and both the cars' red and the pedestrian green on for 10 half-seconds,
4. calls `convert()` again as the warning before the cars restart.

Because all of that runs inside the ISR with `delay_second()` loops, the main cycle is suspended for the duration and a second press during the crossing cannot start a second one.

> [!NOTE]
> A press while the cars already have a red light does nothing: `red()` does not set `flag_no_red`, so the handler returns immediately. That is the intended behaviour — the pedestrian already has the safest possible state — and it is also why the README calls it a request rather than a command.

<br/>

<a id="timing"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Timing&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Timing"/>
</div>

The delay is a count of Timer0 overflows, not a calibrated clock:

| Quantity | Value |
|---|---|
| CPU clock | 1 MHz (default ATmega32A fuse setting, `F_CPU` not overridden in the project) |
| Timer0 clock | `TCCR0 = 0x01` → prescaler 1, so the timer counts at 1 MHz |
| One overflow | 256 counts = 256 µs |
| One unit of `delay_second()` | `2000` overflows ≈ 0.512 s |
| Green or red phase | 10 units ≈ 5.1 s |
| Yellow blink | 9 steps of on/off ≈ 4.6 s |

The function is named `delay_second` and its parameter is called `half_second`, which is why the code comment says "1 equal half second": one unit is about half a second, and the code passes the number of half-seconds it wants.

<br/>

<a id="build"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Build%20and%20Simulate&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Build and Simulate"/>
</div>

```bash
git clone https://github.com/Mahmoud976/On-demand-Traffic-light-control.git
```

1. Open `project_two.cproj` in **Microchip Studio** (Atmel Studio 7 or later). The project is an AVR-GCC 8 project for `atmega32a`; a newer IDE may offer to convert it, which is expected.
2. Build with `F7`. The output is `project_two.hex`.
3. Open `proteus/Traffic_light_System.pdsprj` in **Proteus**, double-click the ATmega32A, and point the program file at the `.hex`.
4. Run the simulation: the cycle starts immediately, and pressing the button on `PORTD` pin 2 requests a crossing.

From the command line, the same sources build with the AVR toolchain:

```bash
avr-gcc -mmcu=atmega32a -DF_CPU=1000000UL -Os -o traffic.elf \
  main.c "Application/application.c" \
  "MCAL/DIO Driver/dio.c" "MCAL/Timer Driver/timer.c" \
  "ECUAL/Led Driver/led.c" "ECUAL/Button Driver/button.c"
avr-objcopy -O ihex traffic.elf traffic.hex
```

The folder names contain spaces, so quote them.

<br/>

<a id="limits"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Known%20Limits&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Known Limits"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=D97706&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=Where+the+design+shows+its+age" alt="Section subtitle"/>
</div>

<details open>
<summary><b>⚠️ Honest notes</b></summary>

<br/>

| Limit | Detail |
|---|---|
| **The whole crossing runs inside the ISR** | `if_not_red()` calls `delay_second()` in a loop, so the CPU sits in the interrupt handler for roughly 20 seconds. Nothing else can run, and any other interrupt stays pending for that long. A flag plus a state machine in `main()` would be the fix. |
| **No debouncing** | `button_read()` reads the pin and returns; nothing filters contact bounce. In practice the edge-triggered INT0 and the long sequence hide most of it, but it is not handled deliberately. |
| **Timing is approximate** | The delay counts overflows at 1 MHz with no prescaler and no calibration, so a "5 second" phase is about 5.1 s and drifts with the clock source. |
| **The cycle has no idle or all-red state** | `normal_mode()` runs green → yellow → red → yellow continuously. The pedestrian red is on for the whole cycle, so a pedestrian only ever sees green during a request. |
| **One flag instead of a state variable** | `flag_no_red` is set and cleared inside the light functions rather than derived from the current phase, so the behaviour depends on where the sequence happens to be. |
| **No status enum** | The ECUAL drivers return `OK` / `ERROR` integers; there is no equivalent of the `EN_ErrorState_t` type that the earlier version of this README described. |
| **No interrupt driver file** | INT0 is configured directly in `APP_init()` through `MCUCR` and `GICR`; the only interrupt code is the vector macro header. |
| **Microchip Studio project** | The `.cproj` is an older AVR-GCC 8 project; a current IDE may need to convert it, and there is no CMake or Makefile in the repository. |
| **No tests, no CI** | Verification was by simulation in Proteus. |

</details>

<br/>

<a id="layout"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Repository%20Layout&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Repository Layout"/>
</div>

```text
On-demand-Traffic-light-control/
├── main.c                          # APP_init(), then APP_start() forever
├── Application/
│   ├── application.c               # green / yellow / red / convert / if_not_red
│   └── application.h
├── MCAL/
│   ├── DIO Driver/dio.c, dio.h
│   ├── Timer Driver/timer.c, timer.h
│   └── Interrupt LIbrary/interrupts.h
├── ECUAL/
│   ├── Led Driver/led.c, led.h
│   └── Button Driver/button.c, button.h
├── Utilities/
│   ├── registers.h                 # I/O addresses for the ATmega32A
│   └── types.h
├── proteus/Traffic_light_System.pdsprj
├── Documentation/
│   ├── circuit.png
│   └── REPORT.md
├── project_two.cproj               # Microchip Studio project
└── LICENSE
```

<br/>

<a id="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Author&amp;fontSize=34&amp;color=0:D97706,100:1C0A02&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Author"/>
</div>

**Mahmoud Saleh** — embedded systems engineer
[GitHub](https://github.com/Mahmoud976) · [LinkedIn](https://www.linkedin.com/in/mahmoud-m-saleh/)

Licensed under the [MIT License](LICENSE).

<br/>

<div align="center">

<sub>Six LEDs, one button, and a pedestrian who has to ask.</sub>

⭐ **If this project is useful to you, a star helps it reach other embedded engineers.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:D97706,50:92400E,100:1C0A02&amp;height=120&amp;section=footer" width="100%" alt="footer"/>

</div>
