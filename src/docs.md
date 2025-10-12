---
title: Documentation
layout: base.njk
---

# Documentation

Complete guide to designing, building, and using your OpenTouch Gloves.

---

## Design Your Custom Glove

Use our jupyter notebook to make a custom design for your own hand: [instructions and repository](https://github.com/devinmur29/fpcb-glove-design).

Details of the design algorithm are in our [paper](https://dl.acm.org/doi/10.1145/3706599.3720147)

<video autoplay muted loop playsinline>
  <source src="../assets/automated.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

---

## Order Components

### Readout Circuit

The OpenTouch Gloves use a zero-potential scanning readout circuit (shown to [reduce cross talk](https://www.sciencedirect.com/science/article/abs/pii/S0924424798002040) between electrodes in resistive sensing arrays). You can order the circuits fully assembled (minus the header pins) from JLCPCB. 

1. Head to [JLCPCB](https://jlcpcb.com/) and upload the gerber file: ([download](assets/16x16Feather.zip))

![add gerber](assets/add_gerber.png)

2. Enter the number of boards you'd like to order under "PCB Qty" (you need one for each glove). 

3. The other default settings are fine. Scroll down to PCB Assembly. And select "Standard" for PCBA type and "Both sides' for assembly side

![assembly](assets/pcb_assembly.png)

4. Select desired build time and click "Next"

5. Upload the Bill of Materials  (BOM) ([download](assets/bom.csv)) and Component Placement (CPL) ([download](assets/positions.csv)) files

![bom](assets/bom_cpl.png)

6. Review the matched parts, making sure all are selected and none are in shortfall. 

If any parts are in shortfall, you can either order them to your parts library (so that you may order the board when the components are in stock) or order them to your address and solder them yourself.  To add shortfall components to your part library, click the Search icon in the Matched Part Detail of the shortfall part.

A window will show up with a list of parts matching the shortfall. Check that the first part patches the description, and click on it.

![shortfall](assets/shortfall.png)

Change the QTY to the desired number of components (at least covering what is in shortfall, but you can always order more to be safe) and preorder.

![preorder](assets/preorder.png)

7. Click "next" on component placements, and on the quote and order tab select "Sensor/Controller/Precision Instrument -> Pressure Sensors" for the product description. Click save to cart and complete order. 

![complete](assets/complete_order.png)

### Flexible Printed Circuit Board (FPCB) Electrodes

The gloves use flexible PCBs (FPCBs) to route sensing electrodes along the contour of the hand. **Two FPCBs are required per glove**—one for the **top array** and one for the **bottom array**.
You must **place two separate orders**: one for the top PCB and one for the bottom PCB.

Our reference designs are available in **large** and **small** sizes, or you can create your own using the design tool above.
We recommend using the [PCBWay Flex PCB Instant Quote Tool](https://www.pcbway.com/flexible.aspx) to manufacture both top and bottom boards.

#### Order the Top PCB

1. Open the Flex PCB Instant Quote Tool.
2. Enter the manufacturing details for your size:

   * **Large:** [download details (PDF)](assets/large_pcb_top_details.pdf)
   * **Small:** [download details (PDF)](assets/small_pcb_top_details.pdf)
     *(Follow the "Special Request" instructions exactly as listed in the PDF.)*
3. **Quantity tip:** The number you select equals the number of final sensors you'll have. For example, ordering **2 top PCBs** yields enough for **2 sensors** (one glove pair).
   ![Specify details](assets/specify_details.png)
4. If you want ready-to-use PCBs, add **assembly service**. For top PCBs, **components are assembled on the bottom side**.
   ![Assembly](assets/assembly.png)
5. Click **Calculate**, select your shipping speed, and save the order to your cart.
   ![Save to cart](assets/calculate.png)
6. Upload the required files for your chosen size:

   * **Gerbers:** [Large](assets/Large_FPCB_Top_Gerbers.zip) | [Small](assets/Small_FPCB_Top_Gerbers.zip)
   * **BOM:** [Download](assets/flex_bom.xlsx)
   * **Centroid:** [Large](assets/large_top.pos) | [Small](assets/small_top.pos)
     ![Upload files](assets/upload_files.png)
7. Once all files are uploaded, click **Submit Order Now**.

#### Order the Bottom PCB

Repeat the same process, but with **bottom PCB details and files**:

* **Manufacturing details:** [Large](assets/large_pcb_bot_details.pdf) | [Small](assets/small_pcb_bot_details.pdf)
* **Assembly side:** **Top**
* **Gerbers:** [Large](assets/Large_FPCB_Bot_Gerbers.zip) | [Small](assets/Small_FPCB_Bot_Gerbers.zip)
* **BOM:** [Download](assets/flex_bom.xlsx)
* **Centroid:** [Large](assets/large_back.pos) | [Small](assets/small_bot.pos)

### Other Materials for Assembly

For the readout circuit:

* [Adafruit Huzzah ESP32 Feather Board](https://www.digikey.com/en/products/detail/adafruit-industries-llc/3591/8119805?gclsrc=aw.ds&gad_source=1&gad_campaignid=20243136172&gbraid=0AAAAADrbLlgIO8C_ilnVVgWgsCbx8uOy1&gclid=CjwKCAjwwNbEBhBpEiwAFYLtGMsl5UhCbYTguXWj6P3x7uX0yz5KJd8kKBPR7fHwGWJzBXyPuz6oORoCrzEQAvD_BwE) - If operating wirelessly, two are needed per one glove.
* [2.54 mm header pins](https://www.amazon.com/2-54mm-Stright-Female-Single-Connector/dp/B0DYYL6CQF?gQT=1) (for connecting to the ESP32 Microcontroller)
* [0.5 mm Pitch Flex Cables (16-pin)](https://www.amazon.com/dp/B07RY9QZ4Q) (for connecting to the sensor. 2 needed per glove.)
* [PLA Filament](https://www.matterhackers.com/store/l/pro-series-pla/sk/MY6C8H7E) (for printing the circuit enclosure)
* [Velcro Wrist Strap](https://www.amazon.com/VELCRO-Brand-ONE-WRAP-Double-Sided-Multi-Purpose/dp/B00JWU77N2/ref=sr_1_11?crid=1D6ZL1G7ND6Z5&dib=eyJ2IjoiMSJ9.-ycYKzOndCCCo7OcaxsPn6GhyrddOLFoIcQyazfgWO7SVIA75XHtZBpQGx_JMi4wTVHZvnfa0gvC0lsRa9C2P4y6aCsHLD4FUdbySjZDON7TTznO8knROgZEPL1bII_-4wLK7bIxW_SzHMWVUY2ktHyXhrBMDMYBo70kYNMIoJJg82pmGvEUe3tB90TKeoABJuoY0-JS69h-A6MigTCtb3Z2ZdEwhlvzsE8bxezqwRPE-a1_edVr-PMw7uje8zeTHjqd_-KnGX8ApM-3Q9KCpZ_BygR95a3yvVvYuPOeExY.F-Git40A0vEgHGfnzXMoIRJ3LJ_HachBhDROv_GkK2o&dib_tag=se&keywords=amazon%2Bvelcro%2Broll&qid=1754663856&sprefix=amazon%2Bvelcro%2Broll%2Caps%2C102&sr=8-11&th=1) (one per glove)
* [3.7v LiPo Batteries](https://www.mouser.com/ProductDetail/Adafruit/1578?qs=GURawfaeGuBBv%2Fo5AsyERQ%3D%3D) (one per glove)

For the sensor:
* [Adhesive-Backed Silicone Rubber (McMaster 9010K51)](https://www.mcmaster.com/catalog/131/4075/9010K51). A 24" x 24" sheet makes about 4 sensors (two pairs of gloves)
* [Pressure-sensitive Conductive Sheet (Velostat)](https://www.testequity.com/product/105ST1704-1704-36X150?gad_source=1&gad_campaignid=15361162544&gbraid=0AAAAACbfxe3enEdoGNHWxGsmpIO1VT7L9&gclid=CjwKCAjwwNbEBhBpEiwAFYLtGLfEWRpY1I3_rKat3TOYgGDo0PvJwmjR_XOuapeyblOQraFduUomABoC7JEQAvD_BwE)
* [Anti-slip Gloves](https://www.amazon.com/dp/B092HM55SQ?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)
* [Super Glue](https://www.amazon.com/GH1200-Brush-Applicator-Nozzle-Cyanoacrylate/dp/B0D9SR1XNP/ref=sr_1_3?dib=eyJ2IjoiMSJ9.XOjNPA5U1xDtBJUZWk7DHXejkpRsMFpxCZxejko5J5Tjvt_lrNILVLFK5RsFqUpz4QOA_ex2JyfQAYZJL-kKh9f3UIBBF4qseMsiLeo3JbH5UcLUeDwVSA2y3jMWUKmXs42pgt-5_zETAYzSXW7lBNhx_giOEf0A9kZz1F1MKeW-S_FHVVE_SFYUwWfsyemD0vOR9w5VDMar2zsSOmmtOpC6IoHWzX90ZB7kvMe8gFY.Bf2M33syK1qe436yDlzgt2DI8hMu6ps5K2PSACJ_9cw&dib_tag=se&hvadid=548236050385&hvdev=c&hvexpln=0&hvlocphy=9002000&hvnetw=g&hvocijid=14014353149079918094--&hvqmt=e&hvrand=14014353149079918094&hvtargid=kwd-1183129925929&hydadcr=29474_10168008&keywords=super+glue+on+amazon&mcid=14a6ea32bba73e9387210ce40e1804f5&qid=1754664474&sr=8-3)

---

## Manufacturing + Assembly Guide

Before starting, make sure you've completed the ordering steps above to obtain all required materials. A visual overview of the necessary materials is shown below:

![manufacturing](assets/manufacturing.png)

To build the gloves, you will need access to:

* A **laser cutter** (CO₂ recommended)
* A **3D printer** (PLA filament recommended)

If you do not have access to these tools, you may use external vendors. We provide examples for laser cutting and 3D printing in the relevant sections below.

### Step 1: Laser Cut Supporting Layers

<video autoplay muted loop playsinline>
  <source src="../assets/LaserCut.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

You will cut **two adhesive-backed silicone rubber layers** and **one Velostat layer**.

If you don't have a laser cutter, you can outsource the job to:

* [SendCutSend (rubbers/plastics)](https://www.sendcutsend.com)
* [Ponoko (small-scale fabrication)](https://www.ponoko.com)

**Instructions:**

1. Download the appropriate SVG outline:

   * [Small Glove Cut](assets/smallGloveCut.svg)
   * [Large Glove Cut](assets/largeGloveCut.svg)

2. Open the SVG in your laser cutter software. Ensure the document units are set to **millimeters (mm)**. Verify the dimensions:

   * Small outline height: **178.17 mm**
   * Large outline height: **209.75 mm**

   ![check dimensions](assets/checkdims.png)

3. Refer to [`lasercutting.txt`](assets/lasercutting.txt) for recommended **power, speed, and frequency settings**.

4. Cut the following:

   * **Two silicone rubber layers:**

     * One in the default orientation
     * One mirrored horizontally
   * **One Velostat layer**

### Step 2: 3D Print Enclosure and Alignment Guide

![housing img](assets/housing_prusa.png)

If you don't have a 3d printer, you can outsource the job to [Xometry](https://www.xometry.com/capabilities/3d-printing-service/pla/)

**Instructions:**

1. Download the STL files:

   * Enclosure (both files needed): [Top](assets/pcbhousingtop.stl), [Bottom](assets/pcbhousingbottom.stl)
   * Alignment guide (choose the one for your size): [Large](assets/largeGloveNestSized.stl), [Small](assets/gloveSmallNestSized.stl)

2. Print using **PLA filament**.

   * Add supports (automatic painting for overhang > 25%  is sufficient).

### Step 3: Align Sensor Layers and Attach Cables

⚠️ This is the **most delicate step**. Work carefully to avoid damaging the layers.

**Instructions:**

1. Place one **silicone rubber PCB layer** (adhesive side up) into the alignment nest.

   * Remove adhesive backing.
   * Place the Velostat layer on top and press along the edges.
   * Remove the two-layer stack from the nest.

2. Flip the nest over. Place the **second PCB layer** adhesive side up.

   * Remove adhesive backing.
   * Place the two-layer stack (from step 1) on top, Velostat side down.
   * Press edges to seal. Remove the three-layer stack.

3. Place an adhesive-backed silicone rubber layer into the nest, adhesive side up.

   * Remove backing.
   * Place the three-layer stack on top. Press edges to seal. Remove four-layer stack.

4. Flip the nest. Place the **second silicone rubber layer** adhesive side up.

   * Remove backing.
   * Place the four-layer stack PCB side down. Press edges to seal. Remove the final **five-layer sensor assembly**.

5. Locate the flex connectors on the top and bottom sensor layers.

   * Gently flip them up, insert a flex cable into each connector, then flip down to lock.

### Step 4: Glue Sensor into Glove

**Instructions:**

1. Turn the glove **inside out** and wear it, with the grippy side touching your palm.
2. Place the sensor on the table in the same orientation as your hand. You can verify the orientation by placing the hand wearing the glove onto the sensor and making sure the thumbs and pinky fingers touch.
3. Apply **super glue** to the **tips of each sensor finger**.

   * Touch the glove fingertips to the glued sensor tips.
   * Hold in place for ~45 seconds.
4. Remove the glove, then flip it inside out again so that the sensor is now inside.

### Step 5: Connect Glove to Readout Circuit

**Instructions:**

1. Solder the female header pins onto the **same side of the readout circuit** that contains the flex cable connectors.

   * Insert the Adafruit Feather ESP32 microcontroller into the headers, aligning with the **back pins** (some pins on USB port side will hang free - this is expected).

2. Place the glove **grippy side up** on the table.

3. Thread each flex cable through the corresponding slots in the 3D-printed enclosure.

4. Connect the flex cables to the readout circuit's flex connectors.

5. Fit the readout circuit firmly into the enclosure base and close the lid.

6. Flip the enclosure over and thread a **Velcro armband** through the bottom slots for secure attachment.

---

## Recording Data

Before recording with your gloves, you'll need to:

1. Install the required software and firmware.
2. Upload firmware to your microcontrollers.
3. Configure the devices using the backend and GUI tools.

### 🚀 Quick Start (For Pre-Assembled Gloves)

If you already have a working set of gloves (you did not build them yourself), you can **skip straight to recording**:

1. Clone and install [WiReSensBackend](https://github.com/devinmur29/WiReSensBackend).
2. Plug the **receiver microcontroller** into your laptop and power the **transmitter microcontroller** (the one connected to the glove) either with a LiPo battery or by plugging it into a power source via USB cable.
3. Activate your Python environment.
4. Run port detection:

   ```bash
   python autoDetectPort.py [--small] [--left] [--right]
   ```

   * `--small` = if using small gloves
   * `--left` / `--right` = if recording from only one glove
5. If successful, you'll see:

   ```
   ✅ Success: Config file used and ports discovered.
   ```
6. Start recording:

   ```bash
   python recordOnly.py [--small] [--left] [--right]
   ```

👉 That's it! You're ready to record.
👉 If you want to calibrate your gloves or use the Web GUI, continue with the sections below.

### Install Software

Follow the installation instructions from the following repositories:

* **[WiSensToolkit](https://github.com/devinmur29/WiSensToolkit/tree/main):** Firmware for the microcontrollers
* **[WiReSensBackend](https://github.com/devinmur29/WiReSensBackend):** Python library for interfacing with sensors
* **[WiReSensWeb](https://github.com/devinmur29/WiReSensWeb) (Optional):** Real-time visualizer and GUI.

  * Use it online at [https://wi-re-sens-web.vercel.app/](https://wi-re-sens-web.vercel.app/)
  * Or set it up locally for offline access.

### Upload Firmware

*(skip if gloves already shipped pre-flashed)*

#### Transmitter vs. Receiver

* **Transmitter:** ESP32 connected to the readout circuit and glove sensor via flex cables.
* **Receiver:** Standalone ESP32 that receives wireless data from the transmitter and forwards it to your laptop.

👉 If using **ESP-NOW (recommended: fastest, longest range, most portable)**, upload firmware to **both** transmitter and receiver.
👉 If using **USB-Serial, WiFi, or Bluetooth**, upload firmware to the **transmitter only**.

#### Upload Receiver Firmware

1. Connect an ESP32 (receiver) to your laptop via USB.
2. In VSCode, open the **WiSensToolkit** folder.

   * Set the serial port: `Ctrl + Shift + P` → search for `pioarduino: set project port` → select the port (e.g., *CP210x USB to UART Bridge*).
     ![select port 1](assets/setport1.png)
     ![select port 2](assets/setport2.png)
3. Open `platformio.ini` and set:

   ```
   build_src_filter = +<espReceive.cpp> -<scanArray.cpp> -<noCalibrate.cpp>
   ```
4. Upload with `pioarduino: Upload and monitor`.
   ![upload](assets/uploadFirmware.png)
5. In the serial monitor, copy the receiver's MAC address and convert each hex pair to decimal (use [this converter](https://www.rapidtables.com/convert/number/hex-to-decimal.html)).
   Example: `14:2b:2f:ca:6b:80` → `20:43:47:202:107:128`
   ![mac](assets/macAddress.png)
6. Disconnect the receiver.

#### Upload Transmitter Firmware

1. Connect the ESP32 attached to the glove readout circuit.
2. In `platformio.ini`, set:

   ```
   build_src_filter = -<espReceive.cpp> -<scanArray.cpp> +<noCalibrate.cpp>
   ```
3. Upload with the same steps as the receiver.

### Configure Transmitter

Configuration uses **WiReSensBackend** and the **Web GUI**:

1. Keep the transmitter connected via USB.

   * Start the backend:

     ```bash
     python startBackend.py
     ```
   * Open the GUI: [https://wi-re-sens-web.vercel.app/](https://wi-re-sens-web.vercel.app/) (or `localhost:3000` if local).
2. In the GUI, click **Load Config** and select the JSON file from the backend's `configs` folder (e.g., `oneGloveTransmitter{Left|Right}.json`).
   ![load config](./assets/loadConfig.png)
3. Click the **Wireless Comms (🛜)** button and paste the converted decimal MAC address from the receiver step. Save settings.
   ![mac address](./assets/macAddressnew.png)
4. Open the **Device Panel → Edit Device**, set the serial port to the transmitter's port, and click **Program Device**.
   ![program device](./assets/programDevice.png)
5. The transmitter can now run on USB or a LiPo battery.

### Recording via Web GUI

1. Connect the **receiver** to your laptop.
2. Load the receiver config JSON (e.g., `oneGloveSerialReceiver{Left|Right}{Large|Small}.json`).
3. In the device panel, set the receiver's serial port and click **Program Device**.
4. Click **Record** in the GUI.

### Calibrating the Gloves

1. Ensure both transmitter and receiver are plugged in.
2. Install the **Serial Monitor** extension for VSCode.
   ![serial monitor](./assets/serialmonitor.png)
3. In the GUI, switch to **Default Visualization** and start recording to see glove signals.
4. In the serial monitor, connect to the **transmitter's port** at **250000 baud**.
   ![serial settings](./assets/serialsettings.png)
5. **Noise Calibration:**

   * Type `noise` and press Enter.
   * Wait 1 min (no pressure needed). You'll see "finished noise calibration" when done.
6. **Sensitivity Calibration:**

   * Type `mins` and press Enter.
   * Apply max pressure to every area of the glove until signals saturate (≈5 min).
   * Type `stopMins` when finished.
7. Reset the transmitter (button press or unplug/replug). Data is now calibrated.

### Recording via Backend (Headless)

1. In **WiReSensBackend**, activate your Python environment.
2. With receiver microcontrollers connected to your laptop and transmitter microcontrollers powered, run port detection:

   ```bash
   python autoDetectPort.py [--small] [--left] [--right]
   ```

   * `--small` = using small gloves
   * `--left` / `--right` = only record one glove
   * Success message:

     ```
     ✅ Success: Config file used and ports discovered.
     ```
3. Record:

   ```bash
   python recordOnly.py [--small] [--left] [--right]
   ```

### Creating MP4 Videos of Tactile Recordings

The script `createViz.py` generates an MP4 visualization of tactile recordings from one or both glove HDF5 files.

#### Usage

```bash
python createViz.py [--left_h5 LEFT_FILE] [--right_h5 RIGHT_FILE] [--small] [--output OUTPUT_FILE]
```

#### Arguments

* `--left_h5 <path>`
  Path to the HDF5 file for the **left glove**.
  Example: `--left_h5 recordings/left_glove.hdf5`

* `--right_h5 <path>`
  Path to the HDF5 file for the **right glove**.
  Example: `--right_h5 recordings/right_glove.hdf5`

* `--small`
  Use the **smaller glove SVG visualization** instead of the default large glove.
  Example: `--small`

* `--output <filename>`
  Name of the output MP4 file (default: `tactile_overlay_cuda.mp4`).
  Example: `--output my_tactile_video.mp4`

#### Requirements

* You must provide **at least one** of `--left_h5` or `--right_h5`.

#### Example Commands

1. Visualize the left glove only:

   ```bash
   python createViz.py --left_h5 data/left.hdf5
   ```

2. Visualize both gloves and save to a custom file:

   ```bash
   python createViz.py --left_h5 recordings/left.hdf5 --right_h5 recordings/right.hdf5 --output both_gloves.mp4
   ```

3. Use the smaller glove visualization:

   ```bash
   python createViz.py --right_h5 recordings/right.hdf5 --small
   ```
