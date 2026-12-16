# ANT-4 offline simulator

Unzip the folder and open [setup.html](setup.html) for the multi-scale simulator or [index.html](index.html) for the single weighing bench in Chrome or Edge. Keep both HTML files together. Each page runs locally and has an independent session. Switching pages does not transfer settings, weights or tickets.

## Load up to four scales

Drag a test weight onto a scale or select the scale and tap a weight. Keep adding weights to stack them. Drag a placed weight to another scale, drag it back to the tray or tap it to remove it. Unload clears the physical load while retaining tare. Exact load replaces the stack.

One ANT-4 samples four inputs. Scale 2 feeds only LC2. Press CELLS to see all four readings. Independent mode shows the selected scale and remembers its tare. Combined mode adds the loads. The top number is applied mass. The lower number shows the selected independent reading or the individual gross contribution. Hidden platforms contribute zero until reconnected. Reset all and calibration practice clear every load. Calibration practice starts in combined mode.

## Try a weigh-in

On the weighing bench, press TARE with the 2 kg container in place. Add 5 kg and watch the digits climb. Filter 6 on four inputs takes about 0.5 seconds to reach 90% of the step, then STABLE after the reading holds. Press PRINT. The ticket shows 7 kg gross, 2 kg tare and 5 kg net. Save CSV before resetting or closing the page. The screen layout follows the indicator: dark header, large digits, capacity line and the five soft keys.

## Explore the firmware

Open [setup.html](setup.html). The platform starts calibrated. Apply 2 kg, press TARE and then apply 7 kg total. Send READ on RS485 to see the 5 kg net reply. For RS232, select PC commands in F6 first.

- Hold CELLS for 1.5 seconds to open setup. The demo PIN is 1234. Use TARE and CLEAR for up and down, ZERO and PRINT for left and right, and CELLS to confirm.
- Choose Calibration practice for a raw sensor. With no load it reads about 2 kg. Use the physical weight calibration wizard in F2 or press Reset to return to the calibrated demo.
- After empty capture, type the marked mass under **Known calibration weight** and select **Use weight**. The 15 kg value is editable. For a 30 kg platform the final point must be at least 15 kg. For example, enter 20.5, then place 20 kg and 0.5 kg on the platform. Press CELLS to capture and again to save the result. Exact load can also place a matching reference. With several points, enter the total load at each step in increasing order.
- Start a guided tour to reset to a known configuration. Back replays earlier steps. The overload tour applies 33 kg to the virtual 30 kg scale.
- Reset clears the demo settings, input states and terminal log. The two pages do not control physical equipment.

The simulator illustrates operation. It cannot establish physical accuracy, speed, analog voltage, electrical communication timing or certification.

## Guided scenarios

Select a scenario, then use Play to run it automatically or Start to advance step by step. Pause stops automatic advancement after the current action. Back replays earlier steps. Starting a tour resets all platforms. Choose a weigh-in, tank filling, overload recovery, a 4-20 mA check or PLC readings.

## Terminal and analog meter

Choose a port and click an example to fill the input, then press Send. RS485 and RS232 use the firmware's serial parser. The CANopen and Ethernet options are offline read previews based on the selected scale's ACT4 RALL reply in kg. Use the default RS485 settings for those examples.

- CANopen simulates node 10. Read gross or net through SDO or use TPDO1 for both weights. Each reading is a signed 32-bit integer in hundredths of a kilogram, least significant byte first.
- Ethernet simulates Modbus TCP unit 1. Function 03 reads holding registers 0 through 3 in gross, net order. Each pair represents a signed 32-bit weight in hundredths of a kilogram, most significant byte first.
- The analog meter converts the commanded 16-bit DAC word to volts or milliamps. On a 30 kg scale at 15 kg, expect about 5 V on 0-10 V or 12 mA on 4-20 mA. Range changes reset trim. Controls use the demo PIN and default layout.

The preview does not connect to a physical CAN adapter, PLC, network or meter.
