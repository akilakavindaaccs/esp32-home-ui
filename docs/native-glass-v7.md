# V7 native Liquid Glass style library

All seven screens retain V6 geometry, text, assets, navigation and demo control values. `globals.xml` contains reusable styles for native buttons, selected/pressed states, dock items, texture-backed tiles, switch track/indicator/checked state/knob and slider track/indicator/knob/pressed state. Selectors `indicator|checked` and `knob|pressed` follow the LVGL Pro 9.5 widget API. Alpha-bearing glass images use ARGB8888 conversion for preview fidelity, increasing uncompressed memory compared with RGB565A8. Firmware memory and performance must be tested separately.

The UI remains a visual prototype; no native refraction, live device integration or OTA was added. Actual rendering must be checked in the authenticated Online Viewer. The Simple theme and declaration-free XML format remain unchanged.
