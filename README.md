# K Dash, the download

K Dash is a live dashboard for *FIRST* Tech Challenge robots: graphs, tuning, logs, saved runs, and a chat with Claude Code. This repository holds the finished files that Gradle downloads.

> **K Dash has not run on a real Control Hub yet.** Do your first run with the robot on blocks. Anyone on the robot's Wi-Fi who opens the page can start OpModes and change constants, so change the Wi-Fi password. FTC rule R704 limits streaming at competitions: turn K Dash off for matches with the `K Dash on/off` OpMode.

## Install

1. Paste this at the very top of `TeamCode/build.gradle`:

```groovy
buildscript {
    repositories { maven { url = 'https://darrenchan99.github.io/kdash-maven' } }
    dependencies { classpath 'org.ksuite:kdash:0.1.0' }
}
apply plugin: 'org.ksuite.dash'
```

2. Press Run in Android Studio.
3. Join the robot's Wi-Fi and open `http://192.168.43.1:8080/kdash`.

On your laptop, `./gradlew kdash` opens the same page at `http://localhost:8003`. It also works over USB, has a pretend robot to try, and adds the Claude chat. It needs [Node](https://nodejs.org).

## Your first signal

```java
import org.ksuite.dash.Config;
import org.ksuite.dash.KDash;

@Config                                 // its public static fields show up in Tune
public class Flywheel {
    public static double kS = 0, kV = 0.0118;
}

// in your loop
KDash.put("flywheel/speed", speed);     // as many as you like
KDash.update();                         // once per loop, after them
```

`@Config` classes from FTC Dashboard and `@Configurable` classes from Panels work as they are.

## Remove

Delete those lines from `build.gradle` and your `KDash` calls.

MIT license. Other people's work in it: [THIRD-PARTY.md](THIRD-PARTY.md).
