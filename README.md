#ESP32-S3

Custom development board oparta na ESP32-S3 z wbudowanym czujnikiem IMU

## Specyfikacja Sprzętowa
* **MCU:** ESP32-S3-WROOM-1
* **IMU:** Bosch BMI270 (Magistrala I2C)
* **USB-UART:** CP2104 z obwodem Auto-Reset (DTR/RTS)
* **Złącze:** USB-C z zabezpieczeniem ESD (USBLC6-2SC6)
* **Zasilanie:** LDO LD1086 (3.3V)

## Struktura Repozytorium
* `/Hardware` - Pliki źródłowe projektu KiCad 
  * `/libs` - Lokalne, zintegrowane biblioteki symboli, obudów i modeli 3D
* `/Fabrication` - Pliki produkcyjne  (Gerber, Drill, BOM, POS)

