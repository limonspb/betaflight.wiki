## Disclaimers
This draft outlines the future wing setup page. Please note that Betaflight (BF) code for wings and planes has been tested by only a limited number of users, and it is still in the early stages. By following this guide, you will act as a tester—an exciting opportunity to help refine this feature. Wear this badge with pride!

Most configurations are currently CLI-based, so setup and tuning are not yet user-friendly. While making a wing or plane fly is relatively easy, achieving optimal flight performance can be challenging. Fixed-wing tuning is similar to quads but involves numerous additional parameters unique to wings.

**Disclaimer:** Perform all setup and tuning at your own risk. Familiarity with standard Betaflight configurations is assumed.  
This guide does **not** cover topics such as Ports, Modes, VTX tables, OSD, RC link presets, receiver binding, board alignment, minimum angle settings, GPS connection, etc. It focuses exclusively on wing-specific setup.

## Flashing
Flash your flight controller with the appropriate target. Select Betaflight 4.6, enabling the "Wing" and "Servos" options. Choose your radio protocol and motor protocol as usual. For ESCs that do not support DSHOT, select the appropriate alternative.  
![image](https://github.com/user-attachments/assets/6382c0f4-061a-4e48-81dc-4ba05ef22987)

## Selecting the Proper Mixer
Open the Motors tab and choose the appropriate mixer: Flying Wing, Airplane, or Custom Airplane Mixer (for configurations like differential thrust).  
![image](https://github.com/user-attachments/assets/73d388e2-5c39-4e00-b28a-29da0548623e)

## Remapping Motors to Servos
If your flight controller (FC) is wing-specific, servo outputs are likely preconfigured. For multirotor-specific FCs, you must remap motor outputs to servos using the CLI `resource` command. This process informs the FC about where the ESC signal wires (for motors) and servo signal wires are connected.  

### Notes:
- **Recommended:** Leave Motor 1 and Motor 2 as motors.  
- **Remapping Guide:** https://betaflight.com/docs/wiki/guides/current/resource-remapping  
- For two-servo wings, remap Motor 3 and Motor 4 to Servo 1 and Servo 2, respectively.  
- For airplanes requiring more outputs, remapping Motor 2 to a servo might be possible but often involves additional CLI commands for DMA and timers.  

You can also repurpose free UART ports for servos, but this depends on the FC's capabilities.

## Custom Airplane Mixer CLI Commands
For unconventional planes, such as those with differential thrust, use the `mmix` and `smix` commands as described here:  
https://betaflight.com/docs/development/mixer

## Verifying Servo Order and Direction
Ensure servos respond correctly:
- Roll: Stick movement corresponds to roll servo motion.
- Pitch: Stick movement corresponds to pitch servo motion.
- Yaw: Stick movement corresponds to yaw servo motion (if applicable).  

### Adjustments:
- If servo order is incorrect, remap servos in the CLI.
- If direction is incorrect, open the Servos tab and use the "Rate and Direction" column to invert directions.  
You can also reduce servo throws here if 100% is excessive.

## Differential Thrust
Enable differential thrust in the CLI:  
