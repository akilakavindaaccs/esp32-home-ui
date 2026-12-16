# ESP32 Home UI

Private LVGL Pro UI testing project — V6 Dynamic Liquid Glass, 1280 × 720. UI only; no device firmware or OTA configuration.

## Initial import pending

Import the existing V6 UI package into the repository root, including `project.xml`, `globals.xml`, `screens/`, `images/`, and the locally prepared `fonts/` directory. The project cannot render until these resources are present. Keep the repository private and retain applicable asset licenses.

## Online preview

Open https://viewer.lvgl.io/ and load https://github.com/akilakavindaaccs/esp32-home-ui after signing in with GitHub. Private repository viewing requires an LVGL subscription. Open `screens/home.xml` to preview the home screen.

The standard viewer displays the XML/static glass fallback; the experimental C optical renderer requires custom compilation.
