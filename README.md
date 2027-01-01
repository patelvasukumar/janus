<p align="center">
  <a href="https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4"><img src="docs/images/janus-head.gif" alt="Project Janus, moving picture. A glass head turns. The left half is orange and the right half is blue. Wires grow around it and write Project Janus. Two boards, one smart room." width="49%"></a>
  <a href="https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4"><img src="docs/images/janus-wires.gif" alt="Project Janus, moving picture. Orange and blue wires draw two faces around two Arduino MEGA boards. One face sees you, one face sees the room." width="49%"></a>
</p>

<h1 align="center">Project Janus</h1>

<p align="center">
  <b>A real-life IoT system for a smart room. Wireless, and controlled from your phone.</b><br>
  Give it power, connect your phone over Bluetooth, and control the room. No laptop needed.
</p>

<p align="center">
  <img alt="Boards: 2 x Arduino MEGA 2560" src="https://img.shields.io/badge/boards-2_x_Arduino_MEGA_2560-0E7C66">
  <img alt="Language: C++" src="https://img.shields.io/badge/language-C%2B%2B-0F1A2C">
  <img alt="Wireless: Bluetooth and Wi-Fi" src="https://img.shields.io/badge/wireless-Bluetooth_%2B_Wi--Fi-0E7C66">
  <img alt="Dashboard: Node-RED" src="https://img.shields.io/badge/dashboard-Node--RED-0F1A2C">
  <img alt="Tests: 18 of 18 passed" src="https://img.shields.io/badge/tests-18_of_18_passed-0E7C66">
</p>

<p align="center">
  <a href="https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4"><b>3D video</b></a> &nbsp;|&nbsp;
  <a href="https://vasupatel.vercel.app/assets/video/janus-part1-demo.mp4"><b>Real demo</b></a> &nbsp;|&nbsp;
  <a href="ProjectJanus.pptx"><b>Slides</b></a> &nbsp;|&nbsp;
  <a href="Project_Janus_Report.docx"><b>Report</b></a> &nbsp;|&nbsp;
  <a href="Photoes%26Video%26Diagram/circuit.png"><b>Circuit</b></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7531556398535712768/"><b>LinkedIn post, part 1</b></a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7531566650865725441/"><b>LinkedIn post, part 2</b></a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7544856739087806464/"><b>LinkedIn post, part 3</b></a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/vasukumar-patel/details/projects/"><b>LinkedIn project</b></a> &nbsp;|&nbsp;
  <a href="https://vasupatel.vercel.app/#projects"><b>Portfolio</b></a>
</p>

## What is it?

**Janus is a real, working IoT system for a smart room.** Its sensors watch the room, it decides what to do, and it acts by itself. You control it from your phone.

**It only needs power.** Plug the two boards into two phone chargers and log in on the keypad. From then on, your phone is the remote control. No laptop, and no cable to the phone.

| Use it from | Connection | What you can do |
|---|---|---|
| **Your phone** | Bluetooth | Start, stop or restart it, ask for the live status, change the temperature, set the passcode |
| **Any browser** | Wi-Fi | Watch the live data from another room, and control it too. Several people can watch at the same time. One computer runs the dashboard |
| **The keypad and screen** | On the board | Log in and type the first temperature |

**What it does by itself:**

- It cools the room only when **someone is there** and it is **too warm**.
- It stops the fan when a hand is **closer than 20 cm**, and plays a melody.
- It changes to **night mode** when the room gets dark.
- It turns everything off if the two boards lose contact for 5 seconds.

You can change the temperature **while it is running**. No reset and no restart.

**In real life,** smart buildings cool only the rooms where people are, and machines stop before an accident. Janus does the same in one room.

**Why the name?** Janus is the Roman god of doors, and he has two faces. One board faces you, the other board faces the room. Bluetooth and Wi-Fi are the doors that let your phone and the dashboard in.

<p align="center">
  <img src="docs/images/system-overview.png" alt="System overview. The keypad, a phone over Bluetooth and a web browser over Wi-Fi talk to MEGA-1. MEGA-1 talks to MEGA-2 over I2C every second. MEGA-2 reads the sensors and runs the fan, LEDs, melody and LCD." width="820">
</p>

## The project in three videos

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://vasupatel.vercel.app/assets/video/janus-part1-demo.mp4"><img src="docs/images/video-1-demo.jpg" alt="The real system on a table: two Arduino boards, a keypad, two screens, a yellow fan and a phone" width="100%"></a><br><b>1. The real demo</b> (13:24)<br>Does it work?<br><br>Yes. See the login, the fan, night mode, the phone and the dashboard.<br><br><a href="https://vasupatel.vercel.app/assets/video/janus-part1-demo.mp4">Video</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/feed/update/urn:li:activity:7531556398535712768/">Post</a></td>
    <td width="33%" valign="top"><a href="https://vasupatel.vercel.app/assets/video/janus-part2-inside.mp4"><img src="docs/images/video-2-inside.jpg" alt="The two boards from above with all wires, sensors, displays and the battery" width="100%"></a><br><b>2. Hardware and software</b> (8:11)<br>What is inside?<br><br>The boards, the sensors and the ideas in the code.<br><br><a href="https://vasupatel.vercel.app/assets/video/janus-part2-inside.mp4">Video</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/feed/update/urn:li:activity:7531566650865725441/">Post</a></td>
    <td width="33%" valign="top"><a href="https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4"><img src="docs/images/video-3-3d.jpg" alt="The same system in 3D. Two phone chargers give the power and it glows inside the cables" width="100%"></a><br><b>3. Inside the wires, in 3D</b> (9:01)<br>How does the data move?<br><br>Follow one message from the phone, through the wires, to the fan.<br><br><a href="https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4">Video</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/feed/update/urn:li:activity:7544856739087806464/">Post</a></td>
  </tr>
</table>

Click a picture to watch the video.

## Read more

**Click a title to open it.** At the end of each part, click **Close this section** ▲.

<details id="part-1" name="part-1">
<summary><b>1. See it working</b> &nbsp;·&nbsp; the real system, step by step</summary>
<br>

All photos show the real system. First you control it without a cable, then it works by itself.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/phone-status.jpg" alt="Phone terminal app with the answer to the STATUS command" width="100%"><br><b>1. Your phone, over Bluetooth.</b> Send <code>STATUS</code> and the answer comes back: temperature, humidity, fan and movement. No laptop.</td>
    <td width="50%" valign="top"><img src="docs/images/dashboard.jpg" alt="Node-RED dashboard with temperature 23, humidity 28, fan on, history chart and four buttons" width="100%"><br><b>2. Any browser, over Wi-Fi.</b> The dashboard shows live values, a history chart and four buttons. The second device needs no cable and nothing to install.</td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/images/motion.jpg" alt="Four yellow LEDs are on and LCD 2 shows Set 30.0 and Room Temp 23" width="100%"><br><b>3. You walk in.</b> The motion sensor sees you. The yellow LEDs turn on and the screen shows the room temperature.</td>
    <td valign="top"><img src="docs/images/fan-running.jpg" alt="The yellow fan is spinning" width="100%"><br><b>4. The room is too warm.</b> The fan starts by itself. When the room is cool again, or when everybody leaves, it stops.</td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/images/safety-stop.jpg" alt="A hand is in front of the distance sensor" width="100%"><br><b>5. A hand comes too close.</b> The fan stops before it can hurt a finger, and a melody plays.</td>
    <td valign="top"><img src="docs/images/night-mode.jpg" alt="Four red LEDs are on and LCD 2 shows Night Mode 22" width="100%"><br><b>6. It gets dark.</b> Night mode starts. The red LEDs turn on and the target becomes 22 °C.</td>
  </tr>
</table>

**Videos:** all three are in [The project in three videos](#the-project-in-three-videos).

<details name="part-1">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-1) and click it.

</details>
</details>

<details id="part-2" name="part-2">
<summary><b>2. What it does</b> &nbsp;·&nbsp; from your phone, and by itself</summary>
<br>

#### How you use it

1. **Give it power.** Two phone chargers run the two boards. The fan motor has its own 9 V battery.
2. **Log in on the keypad.** Type your 4-digit passcode two times.
3. **Type the temperature.** `235` and `#` means 23.5 °C.
4. **Send `START` from your phone**, or press the Start button. Now it works by itself.

You set the passcode one time, from your phone. It stays saved when the power goes off.

#### What you can do from your phone

| You want to | Send this over Bluetooth |
|---|---|
| Turn it on or off | `START` or `STOP` |
| See what is happening now | `STATUS` |
| Change the temperature while it runs | `TEMP:200` for 20.0 °C |
| Set a new passcode | `SET_PASS:` and 4 digits |
| Go back to the first screen | `RESTART` |

The dashboard can send the same commands. The phone and the laptop work **at the same time**, because Bluetooth has its own serial port.

#### What it does by itself

| Mode | When | What happens |
|---|---|---|
| **Motion** | Someone is in the room | The 4 yellow LEDs turn on. Temperature and humidity are read every 2 seconds. |
| **Cooling** | Someone is there and it is warmer than the target | The fan runs. Display #2 counts the running time in seconds. |
| **Safety stop** | Something is closer than 20 cm | The fan stops and the melody plays. The fan starts again when the object is farther than 22 cm. |
| **Night** | The room is dark | The 4 red LEDs turn on and the target becomes 22.0 °C. In the light, your own temperature comes back. |
| **Lost link** | MEGA-2 hears nothing from MEGA-1 for 5 seconds | The fan, the LEDs, the melody and LCD #2 turn off. |

#### What is special inside

- **Safe pins:** four LEDs share one pin, with the right resistors.
- **Small memory, used well:** every number gets the smallest data type that fits.
- **Three memories:** Flash for fixed text, SRAM for live values, EEPROM for the passcode.
- **Code in small files:** every job has its own header file.
- **Tested first:** circuits were tried in Tinkercad before the real wiring.

All ten points from the slides are in [part 4](#part-4).

<details name="part-2">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-2) and click it.

</details>
</details>

<details id="part-3" name="part-3">
<summary><b>3. How it works</b> &nbsp;·&nbsp; three simple diagrams</summary>
<br>

#### When does the fan run?

```mermaid
flowchart TD
    A[System is ON] --> B{{Movement in the last 3 seconds?}}
    B -- No --> X[Fan is off]
    B -- Yes --> C{{Is it dark?}}
    C -- Yes --> D[Target is 22.0 °C]
    C -- No --> E[Target is the user's temperature]
    D --> F{{Is the room warmer than the target?}}
    E --> F
    F -- No --> X
    F -- Yes --> G{{Is something closer than 20 cm?}}
    G -- Yes --> H[Fan stops, melody plays]
    G -- No --> I[Fan runs, timer counts]
```

#### How do the parts talk?

MEGA-1 is the I²C master. MEGA-2 is the slave with address 8. A command from the phone and a command from the dashboard go through the same code, so both can do the same things.

```mermaid
sequenceDiagram
    participant P as Phone
    participant N as Node-RED
    participant M1 as MEGA-1
    participant M2 as MEGA-2
    loop Every second
        M1->>M2: S:1,235 (ON, target 23.5 °C)
        M1->>M2: Ask for the status
        M2-->>M1: 23,28,0,0,1,0,235,12,96
        M1-->>N: One line of JSON over USB
    end
    P->>M1: TEMP:210
    M1->>M2: S:1,210 (new target 21.0 °C)
    M1-->>P: OK: Preferred temperature updated
```

The 9 values from MEGA-2 are: temperature, humidity, fan, night mode, motion, alert, target, fan seconds and light level.

#### How does the login work?

```mermaid
flowchart TD
    A[Power on] --> B{{Is a passcode saved?}}
    B -- No --> C[Set one from the phone or dashboard]
    C --> D
    B -- Yes --> D[Type the passcode two times]
    D --> E{{Both the same and correct?}}
    E -- No --> D
    E -- Yes --> F[Set the temperature]
    F --> G[Wait for START]
    G -- START --> H[System is ON]
    H -- STOP --> G
```

The passcode is saved in EEPROM, so it is still there after a power cut or a reset.

<details name="part-3">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-3) and click it.

</details>
</details>

<details id="part-4" name="part-4">
<summary><b>4. Ten extra features</b> &nbsp;·&nbsp; with the slides</summary>
<br>

These ten things make the project more than a simple fan controller. Click a time to see that part in the 3D video.

| | Feature | In short | 3D video |
|---|---|---|:---:|
| 1 | **Bluetooth link** | An HC-08 module on MEGA-1 receives commands and sends answers. | [1:20](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=80) |
| 2 | **Four LEDs on one pin** | The 4 red LEDs share pin D35 and stay under the safe current. | [2:02](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=122) |
| 3 | **Live temperature change** | New target from the phone, the dashboard or key `A`. No restart. | [2:33](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=153) |
| 4 | **Phone control** | Start, stop, reset and check the system without a laptop. | [3:00](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=180) |
| 5 | **Code in small files** | Each job has its own `.h` file, so it is easy to find and change. | [3:21](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=201) |
| 6 | **Tested in Tinkercad first** | Circuits were simulated before the real wiring. | [3:42](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=222) |
| 7 | **Second serial port** | `SoftwareSerial` makes a port on A14 and A15 for Bluetooth. USB stays free for Node-RED, so the phone and the laptop work at the same time. | [4:05](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=245) |
| 8 | **Fixed-size data types** | `uint8_t`, `int16_t` and others, so each variable uses only the memory it needs. | [4:29](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=269) |
| 9 | **All three memories** | Flash for fixed text, SRAM for live values, EEPROM for the passcode. | [5:04](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=304) |
| 10 | **Wireless dashboard** | One computer runs Node-RED. Every other device needs only a browser. | [5:35](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4#t=335) |

#### From the slides

Click a slide to make it bigger. The full file is [ProjectJanus.pptx](ProjectJanus.pptx).

<table>
  <tr>
    <td width="50%"><a href="docs/images/slides/slide-02.png"><img src="docs/images/slides/slide-02.png" alt="Slide 2: Two boards, one system" width="100%"></a></td>
    <td width="50%"><a href="docs/images/slides/slide-04.png"><img src="docs/images/slides/slide-04.png" alt="Slide 4: Bluetooth commands" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/images/slides/slide-06.png"><img src="docs/images/slides/slide-06.png" alt="Slide 6: Live temperature change" width="100%"></a></td>
    <td width="50%"><a href="docs/images/slides/slide-07.png"><img src="docs/images/slides/slide-07.png" alt="Slide 7: Phone control" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/images/slides/slide-08.png"><img src="docs/images/slides/slide-08.png" alt="Slide 8: Code in small files" width="100%"></a></td>
    <td width="50%"><a href="docs/images/slides/slide-09.png"><img src="docs/images/slides/slide-09.png" alt="Slide 9: Tests in Tinkercad" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/images/slides/slide-10.png"><img src="docs/images/slides/slide-10.png" alt="Slide 10: Second serial port" width="100%"></a></td>
    <td width="50%"><a href="docs/images/slides/slide-11.png"><img src="docs/images/slides/slide-11.png" alt="Slide 11: Fixed-size data types" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/images/slides/slide-12.png"><img src="docs/images/slides/slide-12.png" alt="Slide 12: Three kinds of memory" width="100%"></a></td>
    <td width="50%"><a href="docs/images/slides/slide-13.png"><img src="docs/images/slides/slide-13.png" alt="Slide 13: Wireless dashboard" width="100%"></a></td>
  </tr>
</table>

<details name="part-4">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-4) and click it.

</details>
</details>

<details id="part-5" name="part-5">
<summary><b>5. Parts</b> &nbsp;·&nbsp; labelled photo and parts list</summary>
<br>

<p align="center"><img src="docs/images/hardware-map.jpg" alt="Photo of the real build with labels for both boards, sensors, displays, keypad, Bluetooth module, fan and battery" width="100%"></p>

| Part | How many | Job |
|---|:---:|---|
| Arduino MEGA 2560 (or compatible) | 2 | MEGA-1 for the user, MEGA-2 for the room |
| HC-08 Bluetooth module | 1 | Link to the phone |
| 4x4 membrane keypad | 1 | Passcode and temperature |
| LCD1602 display | 2 | Messages for the user, room information |
| 4-digit 7-segment display (common cathode) | 2 | Passcode flash, fan timer |
| PIR sensor HC-SR501 | 1 | Movement |
| DHT11 | 1 | Temperature and humidity |
| Ultrasonic sensor HC-SR04 | 1 | Distance to the fan |
| Photoresistor | 1 | Light level |
| DC motor with fan blade | 1 | Cooling |
| L293D motor driver | 1 | Turns the motor on and off |
| Breadboard power module and 9 V battery | 1 | Separate power for the motor |
| Active buzzer, passive buzzer | 1 + 1 | Beep at login, melody at safety stop |
| Yellow LED, red LED | 4 + 4 | Motion, night mode |
| Push button | 2 | Start/Stop and Reset |
| 10 kΩ potentiometer | 2 | LCD contrast |
| 220 Ω resistor | 9 | Yellow LEDs, LCD backlights, light sensor, Bluetooth |
| 330 Ω resistor | 8 | Red LEDs, two in series for each |
| Breadboards and jumper wires | | 2 big and 2 small breadboards |

<details name="part-5">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-5) and click it.

</details>
</details>

<details id="part-6" name="part-6">
<summary><b>6. Circuit and pins</b> &nbsp;·&nbsp; wiring diagram and pin tables</summary>
<br>

<a href="docs/images/circuit-diagram.png"><img src="docs/images/circuit-diagram.png" alt="Fritzing circuit diagram with both Arduino MEGA boards and all parts" width="100%"></a>

Click the picture to zoom in. You can also open the [full diagram with notes](Photoes%26Video%26Diagram/circuit.png) or the [Fritzing file](Photoes%26Video%26Diagram/FinalProject.fzz).

**Before you copy the wiring:**

- The pin tables below come from the code. If the drawing and a table are different, follow the table.
- **LCD #2:** connect R/W to GND. The drawing shows it on 5 V.
- **L293D:** pin 16 needs 5 V. The motor goes to pins 3 and 6. These wires are not finished in the drawing.
- **GND:** both boards, the motor driver and the power module must share the same GND.
- **Bluetooth:** the drawing shows an HC-05. The real module is an HC-08 and it has the same pin names.

#### MEGA-1 (user)

| Part | Pins on MEGA-1 |
|---|---|
| Keypad | Rows D46, D47, D48, D49. Columns D50, D51, D52, D53 |
| LCD #1 | RS D22, E D23, D4 to D7 on D24 to D27, R/W to GND |
| 7-segment #1 | Digits 1 to 4 on D5, D4, D3, D2. Segments A to G on D12, D11, D10, D9, D8, D7, D6 |
| Active buzzer | D13 |
| Start/Stop button (PB1) | D18 to GND |
| Reset button | D14 to GND |
| HC-08 Bluetooth | TXD to A14, RXD to A15 |
| I²C to MEGA-2 | SDA D20, SCL D21 |
| USB | Node-RED. Leave D0 and D1 empty |

#### MEGA-2 (room)

| Part | Pins on MEGA-2 |
|---|---|
| PIR sensor | A0 |
| DHT11 | D13 |
| Ultrasonic sensor | TRIG A13, ECHO A14 |
| Photoresistor | A8. Photoresistor to 5 V, 220 Ω to GND |
| Yellow LEDs | D53, D52, D51, D50 with 220 Ω each |
| Red LEDs | All four on D35 with 660 Ω each. They turn on when the pin is LOW |
| L293D motor driver | EN1 A7, IN1 A6, IN2 A5 |
| Passive buzzer | A15 |
| LCD #2 | Same pins as LCD #1 |
| 7-segment #2 | Same pins as 7-segment #1 |
| I²C to MEGA-1 | SDA D20, SCL D21 |

<details name="part-6">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-6) and click it.

</details>
</details>

<details id="part-7" name="part-7">
<summary><b>7. Set it up</b> &nbsp;·&nbsp; step by step</summary>
<br>

**1. Get the files**

Click **Code**, then **Download ZIP**. This is the easy way, and it does not download the two big videos (1.4 GB).

If you use git, you can skip the videos like this:

```powershell
# Windows PowerShell
$env:GIT_LFS_SKIP_SMUDGE = "1"
git clone https://github.com/patelvasukumar/janus.git
```

**2. Add the libraries**

Copy the three folders inside `libraries` (`DHT11`, `Keypad`, `SevSeg`) to `Documents/Arduino/libraries`. Then open the Arduino IDE again. If the IDE asks for `LiquidCrystal`, install it from the Library Manager.

**3. Upload the code**

| Open this file | Upload it to |
|---|---|
| `MegaMaster/MegaMaster.ino` | MEGA-1, the board with the keypad |
| `MegaSlave/MegaSlave.ino` | MEGA-2, the board with the sensors |

In **Tools > Board**, choose **Arduino Mega or Mega 2560**.

**4. Start the dashboard**

Install [Node.js](https://nodejs.org) on the computer that has the USB cable to MEGA-1. Then run:

```bash
npm install -g node-red
node-red
```

1. Open `http://localhost:1880`.
2. Go to **Menu > Manage palette > Install**. Add `node-red-node-serialport` and `@flowfuse/node-red-dashboard`.
3. Go to **Menu > Import** and choose `Node_RED/Janus_Flows_Node-Red.json`.
4. Open the node **MEGA-1 USB in**, edit the serial port and change `COM7` to the port of your MEGA-1.
5. Click **Deploy**. Close the Arduino Serial Monitor first, because only one program can use the port.
6. Open `http://localhost:1880/dashboard/climate`.

From another device on the same Wi-Fi, use the IP address of that computer: `http://<computer-ip>:1880/dashboard/climate`.

**5. Connect the phone**

Use a Bluetooth terminal app that supports BLE, for example Serial Bluetooth Terminal on Android. Connect to the HC-08 and send `HELP`.

**6. First start**

1. Turn on both boards. The title stays on LCD #1 for 15 seconds.
2. If LCD #1 says `No passcode yet`, send `SET_PASS:` and your own 4 digits from the phone, or use the passcode box on the dashboard.
3. Type the passcode and `#`. Do it two times.
4. Type the temperature with 3 digits and `#`. For example, `235#` is 23.5 °C.
5. Press the Start button.

<details name="part-7">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-7) and click it.

</details>
</details>

<details id="part-8" name="part-8">
<summary><b>8. Commands</b> &nbsp;·&nbsp; phone, dashboard and keypad</summary>
<br>

The same commands work from the phone and from the dashboard.

| Command | What it does | Login first? |
|---|---|:---:|
| `START` or `ON` | Turns the system on | Yes |
| `STOP` or `OFF` | Turns the system off | No |
| `STATUS` | Shows all live values | No |
| `TEMP:235` | Sets the target to 23.5 °C (100 to 400) | Yes |
| `SET_PASS:1234` | Saves a new 4-digit passcode | No |
| `RESET` or `RESTART` | Goes back to the first screen. The passcode stays saved | No |
| `HELP` | Shows the list of commands | No |

"Login first" means the passcode and the first temperature were entered on the keypad. Small letters also work.

**Answer on the phone after `STATUS`:**

```text
State: ON
Temp: 23 C  Hum: 28 %
Target: 18.0 C
Fan: ON  Night: NO
Motion: YES  Alert: NO
Fan time: 12 s
```

**Line that Node-RED gets every second:**

```json
{"type":"telemetry","state":"ON","system":1,"link":1,"temperature":23,"humidity":28,"motor":1,"night":0,"motion":1,"alert":0,"preferred":18.0,"target":18.0,"motorSeconds":12,"light":96,"passcodeSet":1}
```

**Keys on the keypad:** `0` to `9` type a digit, `*` clears, `#` confirms, `A` changes the temperature while the system is on.

<details name="part-8">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-8) and click it.

</details>
</details>

<details id="part-9" name="part-9">
<summary><b>9. Code</b> &nbsp;·&nbsp; files, timing and memory</summary>
<br>

```text
janus/
├── MegaMaster/                     MEGA-1, the user side
│   ├── MegaMaster.ino              States, setup() and loop()
│   ├── Configuration.h             Pins, times and limits
│   ├── AccessControl.h             Passcode, EEPROM, keypad entry
│   ├── TemperatureConversion.h     °C to °F
│   ├── SystemCommunication.h       I²C, JSON and all commands
│   ├── BluetoothCommunication.h    HC-08
│   ├── Interrupts.h                Start button and 1 ms timer
│   └── Reset/reset.h               Reset of both boards
├── MegaSlave/                      MEGA-2, the room side
│   ├── MegaSlave.ino               setup() and loop()
│   ├── Configuration.h             Pins, times and limits
│   ├── SystemMonitoring.h          PIR, DHT11, LCD #2, fan timer
│   ├── ClimateControl.h            Target temperature and motor
│   ├── FanSafetyManagement.h       Distance and melody
│   ├── NightControl.h              Light sensor and red LEDs
│   ├── SystemCommunication.h       I²C answers
│   └── Interrupts.h                1 ms timer
├── Node_RED/                       Dashboard flow
└── libraries/                      DHT11, Keypad, SevSeg
```

**How the code stays fast**

- `loop()` does not use long `delay()` calls. Each job checks `millis()` and runs only when it is time.
- A 1 ms timer interrupt refreshes the 7-segment displays, so the digits do not flicker.
- The Start button uses its own interrupt, so a short press is not lost.
- LCD #2 writes a line only when the text changed.

| Job | How often |
|---|---|
| 7-segment refresh | 1 ms |
| Distance | 60 ms, only when the fan is needed |
| Light level | 250 ms, average of 4 readings |
| LCD #2 | 400 ms |
| I²C and dashboard update | 1 second |
| Temperature and humidity | 2 seconds, only when there is motion |

**Memory:** MEGA-1 uses about 20 KB of 256 KB flash and 1.8 KB of 8 KB SRAM. MEGA-2 uses about 15 KB of flash and 1.4 KB of SRAM.

<details name="part-9">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-9) and click it.

</details>
</details>

<details id="part-10" name="part-10">
<summary><b>10. Problems and fixes</b> &nbsp;·&nbsp; what went wrong and why</summary>
<br>

**Too much current from one pin**

The 4 red LEDs share one pin. The Tinkercad simulator showed a warning with 220 Ω resistors: 29 mA, and the recommended limit is 20 mA.

By the simple formula it is even more: 4 × (5 V - 2 V) / 220 Ω = 54 mA. The absolute limit of one pin is 40 mA. A real pin gives less than the formula, because its voltage drops when the current is high.

<p align="center"><img src="docs/images/led-current-fix.png" alt="Two simulator pictures. With 220 ohm the simulator warns about 29 mA on one pin. With 660 ohm there is no warning." width="860"></p>

```text
Current for each LED   = 20 mA / 4 LEDs    = 5 mA
Resistor for each LED  = (5 V - 2 V) / 5 mA = 600 Ω
Used                   = 330 Ω + 330 Ω     = 660 Ω
```

**Other problems**

| Problem | Why | Fix |
|---|---|---|
| LCD #2 was flickering | The screen was cleared in every loop | Write a line only when its text changed |
| Node-RED could not open the port | The Serial Monitor was using the same port | Close the Serial Monitor first |
| The display timer could disturb the DHT11 | The DHT11 sends its data with very short pulses | Pause the timer for the 20 ms of the reading |
| A missing echo could stop the loop | `pulseIn()` waits up to 1 second | Wait 15 ms at most |
| Night mode could jump on and off | The light was near the limit | Two limits: on below 15, off above 30 |
| The motor needs more current than a pin can give | A pin is only for small loads | L293D driver, separate battery, shared GND |

<details name="part-10">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-10) and click it.

</details>
</details>

<details id="part-11" name="part-11">
<summary><b>11. Tests</b> &nbsp;·&nbsp; 18 of 18 passed</summary>
<br>

All tests were done by hand on the real hardware. **18 of 18 passed.**

| | Test | Result |
|---|---|:---:|
| T1 | Same passcode two times: display flashes 5 s, buzzer beeps 1 s | Pass |
| T2 | Two different passcodes: message and start again | Pass |
| T3 | `235#` shows 23.5 °C and 74.3 °F | Pass |
| T4 | Wrong keys and short entries are not accepted | Pass |
| T5 | Start button turns the system on and sends the target to MEGA-2 | Pass |
| T6 | Movement: yellow LEDs on, LCD #2 shows live values | Pass |
| T7 | No movement: yellow LEDs off | Pass |
| T8 | Room warmer than the target: fan on, timer counts | Pass |
| T9 | Room cool again: fan off, timer stops | Pass |
| T10 | Hand closer than 20 cm: fan stops, melody plays | Pass |
| T11 | Hand moves away: fan starts again, melody stops | Pass |
| T12 | Object at about 20 cm: no fast switching | Pass |
| T13 | Dark: red LEDs on, "Night Mode" on LCD #2 | Pass |
| T14 | Dark: the lower night target is used | Pass |
| T15 | Light again: the user's temperature comes back | Pass |
| T16 | Dashboard shows every change live | Pass |
| T17 | Phone commands work together with keypad and I²C | Pass |
| T18 | Start and reset react at once | Pass |

<details name="part-11">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-11) and click it.

</details>
</details>

<details id="part-12" name="part-12">
<summary><b>12. Where this idea can help</b> &nbsp;·&nbsp; real life use</summary>
<br>

- **Offices and classrooms:** cool a room only when people are inside.
- **Machines with moving parts:** stop before a hand gets too close.
- **Rooms that are far away:** check the temperature of a storage or server room from another room.

Janus is a learning project. It is not a certified safety device.

<details name="part-12">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-12) and click it.

</details>
</details>

<details id="part-13" name="part-13">
<summary><b>13. Links and files</b> &nbsp;·&nbsp; videos, LinkedIn, portfolio, slides and report</summary>
<br>

| File | What is inside |
|---|---|
| [ProjectJanus.pptx](ProjectJanus.pptx) | Slides about the ten extra features |
| [Project_Janus_Report.docx](Project_Janus_Report.docx) | Full report: design, code, tests |
| [Photos, video and diagram folder](Photoes%26Video%26Diagram) | Two photos, circuit picture, Fritzing file and two big video files: [demo](Photoes%26Video%26Diagram/Janus.mp4) (986 MB) and [3D](Photoes%26Video%26Diagram/Project_Janus_3D.mp4) (371 MB) |
| [Node-RED flow](Node_RED/Janus_Flows_Node-Red.json) | The dashboard. Import it in Node-RED |
| [MegaMaster](MegaMaster) and [MegaSlave](MegaSlave) | Code for both boards |
| [libraries](libraries) | The three libraries that the code needs |

**Videos**

| Part | Watch | LinkedIn |
|---|---|---|
| 1. The real demo | [Watch](https://vasupatel.vercel.app/assets/video/janus-part1-demo.mp4) | [Post](https://www.linkedin.com/feed/update/urn:li:activity:7531556398535712768/) |
| 2. Hardware and software | [Watch](https://vasupatel.vercel.app/assets/video/janus-part2-inside.mp4) | [Post](https://www.linkedin.com/feed/update/urn:li:activity:7531566650865725441/) |
| 3. Inside the wires, in 3D | [Watch](https://vasupatel.vercel.app/assets/video/janus-part3-3d.mp4) | [Post](https://www.linkedin.com/feed/update/urn:li:activity:7544856739087806464/) |

**More about the project**

| Link | What is inside |
|---|---|
| [LinkedIn project](https://www.linkedin.com/in/vasukumar-patel/details/projects/) | Project Janus in the Projects section of the profile |
| [Portfolio](https://vasupatel.vercel.app/#projects) | Project Janus with both videos |

<details name="part-13">
<summary><b>Close this section</b> ▲</summary>

Still open? Your browser is an older one. [Go to the title](#part-13) and click it.

</details>
</details>

## Credits

Made by [**Vasu Patel**](https://github.com/patelvasukumar) and **Phuong Lam Tran**.

Thank you to the Algonquin College MakerSpace and its two faculty members for the free HC-08 Bluetooth module.

Libraries: [Keypad](https://github.com/Chris--A/Keypad) by Mark Stanley and Alexander Brevig, [SevSeg](https://github.com/DeanIsMe/SevSeg) by Dean Reading, [DHT11](https://github.com/dhrubasaha08/DHT11) by Dhruba Saha.
