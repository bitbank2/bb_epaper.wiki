## Public API
The BBEPAPER class exposes the methods described below. One challenge to document each method is the behavior when working with a backing buffer (local copy of the graphics in RAM) versus working without one (aka Bufferless).<br>

```C
{
  public:
    BBEPAPER(int iPanel);
    void setAddrWindow(int x, int y, int w, int h);
#ifdef ARDUINO
    void initIO(int iDC, int iReset, int iBusy, int iCS = SS, int iMOSI = MOSI, int iSCLK = SCK, uint32_t u32Speed = 8000000);
#else
    void initIO(int iDC, int iReset, int iBusy, int iCS, int iSPIChannel, uint32_t u32Speed = 8000000);
#endif
    int writePlane(int iPlane = PLANE_DUPLICATE);
    void startWrite(int iPlane);
    void writeData(uint8_t *pData, int iLen);
    void writeCmd(uint8_t u8Cmd);
    int refresh(int iMode, bool bWait = true);
    void setBuffer(uint8_t *pBuffer);
    int allocBuffer(void);
    void * getBuffer(void);
    void freeBuffer(void);
    uint32_t capabilities();
    void setRotation(int iAngle);
    int getRotation(void);
    void fillScreen(int iColor, int iPlane = PLANE_DUPLICATE);
    void drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color);
    void fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color);
    void setTextWrap(bool bWrap);
    void setTextColor(int iFG, int iBG = -1);
    void setCursor(int x, int y);
    int loadBMP(const uint8_t *pBMP, int x, int y, int iFG, int iBG);
    int loadBMP3(const uint8_t *pBMP, int x, int y);
    int loadG5Image(const uint8_t *pG5, int x, int y, int iFG, int iBG);
    void setFont(int iFont);
    void setFont(const void *pFont);
    void drawLine(int x1, int y1, int x2, int y2, int iColor);
    void drawPixel(int16_t x, int16_t y, uint8_t color);
    int16_t getCursorX(void);
    int16_t getCursorY(void);
    void getTextBounds(const char *string, int16_t x, int16_t y, int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h);
#ifdef ARDUINO
    void getTextBounds(const String &str, int16_t x, int16_t y, int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h);
#endif
    int dataTime();
    int opTime();
    int16_t height(void);
    int16_t width(void);
    void drawCircle(int32_t x, int32_t y, int32_t r, uint32_t color);
    void fillCircle(int32_t x, int32_t y, int32_t r, uint32_t color);
    void drawEllipse(int16_t x, int16_t y, int32_t rx, int32_t ry, uint16_t color);
    void fillEllipse(int16_t x, int16_t y, int32_t rx, int32_t ry, uint16_t color);
    void sleep(int bDeep);
    void wait(bool bQuick = false);
    void drawString(const char *pText, int x, int y);
    void setPlane(int iPlane);
    int getPlane(void);
    int getChip(void);
    void drawSprite(const uint8_t *pSprite, int cx, int cy, int iPitch, int x, int y, uint8_t iColor);    
#ifdef _LINUX_
    void print(const char *pString);
    void println(const char *pString);
    void print(int, int);
    void println(int, int);
    void print(const string &);
    void println(const string &);
    size_t write(uint8_t ucChar);
    void delayMicroseconds(int iTime);
#else
#ifndef __AVR__
    using Print::write;
    virtual size_t write(uint8_t);
#endif // __AVR__
#endif // _LINUX_

  private:
    BBEPDISP _bbep;
}; // class BBEPAPER
```

The class is a C++ wrapper of C code which does all of the actual work. The BBEPDISP structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
Instantiating the class requires passing it a valid e-paper panel type. See bb_epaper.h for a list of supported panels.
<br>
**initIO()**<br>
There are two versions of the initIO() method - one for Arduino and the other for Linux/RPI. The library needs 4 GPIO lines (CS, D/C, RESET and BUSY), along with an SPI instance in order to control the e-paper panels.<br>
<br>
**writePlane(int iPlane)**<br>
This method writes your copy of the image plane(s) to the e-paper display memory (from your local framebuffer). With e-paper, sending the pixels to the display doesn't imply that they will be displayed. A call to refresh() is needed to show them. This method can send either one of the two planes, duplicate one, or send both. See the PLANE options for how. When working without a local framebuffer, this method will do nothing.<br>
<br>
**startWrite(int iPlane)**<br>
This method tells the e-paper controller to expect pixel data in the near future and when it arrives, to write it to the given plane. This method only accepts PLANE_0 and PLANE_1 as parameters. This method is for expert users who want more control of how data is formatted and sent to the display.<br>
<br>
**writeData(uint8_t *pData, int iLen)**<br>
This method writes raw pixel data to the memory of the e-paper panel. The startWrite() method tells the controller which plane is being written. This method is for expert users who want more control of how data is formatted and sent to the display.<br>
<br>
**writeCmd(uint8_t cmd)**<br>
This method writes a single byte command to the e-paper panel. This method is for expert users who want more control of how data is formatted and sent to the display.<br>
<br>
**refresh(int iMode, bool bWait = true)**<br>
This method causes the epaper display to refresh with the data in its memory. The mode can be one of three values: REFRESH_FULL, REFRESH_FAST and REFRESH_PARTIAL. Full refresh is where there is a series of white/black flashes of the whole display and can last several seconds. Fast refresh is a feature of some panels which reduces the number of cycles of flashing. Finally, partial refresh is faster and just updates the pixels which changed (only available on B/W panels). It is advisable to do a full refresh after a number of partial refreshes so that the colored particles don't accumulate a charge and become stuck. The final parameter allows you to optionally wait for the operation to complete (tests the BUSY signal line).<br>
<br>
    void setBuffer(uint8_t *pBuffer);
    int allocBuffer(void);
    void * getBuffer(void);
    void freeBuffer(void);

## How to...work with e-paper<br>
As a display type, e-paper is unique. It presents some serious challenges (slow updates), and some amazing benefits (high contrast, wide viewing angles and no energy needed to retain the image). Because of it's uniqueness, the software which drives it also needs to be unique. Here are the basic steps needed to work with e-paper:<br>
- Wake up the e-paper controller from deep sleep (toggle RESET signal)<br>
- Send a sequence of commands to initialize the controller (specific to the panel it's controlling)<br>
- Transmit the pixels to the internal framebuffer of the controller (from your local copy or directly generated)<br>
- Tell the controller the type of update to do (optionally send a lookup table)<br>
- Tell the controller to initiate the update<br>
- Wait for the controller to finish the update (monitor the BUSY signal)<br>
- Tell the e-paper controller to sleep<br>
<br>
How do we accomplish this with the bb-epaper library?<br>
Here is a minimal "hello world" program which does all of the above:<br>

```
 BBEPAPER bbep(EPD42_400x300); // instantiate the class with the panel type
 bbep.initIO(PIN_DC, PIN_RST, PIN_BUSY, PIN_CS, MOSI, SCK, 4000000); // tell the library how the panel is connected
 // The bb_epaper library functions automatically wake up the panel if it was in a sleeping state
 bbep.fillScreen(BBEP_WHITE); // fill the display memory with white (no local copy of graphics)
 bbep.setFont(FONT_16x16); // use the internal 16x16 font
 bbep.setTextColor(BBEP_BLACK);
 bbep.setCursor(0,0); // start at the top left of the display (native orientation)
 bbep.println("Hello World"); // use the println() method to draw the text directly into the e-paper's framebuffer memory
 bbep.refresh(REFRESH_FULL, true); // do a full refresh and wait for BUSY to go idle
 bbep.sleep(DEEP_SLEEP); // put the panel into deep sleep mode (framebuffer RAM is retained)
```

## Internal Memory Format<br>
The RAM framebuffer (on the MCU side) consists of one or two planes of 1-bit per pixel image memory. Two planes will be allocated when working with both B/W and 3/4 color e-paper displays. The reason B/W displays need 2 memory buffers is to support partial updates. The memory is laid out in the same way as the e-paper's internal framebuffer: each row of pixels has horizontal bytes with the MSB on the left. In other words, pixel 0,0 is bit 7 of byte 0, while pixel 1,0 is bit 6 of byte 0. The upper left corner of the native orientation of the display is 0,0. E-paper displays such as the 2.9" 128x296 are native portrait orientation (tall). You can normally tell where row 0 of the display is based on the chip position (usually covered with a white rubber protector).<br>

To be continued...