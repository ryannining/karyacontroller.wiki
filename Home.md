# KaryaController

## Kebutuhan sistem:
- Arduino IDE
- USB to TTL kalau memakai STM32
- Arduino compatible board

### Install library yang dibutuhkan
Pada Arduino IDE, buka menu library manager, install :
- PID By Brett B
- SDFAT by Bill G

### Untuk Nano 328, mega2560
Tidak perlu install apa-apa.

### Untuk MCU ESP8266
Masukkan pada board manager URL di menu file-preferences:
`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

Kemudian masuk Board manager dan Istall ESP8266

### Untuk MCU 128Au, dll (megacore)
Masukkan di board manager URL:
`https://mcudude.github.io/MegaCore/package_MCUdude_MegaCore_index.json`

### Untuk STM32
Install ZERO pada board manager. Kemudian download zip dari https://github.com/rogerclarkmelbourne/Arduino_STM32/ dan ekstrak ke folder MyDocuments/Arduino/hardware (buat folder hardware kalo perlu)

## Boards.h
File ini berisi definisi board-board yang bisa digunakan. Kalau board anda baru/ tidak ada, bisa membuat definisi board sendiri dengan menambahkan:
```
/*
  ============================================================================================
     BOARD_NANONANO
  ============================================================================================
*/
#elif defined(BOARD_NANONANO)

#define xenable 2
#define xdirection 6
#define xstep 4

#define yenable 7
#define ydirection 9
#define ystep 8

#define zenable 10
#define zdirection A5
#define zstep A4

#define e0enable 5
#define e0direction A2
#define e0step A3


/*#define xmin_pin 0
  #define xmax_pin 0
  #define ymin_pin 0
  #define ymax_pin 0
  #define zmin_pin 0
*/

#define xmin_pin A1
#define ymin_pin A0
#define zmax_pin 13
#define temp_pin A6 
#define heater_pin 3

//#define fan_pin 5
#define SDCARD_CS 10
#define INVERTENDSTOP // uncomment for normally open
```

### Konfigurasi config_pins.h
Aktifkan board yang akan dipakai di sini:
```
//Known board in boards.h

//#define BOARD_CHCSHIELDV3
//#define BOARD_TARANTHOLE
//#define BOARD_SEMEDIYNANO
//#define BOARD_NANONANO
#define BOARD_NANONANO_SDCARD
//#define BOARD_NANONANO_STM32
//#define BOARD_NANONANO_WEMOS
//#define BOARD_GEN7
//#define BOARD_RAMP13
//#define BOARD_RAMP13_3DPLEX
//#define BOARD_SEMEDIY128AU
//#define BOARD_ESP01CNC_V1
```

Kalo boardnya sudah ada, bisa ilangi aja centang `//` pada board yang dipakai.
Kemudian dibawahnya ada settingan sesuaikan dengan mesin anda.

### compile dan flash
Setelah itu coba dicompile. kalau sukses bisa diupload ke mcu.

### debugging
Apabila sudah sukses compile, bisa aktifkan di `common.h` ada baris ini diilangi aja `\\` nya.

`//#define output_enable`

Kemudian flash mcu anda. Aktifkan serial monitor di arduino dan bisa dicoba mengirimkan kode gcode, misalnya `G0 X10` dan lihat log nya.

## Development
Masih banyak yang bisa dikembangkan, saya berterima kasih apabila ada yang bisa mbantu .
