# Build Retro-Go online (phone only)

1. Make a free account on github.com and create a **new repository** (any name, Public).
2. In the repo tap **Add file > Create new file**.
3. In the file name box type exactly: `.github/workflows/build.yml`
4. Paste everything from the code block below, then tap **Commit changes**.
5. Open the **Actions** tab > **build-retro-go** > **Run workflow**.
6. Wait ~10-25 min. Open the finished run, scroll to **Artifacts**, download **retro-go-image** (a zip).
7. Unzip it: inside is the `retro-go_..._esp32-s3-st7735.img` file.

```yaml
name: build-retro-go
on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    container: espressif/idf:release-v4.4
    steps:
      - name: Get Retro-Go source (pinned version)
        run: |
          git config --global --add safe.directory '*'
          git init retro-go
          cd retro-go
          git remote add origin https://github.com/ducalex/retro-go.git
          git fetch --depth 1 origin 4ced120669750ca7228fd0414211430c1d923166
          git checkout FETCH_HEAD

      - name: Add ESP32-S3 + ST7735 target
        run: |
          cd retro-go
          cat > /tmp/st7735.patch <<'PATCH_EOF'
          --- a/components/retro-go/config.h
          +++ b/components/retro-go/config.h
          @@ -16,6 +16,8 @@
           #include "targets/esplay-micro/config.h"
           #elif defined(RG_TARGET_ESP32_S3_DEVKIT)
           #include "targets/esp32-s3-devkit/config.h"
          +#elif defined(RG_TARGET_ESP32_S3_ST7735)
          +#include "targets/esp32-s3-st7735/config.h"
           #elif defined(RG_TARGET_FRI3D_2024)
           #include "targets/fri3d-2024/config.h"
           #elif defined(RG_TARGET_BYTEBOI_REV1)
          --- a/components/retro-go/drivers/display/ili9341.h
          +++ b/components/retro-go/drivers/display/ili9341.h
          @@ -168,6 +168,12 @@
               if (left < 0 || top < 0 || right >= display.screen.real_width || bottom >= display.screen.real_height)
                   RG_LOGW("Bad lcd window (x0=%d, y0=%d, x1=%d, y1=%d)\n", left, top, right, bottom);
 
          +#ifdef RG_SCREEN_OFFSET_X
          +    left += RG_SCREEN_OFFSET_X, right += RG_SCREEN_OFFSET_X;
          +#endif
          +#ifdef RG_SCREEN_OFFSET_Y
          +    top += RG_SCREEN_OFFSET_Y, bottom += RG_SCREEN_OFFSET_Y;
          +#endif
               ILI9341_CMD(0x2A, left >> 8, left & 0xff, right >> 8, right & 0xff); // Horiz
               ILI9341_CMD(0x2B, top >> 8, top & 0xff, bottom >> 8, bottom & 0xff); // Vert
               ILI9341_CMD(0x2C);                                                   // Memory write
          @@ -230,7 +236,11 @@
           #endif
 
               ILI9341_CMD(0x01);       // Reset
          +#ifdef RG_SCREEN_RESET_DELAY_MS
          +    rg_usleep(RG_SCREEN_RESET_DELAY_MS * 1000);
          +#else
               rg_usleep(5 * 1000);     // Wait 5ms after reset
          +#endif
               ILI9341_CMD(0x3A, 0X55); // COLMOD (Pixel Format Set RGB565 65k)
           #if defined(RG_SCREEN_ROTATION) && defined(RG_SCREEN_RGB_BGR)
               // The rotation is designed so that the user can simply try all values 0-7 to find what works.
          @@ -243,7 +253,11 @@
               #warning "LCD init sequence is not defined for this device!"
           #endif
               ILI9341_CMD(0x11);    // Exit Sleep
          +#ifdef RG_SCREEN_SLEEPOUT_DELAY_MS
          +    rg_usleep(RG_SCREEN_SLEEPOUT_DELAY_MS * 1000);
          +#else
               rg_usleep(10 * 1000); // Wait 10ms after sleep out
          +#endif
               ILI9341_CMD(0x29);    // Display on
           }
 
          --- /dev/null
          +++ b/components/retro-go/targets/esp32-s3-st7735/config.h
          @@ -0,0 +1,92 @@
          +// Target definition: ESP32-S3 N16R8 (16MB flash, 8MB octal PSRAM) + 1.8" ST7735 (128x160) + microSD + 8 buttons, no sound
          +#define RG_TARGET_NAME             "ESP32-S3-ST7735"
          +
          +// NOTE (N16R8): GPIO26-37 are used internally by flash/octal PSRAM, GPIO19/20 = USB, GPIO43/44 = UART0.
          +// Do not use any of those. GPIO0/3/45/46 are strapping pins, avoided here as well.
          +
          +// Storage (microSD over SPI, its own bus: NOT shared with the TFT)
          +#define RG_STORAGE_ROOT             "/sd"
          +#define RG_STORAGE_SDSPI_HOST       SPI3_HOST
          +#define RG_STORAGE_SDSPI_SPEED      SDMMC_FREQ_DEFAULT
          +
          +// Audio: none (no speaker/buzzer). Retro-Go falls back to its silent "dummy" sink, which still paces the games at the right speed.
          +#define RG_AUDIO_USE_BUZZER_PIN     0
          +#define RG_AUDIO_USE_INT_DAC        0
          +#define RG_AUDIO_USE_EXT_DAC        0
          +
          +// Video: ST7735 uses the ILI9341-style driver (same 0x2A/0x2B/0x2C window commands, RGB565)
          +#define RG_SCREEN_DRIVER            0
          +#define RG_SCREEN_HOST              SPI2_HOST
          +#define RG_SCREEN_SPEED             SPI_MASTER_FREQ_26M // ST7735 is happiest at 20-27 MHz. Try 40M if your module copes.
          +#define RG_SCREEN_BACKLIGHT         0                   // BL pin of the module goes straight to 3V3
          +#define RG_SCREEN_WIDTH             160                 // landscape
          +#define RG_SCREEN_HEIGHT            128
          +#define RG_SCREEN_ROTATE            0
          +#define RG_SCREEN_VISIBLE_AREA      {0, 0, 0, 0}
          +#define RG_SCREEN_SAFE_AREA         {0, 0, 0, 0}
          +
          +// Landscape MADCTL = (RG_SCREEN_ROTATION << 5) | (RG_SCREEN_RGB_BGR ? 0x08 : 0)
          +// If the picture is mirrored/upside down try ROTATION 3, 5, 6 or 0..7. If red and blue are swapped set RGB_BGR to 1.
          +#define RG_SCREEN_ROTATION          5
          +#define RG_SCREEN_RGB_BGR           0
          +// Pixel offset inside the controller RAM. Black tab = 0,0. Green tab usually needs X=1, Y=2 (landscape).
          +#define RG_SCREEN_OFFSET_X          0
          +#define RG_SCREEN_OFFSET_Y          0
          +// ST7735 needs ~120 ms after reset and after sleep-out
          +#define RG_SCREEN_RESET_DELAY_MS    120
          +#define RG_SCREEN_SLEEPOUT_DELAY_MS 120
          +// Small screen: use the smallest GUI font
          +#define RG_FONT_DEFAULT             RG_FONT_BASIC_8
          +
          +#define RG_SCREEN_INIT()                                                                                         \
          +    ILI9341_CMD(0xB1, 0x01, 0x2C, 0x2D);                           /* Frame rate, normal mode */                \
          +    ILI9341_CMD(0xB2, 0x01, 0x2C, 0x2D);                           /* Frame rate, idle mode */                  \
          +    ILI9341_CMD(0xB3, 0x01, 0x2C, 0x2D, 0x01, 0x2C, 0x2D);         /* Frame rate, partial mode */               \
          +    ILI9341_CMD(0xB4, 0x07);                                       /* Inversion control */                      \
          +    ILI9341_CMD(0xC0, 0xA2, 0x02, 0x84);                           /* Power control 1 */                        \
          +    ILI9341_CMD(0xC1, 0xC5);                                       /* Power control 2 */                        \
          +    ILI9341_CMD(0xC2, 0x0A, 0x00);                                 /* Power control 3 */                        \
          +    ILI9341_CMD(0xC3, 0x8A, 0x2A);                                 /* Power control 4 */                        \
          +    ILI9341_CMD(0xC4, 0x8A, 0xEE);                                 /* Power control 5 */                        \
          +    ILI9341_CMD(0xC5, 0x0E);                                       /* VCOM */                                   \
          +    ILI9341_CMD(0x20);                                             /* Inversion off (use 0x21 if colors look negative) */ \
          +    ILI9341_CMD(0x3A, 0x05);                                       /* 16-bit RGB565 */                          \
          +    ILI9341_CMD(0xE0, 0x02, 0x1c, 0x07, 0x12, 0x37, 0x32, 0x29, 0x2d, 0x29, 0x25, 0x2B, 0x39, 0x00, 0x01, 0x03, 0x10); \
          +    ILI9341_CMD(0xE1, 0x03, 0x1d, 0x07, 0x06, 0x2E, 0x2C, 0x29, 0x2D, 0x2E, 0x2E, 0x37, 0x3F, 0x00, 0x00, 0x02, 0x10); \
          +    ILI9341_CMD(0x13);                                             /* Normal display mode on */
          +
          +// Input: 8 buttons wired to GND (internal pull-ups)
          +// Refer to rg_input.h to see all available RG_KEY_* and RG_GAMEPAD_*_MAP types
          +#define RG_GAMEPAD_GPIO_MAP {\
          +    {RG_KEY_UP,     .num = GPIO_NUM_4,  .pullup = 1, .level = 0},\
          +    {RG_KEY_DOWN,   .num = GPIO_NUM_5,  .pullup = 1, .level = 0},\
          +    {RG_KEY_LEFT,   .num = GPIO_NUM_6,  .pullup = 1, .level = 0},\
          +    {RG_KEY_RIGHT,  .num = GPIO_NUM_7,  .pullup = 1, .level = 0},\
          +    {RG_KEY_A,      .num = GPIO_NUM_1,  .pullup = 1, .level = 0},\
          +    {RG_KEY_B,      .num = GPIO_NUM_2,  .pullup = 1, .level = 0},\
          +    {RG_KEY_START,  .num = GPIO_NUM_40, .pullup = 1, .level = 0},\
          +    {RG_KEY_SELECT, .num = GPIO_NUM_41, .pullup = 1, .level = 0},\
          +}
          +// Only 8 buttons, so MENU and OPTION are combos
          +#define RG_GAMEPAD_VIRT_MAP {\
          +    {RG_KEY_MENU,   .src = RG_KEY_SELECT | RG_KEY_START},\
          +    {RG_KEY_OPTION, .src = RG_KEY_SELECT | RG_KEY_A},\
          +}
          +
          +// Battery: none
          +// Status LED: none
          +
          +// SPI Display (ST7735)
          +#define RG_GPIO_LCD_MISO            GPIO_NUM_NC
          +#define RG_GPIO_LCD_MOSI            GPIO_NUM_11   // SDA
          +#define RG_GPIO_LCD_CLK             GPIO_NUM_12   // SCL
          +#define RG_GPIO_LCD_CS              GPIO_NUM_10
          +#define RG_GPIO_LCD_DC              GPIO_NUM_9    // A0 / DC
          +#define RG_GPIO_LCD_RST             GPIO_NUM_8
          +// #define RG_GPIO_LCD_BCKL         GPIO_NUM_NC
          +
          +// SPI SD card
          +#define RG_GPIO_SDSPI_MISO          GPIO_NUM_18
          +#define RG_GPIO_SDSPI_MOSI          GPIO_NUM_17
          +#define RG_GPIO_SDSPI_CLK           GPIO_NUM_16
          +#define RG_GPIO_SDSPI_CS            GPIO_NUM_15
          PATCH_EOF
          patch -p1 < /tmp/st7735.patch
          T=components/retro-go/targets/esp32-s3-st7735
          mkdir -p $T/docs
          cp components/retro-go/targets/esp32-s3-devkit/sdkconfig $T/sdkconfig
          cp components/retro-go/targets/esp32-s3-devkit/env.py $T/env.py

      - name: Build image
        run: |
          cd retro-go
          . /opt/esp/idf/export.sh
          python rg_tool.py --target=esp32-s3-st7735 build-img
          ls -la *.img

      - name: Upload image
        uses: actions/upload-artifact@v4
        with:
          name: retro-go-image
          path: retro-go/*.img
```
