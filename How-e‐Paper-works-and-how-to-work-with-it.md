## How e-Paper Works
First, to clarify the terminology - e-Paper is the agreed upon term to describe various types of electrophoretic displays (displays composed of arrays of pixels that are colored particles suspended in clear oil which are manipulated with electric fields). The company famous for commercializing this technology is Eink. They have trademarked the name for their company and the EPDs they sell. Other companies sell similar products, but must use the term e-Paper instead of Eink.<br>

As a display type, e-Paper is unique. It presents some serious challenges (slow updates, reflective only), and some amazing benefits (high contrast, wide viewing angles and no energy needed to retain the image). Because of it's unique properties, the software (your software) which drives it also needs to be different from more common display software. There are two main types of interfaces to EPDs (electrophoretic displays): serial and parallel. The serial type have a built-in, low power microcontroller with its own memory. These are controlled by sending commands and data which trigger the on-glass MCU to redraw the display. The parallel panels (usually found in e-book readers) have a simpler digital state machine inside them and only contain memory for a single row of the display. They require the external MPU to control all aspects of display updates.<br>

### What's inside the glass?
EPDs are composed of arrays of tiny vertical cells of clear oil with small colored grains of charged particles (one color is positive, the other negative) suspended in them. The top of each cell (viewing side) has a transparent electrode and the bottom has a semi-transparent electrode. These 2 electrodes are connected to a strong positive and negative voltage source (15 to 28 Volts) controlled by a pair of transistors. When a voltage is applied to either side, the pigment grains with the opposite polarity move towards that side and the grains with the same polarity are repelled and move towards the other side. Changing the contents of the display requires 'pushing' the charged particles one way or the other to get the desired color. It takes a finite amount of time for the particles to move through the oil and they move slower in colder temperatures. You've probably seen e-Paper displays update with a pulsating or flashing between black and white. This is needed to ensure the known state of each pixel and to make use of inertia to get the particles moved fully into position. Care must also be taken to not push the particles more towards one color versus the other or a static charge can accumulate and cause the display to misbehave. The industry term for this is the "balance of charge". Pushing the pixels many times between fully black and white can clear this charge if needed. In other words, a charge imbalance is usually not a fatal situation for the display.<br>

### Working with serial (SPI) e-Paper controllers
There are 2 main vendors of SPI ePaper controllers: UltraChip and Solomon Systech. They do essentially the same job, but with slightly different commands and parameters. Care must be taken to ensure you're using the correct command set and parameters; wrong values can fry the EPD's power circuit. Choosing the wrong controller type can accidentally send commands which fry the panel too.<br>
These are the steps needed to change the contents of an EPD with a serial controller:<br>

- Wake up the e-paper controller from deep sleep (toggle the RESET signal)<br>
- Send a sequence of commands to initialize the controller (specific to the panel; settings like the display size and power values)<br>
- Send the pixels to the internal framebuffer(s) of the controller (from your local copy or generated on the fly)<br>
- Tell the controller the type of update to do (optionally send a lookup table or use a built-in one)<br>
- Tell the controller to run the update sequence<br>
- Wait for the controller to finish the update (monitor the BUSY signal)<br>
- Send the command to disable the power circuit and then send the sleep command to save power.<br>

### How is this accomplished with the bb_epaper library?
Here is a minimal "hello world" program which does all of the above:<br>

```
void main() {
 BBEPAPER bbep(EPD42_400x300); // instantiate the class with the panel type<br>
 bbep.initIO(PIN_DC, PIN_RST, PIN_BUSY, PIN_CS, MOSI, SCK, 4000000); // tell the library how the panel is connected<br>
 // The bb_epaper library functions automatically wake up the panel if it was in a sleeping state<br>
 bbep.fillScreen(BBEP_WHITE); // fill the display memory with white (no local copy of graphics)<br>
 bbep.setFont(FONT_16x16); // use the internal 16x16 font<br>
 bbep.setTextColor(BBEP_BLACK);<br>
 bbep.setCursor(0,0); // start at the top left of the display (native orientation)<br>
 bbep.println("Hello World"); // use the println() method to draw the text directly into the e-paper's framebuffer memory<br>
 bbep.refresh(REFRESH_FULL, true); // do a full refresh and wait for BUSY to go idle<br>
 bbep.sleep(LIGHT_SLEEP); // put the panel into light sleep mode (framebuffer RAM contents are retained)<br>
}
```
### EPD Internal Memory Format
The framebuffer inside the EPD controller consists of two planes of 1 bit per pixel static RAM. The memory layout/rotation can be changed with a configuration command. bb_epaper normally configures it as row-major order, MSB on the left. This means that the upper left pixel of the display is bit 7 (0x80) of the first byte of memory and that the bytes are oriented horizontally so that pixel 7,0 is bit 0 (0x01) of the first byte. These two planes of memory can be used for differential (aka partial) updates - only pushing on pixels which change when comparing the 'old' memory plane with the 'new'. They can also be used to form a 2-bit grayscale mode (4 unique colors). On the bb_epaper side, you can allocate one or two planes for working with both B/W and 3/4 color e-Paper displays. bb_epaper allows you to directly access and modify this memory, or use the built-in font and 2D graphics primitives to draw on it.<br>

### Full vs. Fast vs. Partial Updates
E-paper displays have a lot of complex physics happening under the covers. The process of changing the pixel color takes time and multiple passes. The mobility of the granules in the oil is also changed depending on the temperature and if they are in motion or at rest. Each pulse of the electric field pushes the granules on their path, but doesn't push them fully. They must be given multiple pushes to get to their extreme positions of maximum white or black. The 'full refresh' mode uses multiple passes of sending all of the pixels to their extreme white and black positions to increase their mobility in the oil, then the final step sets them to the color that you've chosen. The 'fast' version of this is available as a built-in feature on some displays. It's just an alternate LUT (look up table) of timings which reduces the number of full color swings. Finally, the 'partial' or differential refresh is where the old pixels are compared to the new pixels and electric charges are only applied to the pixels which changed color; all other pixels are left in their current state. They are given a shorter push in the direction of the new color without the full black/white flash. This results in updates that are much faster and less visually jarring. The compromise is that the pixels don't always reach their fully seated positions and 'ghosting' can appear after each update. Ghosting is the term used to describe pixels which haven't fully reached their desired colors, so you can see a hint of the previous image. It is recommended to do full updates after 10 or so partial updates to get the colors back to full contrast. The normal way to use the partial update feature is the have a 1-bit memory plane representing the old pixels and a 1-bit memory plane representing the new pixels. The average times for these different types of refreshes on black and white e-paper displays is usually on the order of 2.5 seconds for full refresh, 1.5 seconds for fast refresh and 300-600 milliseconds for partial refresh.<br>

### Troubleshooting
My FOSS work with ePaper (bb_epaper and FastEPD) is primarily aimed at making a difficult technology simpler. I can only do so much on the software side, some challenges exist because the EPD vendors don't make it easy for us. Here are some tips to help you avoid pulling your hair out:<br>
- Q: I set everything up correctly, but the panel doesn't update, what's going on?<br>A: There are many similar looking panels which are sold with both the UC and SS controllers AND variants of those controllers. Ensure you're using the correct settings for your specific panel.
- Q: The panel is updating, but I'm seeing 'snow' instead of the correct image.<br>A: Normal usage of bb_epaper keeps a copy of the pixels in your MCU/MPU memory and you must explicitly write them to the EPD before starting an update.
