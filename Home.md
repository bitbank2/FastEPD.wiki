## Public API
The BBEPDIY class exposes the methods detailed below.<br>
This is the entire class definition for BBEPDIY:<br>

```C
class BBEPDIY {
  public:
    BBEPDIY() {memset(&_state, 0, sizeof(_state)); _state.iFont = FONT_8x8; _state.iFG = BBEP_BLACK;}
    int initPanel(int iPanelType);
    int initCustomPanel(BBPANELDEF *pPanel, BBPANELPROCS *pProcs);
    int setPanelSize(int width, int height);
    int setMode(int iMode); // set graphics mode
    uint8_t *previousBuffer(void) { return _state.pPrevious;}
    uint8_t *currentBuffer(void) { return _state.pCurrent;}
    int einkPower(int bOn);
    int fullUpdate(bool bFast = false, bool bKeepOn = false, BBEPRECT *pRect = NULL);
    int partialUpdate(bool bKeepOn, int iStartRow = 0, int iEndRow = 2047);
    int setRotation(int iAngle);
    int getRotation(void) { return _state.rotation;}
    void backupPlane(void);
    void drawRoundRect(int x, int y, int w, int h, int r, uint8_t color);
    void fillRoundRect(int x, int y, int w, int h, int r, uint8_t color);
    void fillScreen(uint8_t iColor);
    void drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color);
    void fillRect(int x, int y, int w, int h, uint8_t color);
    void setTextWrap(bool bWrap);
    void setTextColor(int iFG, int iBG = BBEP_TRANSPARENT);
    void setCursor(int x, int y) {_state.iCursorX = x; _state.iCursorY = y;}
    int loadBMP(const uint8_t *pBMP, int x, int y, int iFG, int iBG);
    int loadG5Image(const uint8_t *pG5, int x, int y, int iFG, int iBG);
    void setFont(int iFont);
    void setFont(const void *pFont);
    int getStringBox(const char *text, BBEPRECT *pRect);
    void drawLine(int x1, int y1, int x2, int y2, int iColor);
    void drawPixel(int16_t x, int16_t y, uint8_t color);
    void drawPixelFast(int16_t x, int16_t y, uint8_t color);
    int16_t height(void) { return _state.height;}
    int16_t width(void) {return _state.width;}
    void drawCircle(int32_t x, int32_t y, int32_t r, uint32_t color);
    void fillCircle(int32_t x, int32_t y, int32_t r, uint32_t color);
    void drawEllipse(int16_t x, int16_t y, int32_t rx, int32_t ry, uint16_t color);
    void fillEllipse(int16_t x, int16_t y, int32_t rx, int32_t ry, uint16_t color);
    void drawString(const char *pText, int x, int y);
    void drawSprite(const uint8_t *pSprite, int cx, int cy, int iPitch, int x, int y, uint8_t iColor);
#ifdef ARDUINO
    using Print::write;
    virtual size_t write(uint8_t);
#endif

  protected:
    BBEPDIYSTATE _state;
};
```

The class is a C++ wrapper for the C code which does all of the actual work. The BBEPDIYSTATE structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
<br>
**initPanel(int iPanel)**<br>
The integer panel value passed to this function will be one of the pre-defined names (e.g. BB_PANEL_M5PAPERS3). This will set up the I/O and allocate the memory to prepare the panel for use. Normally a panel definition has all of the information needed, but in the case of the EPDiy V7 PCB, you would need to define the panel size separately (see setPanelSize below).<br>
<br>
**initCustomPanel(BBPANELDEF *, BBPANELPROCS *)**<br>
This method is initializing a custom PCB and panel. Pass it the panel definition structure and callback functions (see below for info on the callback functions).<br>
<br>
**setPanelSize(int w, int h)**<br>
This method allows you to define the type of eink panel you're using separately from the hardware platform. Specifically, this is for the EPDiy V7 PCB where you can connect a variety of panels to it.<br>
<br>
**setMode(int mode)**<br>
This method allows you to switch pixel modes. The only accepted values are BB_MODE_1BPP and BB_MODE_4BPP. The mode can be switched at any time after initializing the panel<br>
<br>
**previousBuffer()**<br>
Returns a pointer to the internal buffer used to hold the previous image.<br>
<br>
**currentBuffer()**<br>
Returns a pointer to the internal buffer used to hold the current image.<br>
<br>
**einkPower(int bOn)**<br>
This method allows you to enable or disable the DC/DC circuit which powers the eink display.<br>
<br>
**fullUpdate(bool bFast, bool bKeepOn, BBEPRECT *pRect)**<br>
Perform a full (flashing) update with various options. The first parameter (bFast) indicates if you would like a fast (single flash of B/W) or normal (double flash). If your display has accumulated ghosting from previous updates, a doube-flash might be needed to clear it completely. The second parameter (bKeepOn) indicates if you would like the DC/DC circuit to stay powered on after the update is complete. If you're going to immediately do more updates, then it can be worth keeping the power on to save time. A power on sequence normally takes 10-40ms. The third parameter allows you to define an update region such that only those pixels are affected by the update.<br>
<br>
**partialUpdate(int bKeepOn, int iStartRow, int iEndRow)**<br>
Perform a partial (non-flashing) update. This update method looks at the current image buffer and compares it to the previous image buffer and changes the pixels that have changed (one direction: B->W or W->B). As with the fullUpdate, the bKeepOn parameter allows you to indicate that you would like the DC/DC boost power to stay on after the update is finished. The next two parameters indicate the starting and ending row numbers that need to be updated. If you don't specify them, the entire display will be updated. If you know that you're only changing a few lines, this can increase the speed of the update. The row values are for the native orientation of the display panel. If you're working at a rotation angle of 90 or 270 degrees, then these values will refer to the columns.<br>
<br>
**setRotation(int iAngle)**<br>
Set the drawing rotation angle to 0,90,180 or 270 degrees. This affects all drawing, but does not have any effect on the existing data in the current and previous buffers. For example, if you want to display text in multiple orientations at the same time, simply call this method and continue drawing on the display.<br>
<br>
**getRotation(void)**<br>
Returns the current drawing orientation.<br>
<br>
**backupPlane(void)**<br>
This method copies the current image buffer into the previous image buffer. This can be useful for controlling partial updates after the power is lost. If you know the content that you previously drew, you can re-create it, draw the new content and then do a non-flashing update after the memory contents were lost (e.g. after ESP32 deep sleep).<br>
<br>
## The Callback Functions
There are 3 callback functions which allow you to support your own custom parallel eink hardware. Inside bb_epdiy there are multiple versions of these functions for the included hardware support. If you've got a board which isn't yet supported, it's fairly easy to implement your own.<br>

```C
typedef int (BB_EINK_POWER)(void *pBBEP, int bOn);
```
This function is for turning on and off the power supply to the eink panel. The void pointer points to the BBEPDIYSTATE structure within the class instance.<br>

```C
typedef int (BB_IO_INIT)(void *pBBEP);
```
This function initializes the I/O of the board (not including the ESP32 LCD peripheral). This is for initializing any GPIOs or I/O expanders needed to talk to the display panel.<br>
```C
typedef void (BB_ROW_CONTROL)(void *pBBEP, int iMode);
```
This function is for controlling the row counter of the display. Two possible values are sent in the iMode parameter: ROW_START and ROW_STEP. This function must control the signals needed to reset and step the row counter.<br>

It is probably easiest to see how these functions work by looking at the M5PaperS3 implementation. It doesn't use any I2C expanders or power control chips, it simply uses the ESP32's GPIO to directly control all operations of the eink panel.<br>

