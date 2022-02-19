# Do you like lights? Me too! Here's how they work:
## _Note: Always refer to the LightSubsystem by going through RobotContainer. For example, use_ `RobotContainer.LightSubsystem` _as the baseline for your code_
<br>

## Effects
* ### `setEffect(LightEffect effect)`
  * `LightEffect effect`: A pre-built LightEffect object to display
  * Advanced Users only -- Make sure you know what you're doing or use another method

* ### `setSolidColor(Color8Bit color, int milliseconds, boolean override, boolean returnsPrevious)`
  * **Sets the entire strip to a solid color.**
  * `Color8Bit color`: A color from [WPILib's Color8Bit library](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/util/Color8Bit.html)
  * `int milliseconds` _(Optional)_: The time, in milliseconds, to display your effect for. Defaults to 3000.
  * `boolean override` _(Optional)_: Whether or not to supersede the current effect with your own. Defaults to false.
  * `boolean returnsPrevious` _(Optional)_: Whether or not to return the pattern this disrupts to the queue when this effect ends. Defaults to false.

* ### `setRainbow(int milliseconds, boolean override, boolean returnsPrevious)`
  * **Displays a rainbow. You know what that looks like.**
  * `int milliseconds` _(Optional)_: The time, in milliseconds, to display your effect for. Defaults to 3000.
  * `boolean override` _(Optional)_: Whether or not to supersede the current effect with your own. Defaults to false.
  * `boolean returnsPrevious` _(Optional)_: Whether or not to return the pattern this disrupts to the queue when this effect ends. Defaults to false.

* ### `setShot(Color8Bit[] color, int milliseconds, boolean override, int trailLength, int shotInterval, boolean returnsPrevious)`
  * **Displays a sequence of 'shots' that run along the strip and gradually fade out.**
  * `Color8Bit color`: An array of colors from [WPILib's Color8Bit library](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/util/Color8Bit.html). Can be any length greater than zero. The colors will be displayed in a repeating sequence. 
  * `int milliseconds` _(Optional)_: The time, in milliseconds, to display your effect for. Defaults to 3000.
  * `boolean override` _(Optional)_: Whether or not to supersede the current effect with your own. Defaults to false.
  * `int trailLength` _(Optional)_: The length, in LEDs, of the 'shot' to display
  * `int shotInterval` _(Optional)_: The length, in LEDs, of blank space between shots
  * `boolean returnsPrevious` _(Optional)_: Whether or not to return the pattern this disrupts to the queue when this effect ends. Defaults to false.

* ### `setTwinkle(Color8Bit color, int milliseconds, boolean override, boolean returnsPrevious)`
  * **Displays a solid color the entire strip that twinkles individual LEDs at random.**
  * `Color8Bit color`: A color from [WPILib's Color8Bit library](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/util/Color8Bit.html)
  * `int milliseconds` _(Optional)_: The time, in milliseconds, to display your effect for. Defaults to 3000.
  * `boolean override` _(Optional)_: Whether or not to supersede the current effect with your own. Defaults to false.
  * `boolean returnsPrevious` _(Optional)_: Whether or not to return the pattern this disrupts to the queue when this effect ends. Defaults to false.

* ### `setBlink(Color8Bit color, int milliseconds, boolean override, int blinkRate, boolean returnsPrevious)`
  * **Displays a flashing full strip of color**
  * `Color8Bit color`: A color from [WPILib's Color8Bit library](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/util/Color8Bit.html)
  * `int milliseconds` _(Optional)_: The time, in milliseconds, to display your effect for. Defaults to 3000.
  * `boolean override` _(Optional)_: Whether or not to supersede the current effect with your own. Defaults to false.
  * `int blinkRate` _(Optional)_: The time, in milliseconds, the lights will take for a on/off cycle. For example if blinkRate is 200, The lights will be on for 0.1 seconds, off for 0.1 seconds and so on. Defaults to 500
  * `boolean returnsPrevious` _(Optional)_: Whether or not to return the pattern this disrupts to the queue when this effect ends. Defaults to false.

## Presets
* ### `setPreset(ColorPattern.Preset pattern)`
  * **Sets the effect from a list of presets in ColorPattern**
  * Currently, the presets are `INIT`, `DISABLED`, `TELEOP`, `TEST`, `AUTO`, `LOW_VOLTAGE`

## That Password thing
* Any light effect (`setTwinkle()`, `setBlink()`, etc.) can have a `password` String argument passed as the last argument in the "full" method call (i.e. using all optional parameters). A password-locked effect will only end if one of the two following conditions are met
  * The time tied to the effect has been met; or, if indefinite,
  * The effect has been removed using the method below.

* `removeEffectByPassword(String password)`
  * **Removes The first effect in queue with the same password**
  * `String password`: The password of the originally queued effect

* Keep in mind, if you queue an indefinite effect with a password, you are expected to remove it. Otherwise the light strip will not change.

* A password can be any string of characters, including, but not limited to: Uppercase lettters (ABC), Lowercase letters (abc), Numbers (123), and Special characters (&$?).