# Embedded Systems

STM32, PIC, AVR ve ESP8266 mikrodenetleyicileri üzerinde yazdığım firmware projeleri: timer ve PWM kontrolü, ADC ölçümü, motor sürme, LCD, register seviyesinde AVR programlama, Wi-Fi web sunucuları ve MQTT ile IoT uygulamaları.

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![STM32](https://img.shields.io/badge/STM32_HAL-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![PIC](https://img.shields.io/badge/PIC16F_CCS_C-C1272D?style=flat-square)
![AVR](https://img.shields.io/badge/AVR%20%2F%20Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Proteus](https://img.shields.io/badge/Proteus-1F6FB2?style=flat-square)

## STM32 (STM32CubeIDE / Keil, HAL)

| Proje | MCU | Ne yapıyor | Çevre birimleri |
|---|---|---|---|
| [`pwm-runtime-frequency`](stm32/pwm-runtime-frequency) | STM32F100RB | Butona her basışta PWM frekansını ve duty oranını çalışma sırasında değiştirir | TIM1 PWM, doğrudan `ARR`/`PSC`/`CCR1` register erişimi, GPIO |
| [`servo-pwm`](stm32/servo-pwm) | STM32F1 | Servo motoru açı fonksiyonuyla 0–180° arasında sürer | TIM1 PWM |
| [`dc-motor-speed-control`](stm32/dc-motor-speed-control) | STM32F103C6 | İki DC motorun H-köprü üzerinden yön ve hız kontrolü | TIM3 PWM (CH3, CH4), GPIO |
| [`dc-motor-direction`](stm32/dc-motor-direction) | STM32F103C6 | DC motor ileri/geri yön kontrolü | GPIO |
| [`battery-voltage-adc-lcd`](stm32/battery-voltage-adc-lcd) | STM32F401 | Gerilim bölücü üzerinden pil gerilimini ölçüp 16x2 LCD'de gösterir | ADC kesmesi (`HAL_ADC_ConvCpltCallback`), 8-bit LCD sürücüsü |
| [`humidity-sensor-adc`](stm32/humidity-sensor-adc) | STM32F1 | Analog nem sensörünü okuyup eşik değerine göre çıkış sürer | ADC (polling), GPIO |

## PIC (CCS C, Proteus)

| Proje | MCU | Ne yapıyor |
|---|---|---|
| [`dc-motor-speed-pwm`](pic/dc-motor-speed-pwm) | PIC16F877 | Potansiyometreden okunan ADC değeriyle DC motor hızını CCP1 PWM'i ile ayarlar, gerilimi LCD'de gösterir |
| [`servo-control`](pic/servo-control) | PIC16F | Servo motor kontrolü |

## AVR / Arduino

| Proje | Ne yapıyor |
|---|---|
| [`button-register-avr`](avr-arduino/button-register-avr) | Arduino kütüphanesi olmadan, `DDRD`/`PIND`/`PORTD` register'larıyla buton okuyup LED sürme |
| [`bldc-hall-driver`](avr-arduino/bldc-hall-driver) | ATmega328P ile Hall sensörlü 6 adımlı BLDC motor sürücü (Flowcode); Proteus simülasyonu |
| [`shift-register-74hc595`](avr-arduino/shift-register-74hc595) | 74HC595 ile çıkış çoğaltma |
| [`shift-register-cascaded`](avr-arduino/shift-register-cascaded) | İki 74HC595'i seri bağlayarak çıkış sayısını artırma |
| [`battery-level-lcd`](avr-arduino/battery-level-lcd) | Pil gerilimini ADC ile ölçüp LCD ve LED'lerle seviye gösterme |
| [`servo-two-buttons`](avr-arduino/servo-two-buttons) | İki butonla servo açısını adım adım ayarlama, LCD'de gösterme |
| [`ultrasonic-barrier-lcd`](avr-arduino/ultrasonic-barrier-lcd) | Ultrasonik sensörle araç algılayıp servo bariyer açan, buzzer ve LCD'li sistem |
| [`flex-sensor`](avr-arduino/flex-sensor) | Flex sensör okuma |
| [`mindwave-eeg-bluetooth`](avr-arduino/mindwave-eeg-bluetooth) | NeuroSky MindWave EEG başlığından Bluetooth ile veri okuma |
| [`mindwave-led-bar`](avr-arduino/mindwave-led-bar) | EEG verisini kırmızı, sarı ve yeşil LED barında gösterme |
| [`mqtt-client`](avr-arduino/mqtt-client), [`mqtt-sensor-publisher`](avr-arduino/mqtt-sensor-publisher) | ESP8266 ile MQTT broker'a bağlanma, LDR değeri yayınlama, gelen komutla LED kontrolü |

## ESP8266 / NodeMCU IoT

| Proje | Ne yapıyor |
|---|---|
| [`station-mode-webserver`](esp8266-iot/station-mode-webserver) | Mevcut Wi-Fi ağına bağlanıp web sunucusu açma |
| [`web-led-control`](esp8266-iot/web-led-control) | Tarayıcıdaki üç butonla LED kontrolü |
| [`access-point-mode`](esp8266-iot/access-point-mode) | ESP8266'yı kendi Wi-Fi ağını yayınlayan erişim noktası yapma |
| [`access-point-custom-ip`](esp8266-iot/access-point-custom-ip) | Erişim noktası modunda özel IP adresi |
| [`dht11-webserver`](esp8266-iot/dht11-webserver) | DHT11 sıcaklık ve nem değerlerini web sayfasında gösterme |
| [`dht11-relay-webserver`](esp8266-iot/dht11-relay-webserver) | Sıcaklığa göre röle süren ve durumu renkle gösteren web arayüzü |
| [`thingspeak-sensor-logger`](esp8266-iot/thingspeak-sensor-logger) | Sensör verisini ThingSpeak bulutuna HTTP ile gönderme |
| [`mqtt-dht11`](esp8266-iot/mqtt-dht11) | DHT11 verisini MQTT ile yayınlama |
| [`mqtt-door-control`](esp8266-iot/mqtt-door-control) | IoT dersi final projesi: Python yüz tanıma uygulamasından gelen `kapi_control` mesajına göre kapıyı (LED/röle) açar |

## Derleme

- **STM32:** `.ioc` dosyası olan projeyi STM32CubeIDE ile açıp *Generate Code* deyin. Diğerlerinde `Core/` klasörünü yeni bir CubeIDE projesine kopyalayın. HAL sürücüleri (`Drivers/`) boyut nedeniyle repoya eklenmedi; CubeIDE bunları otomatik üretir.
- **PIC:** `.c` dosyasını CCS C ile derleyin; `.DSN` / `.pdsprj` dosyaları Proteus simülasyonu.
- **Arduino / ESP8266:** Klasördeki `.ino` dosyasını Arduino IDE'de açın. ESP8266 için kart yöneticisinden *NodeMCU 1.0* seçin.

Wi-Fi, MQTT ve ThingSpeak bilgileri kodda `WIFI_SSID`, `WIFI_PASSWORD`, `MQTT_PASSWORD` gibi yer tutucularla bırakıldı. Kendi bilgilerinizi girin ve gerçek şifreleri commit etmeyin.

## Not

Bu projeler lisans dönemimde mikrodenetleyici mimarilerini ve çevre birimlerini öğrenirken yazdığım çalışmalar. Endüstriyel indüksiyon ocağı firmware'lerim ticari olduğu için burada paylaşılmıyor.
