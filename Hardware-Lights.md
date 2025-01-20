## Indicators on Driver Station

![](HardwareLights/DriverStation.png)

* The “Communications” indicates whether the DS is currently communicating with the FRC Network Communications Task on the roboRIO (it is split in half for the TCP and UDP communication).
* The “Robot Code” indicator shows whether the team Robot Code is currently running (determined by whether or not the Driver Station Task in the robot code is updating the battery voltage).
* The “Joysticks” indicator shows if at least one joystick is plugged in and recognized by the DS. 

## roboRIO

![](HardwareLights/roboRIO.png)

<table>
	<tr>
		<td rowspan="3"><p>
			Power</p>
		</td>
		<td><p>
			Green</p>
		</td>
		<td><p>
			Power is good</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Amber</p>
		</td>
		<td><p>
			Brownout protection tripped, outputs disabled</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Red</p>
		</td>
		<td><p>
			Power fault, check user rails for short circuit</p>
		</td>
	</tr>
	<tr>
		<td rowspan="5"><p>
			Status</p>
		</td>
		<td colspan="2"><p>
			On while the controller is booting, then should turn off</p>
		</td>
	</tr>
	<tr>
		<td><p>
			2 blinks</p>
		</td>
		<td><p>
			Software error, reimage roboRIO</p>
		</td>
	</tr>
	<tr>
		<td><p>
			3 blinks</p>
		</td>
		<td><p>
			Safe Mode, restart roboRIO, reimage if not resolved</p>
		</td>
	</tr>
	<tr>
		<td><p>
			4 blinks</p>
		</td>
		<td><p>
			Software crashed twice without rebooting, reboot roboRIO, reimage
			if not resolved</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Constant flash or stays solid on</p>
		</td>
		<td><p>
			Unrecoverable error</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Radio</p>
		</td>
		<td><p>
			Not currently implemented</p>
		</td>
		<td><p>
		</td>
	</tr>
	<tr>
		<td rowspan="4"><p>
			Comm</p>
		</td>
		<td><p>
			Off</p>
		</td>
		<td><p>
			No Communication</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Red Solid</p>
		</td>
		<td><p>
			Communication with DS, but no user code running</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Red Blinking</p>
		</td>
		<td><p>
			E-stop triggered</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Green Solid</p>
		</td>
		<td><p>
			Good communications with DS</p>
		</td>
	</tr>
	<tr>
		<td rowspan="4"><p>
			Mode</p>
		</td>
		<td><p>
			Off</p>
		</td>
		<td><p>
			Outputs disabled (robot in Disabled, brown-out, etc.)</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Orange</p>
		</td>
		<td><p>
			Autonomous Enabled</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Green</p>
		</td>
		<td><p>
			Teleop Enabled</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Red</p>
		</td>
		<td><p>
			Test Enabled</p>
		</td>
	</tr>
	<tr>
		<td rowspan="3"><p>
			RSL</p>
		</td>
		<td><p>
			Solid ON</p>
		</td>
		<td><p>
			Robot On and Disabled</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Blinking</p>
		</td>
		<td><p>
			Robot On and Enabled</p>
		</td>
	</tr>
	<tr>
		<td><p>
			Off</p>
		</td>
		<td><p>
			Robot Off, roboRIO not powered or RSL not wired properly</p>
		</td>
	</tr>
</table>

## Spark MAX

![](HardwareLights/SparkMAX.png)

## Talon FX (Falcon 500)

![](HardwareLights/TalonSRXandFalcon500.png)

