Idea: build a small indestructible drone that doesn't do too much damage and has decent T/W (around 3-4) to make initial testing easier. Smaller also helps signal-to-noise, because rotations will be faster (inertia is to the power of 2, prop moment arm only power of 1.)

## Requirements

- easily available
- T/W at least 3
- weight below 250gr, Update 18-12-2023: not achieved, around 400gr
- flight time doesnt really matter
- support telemetry feedback of crucial data (voltage mainly)
	- if no other live telemetry possible, then flight log readout should be very quick.
- ESC supports bi-directional DShot
	- BLHeli_32 (firmware version 32.7 or newer)
	- in principle BLHeli_S can be upgraded with BlueJay, but better to just get a 32bit controller with out-of-the-box support for BLHeli_32 for now.

### Models investigated:
- Tiny-whoops/trashcans: 30-40mm props. Super small, super light
	- too small for decent flight controllers/ESCs. Update 18-12-2023
- 3" racing quads: seem perfect. Some frames available for full size (30.5x30.5 FC stack, such as the Mateksys H743)
	- Are likely heavier than 250gr, closer to 350gr.
	- H743-SLIM V3 already available, running betaflight
- anything bigger would be too heavy

### Choice [[2023-06-13]]:
- 2x Frame: Ethix CineRat Carbon parts only. 39.95 https://droneshop.nl/ethix-cinerat 
- 8x Motors: 4100KV. 12.95 each https://droneshop.nl/emax-eco-1407-motor-4100kv
- 3x Props 2.1inch spoed: blue. 2.95 each https://droneshop.nl/gemfan-windancer-3028-durable-propellers
- 3x Props 3inch spoed: black. 3.50 each https://droneshop.nl/hqprop-durable-prop-3x3x3-propellers
- 1x ESC 4-in-1: 35A 6S BLheli_32. 64.95 https://droneshop.nl/aikon-ak32-v3-35a-2-6s-4in1-esc
- 2x Battery: 4S 100C 1300mAh. 20.50 each https://droneshop.nl/tattu-funfly-1300mah-148v-100c-4s-lipo-battery
Total: 308.8 Euro
