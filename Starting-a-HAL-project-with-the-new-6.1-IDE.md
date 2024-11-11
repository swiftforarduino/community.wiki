** note: this IDE is still in beta **




***
### Fully removing existing S4A installation.

1) Close "Swift For Arduino" if it is open.

2) Open Finder and go into Applications, drag the "Swift for Arduino" application into the Trash.

3) From the Go menu, select "Go to Folder..." Then type in

`~/Library`

...this will open up the your Library folder.

4) Go into "Application Support", find the "SwiftForArduino" folder and drag it to the Trash.

5) From the Go menu, select "Go to Folder..." Then type in

`~/Library`

...this will open up the your Library folder again.

6) Go into "Preferences", find the "com.petosoft.SwiftForArduino.plist" file and drag it to the Trash.


You have now cleaned up Swift For Arduino fully.

***

### Installing Swift for Arduino 6.1 and building the first project with "HAL".


1) Go to https://www.swiftforarduino.com/ and download the package for the latest IDE.
(While 6.1 is still in beta, you will use https://www.swiftforarduino.com/beta instead.)

2) Open the downloaded dmg file and drag the "S4A IDE unsandboxed" into your /Applications folder.
3) Open the new IDE.
4) Create a new project, if necessary, and save it with a suitable name and location.
5) From the Project, Advanced menu, select "Add Package.Swift".
6) Switch to the "Package" tab in the IDE, add package dependencies. If you're not sure how to do this, simply select the line

`    dependencies: [],`

...and replace it with...

```
    dependencies: [
        .package(url: "https://github.com/microswift-packages/delay", from: "1.0.0"),
        .package(url: "https://github.com/microswift-packages/i2c", from: "1.0.0"),
        .package(url: "https://github.com/microswift-packages/i2c-buffers", from: "1.0.0"),
        .package(url: "https://github.com/microswift-packages/serial", from: "1.0.0"),
        .package(url: "https://github.com/microswift-packages/ATmega328P", from: "1.0.0")
    ],
```

...you may want to trim these down if you are not going to use all of these. But it is not harmful to have extra packages. It just slows down the first build.

7) Try a simple blink program to test everything is working, copy this code and replace the contents of main.swift with this...

```
import ATmega328P
import delay

ATmega328P.Portb.ddrb = 1<<5

while mainLoopRunning {
  ATmega328P.Portb.portb |= 1<<5
  delay_ms(1000)
  ATmega328P.Portb.portb &= ~(1<<5)
  delay_ms(1000)
}
```

8) Plug in an Arduino Uno or compatible board, and press the Upload button to build and upload your first program to your board. The indicator LED should start to blink at 0.5Hz (one second mark/space) as standard.
