# SHT31-DIS bare module: real pinout, and a 24-way pin finder for ESP32

中文说明在下半部分。

Small green breakout with a slot in the middle and a 2x3 angled header, sold on AliExpress as an SHT31-DIS module. Silkscreen: `Sensor-V1.3 3-20201024`.
The pin picture I worked from had **VCC/GND and SDA/SCL both swapped** compared with the board I received.

## Pinout that works

Hold the board with the black sensor chip facing you, chip at the top, pins pointing down.

| Row | Left | Middle | Right |
|---|---|---|---|
| Closest to you | not used | **SDA** | **SCL** |
| Against the board | not used | **GND** | **VCC** |

- I2C address: `0x44`
- Checked on **one** module only. Yours may differ, so run the finder below before trusting this table.
- I did not test what the two unused pins do.

## Symptoms of the wrong pinout

- Nothing on the I2C bus, or phantom addresses (I saw `0x0B` and `0x0C`)
- ESPHome: `sht3xd.sensor is marked FAILED: Failed to set heater mode`
- With "VCC" driven high by one GPIO and "GND" low by another, only about 0.74 V between them instead of 3.3 V. That is a forward-biased diode: the chip is powered backwards.

## Finding the pins without moving a wire

Connect the four wires to four ESP32 GPIOs and let the firmware try all 24 role combinations. The pins run at the weakest drive strength (about 5 mA) to limit the current while the polarity is wrong. It is still not risk free for the sensor. Connect the sensor only to GPIOs during this test, not to 3V3 or GND.

```yaml
# ESPHome, ESP-IDF framework. Remove i2c: and the sht3xd sensor while testing.
interval:
  - interval: 15s
    startup_delay: 5s
    then:
      - lambda: |-
          const int P[4] = {21, 22, 32, 33};  // your four GPIOs, any order
          auto w = [](int p, int v) { gpio_set_level((gpio_num_t) p, v); };
          auto r = [](int p) -> int { return gpio_get_level((gpio_num_t) p); };
          auto idle = [&]() {
            for (int p : P) {
              gpio_set_direction((gpio_num_t) p, GPIO_MODE_INPUT);
              gpio_set_pull_mode((gpio_num_t) p, GPIO_FLOATING);
            }
          };
          for (int v = 0; v < 4; v++) for (int g = 0; g < 4; g++) for (int a = 0; a < 4; a++) {
            if (g == v || a == v || a == g) continue;
            int c = 6 - v - g - a;
            idle();
            for (int p : P) gpio_set_drive_capability((gpio_num_t) p, GPIO_DRIVE_CAP_0);
            for (int i : {v, g}) gpio_set_direction((gpio_num_t) P[i], GPIO_MODE_INPUT_OUTPUT);
            w(P[g], 0); w(P[v], 1);
            for (int i : {a, c}) {
              gpio_set_direction((gpio_num_t) P[i], GPIO_MODE_INPUT_OUTPUT_OD);
              gpio_set_pull_mode((gpio_num_t) P[i], GPIO_PULLUP_ONLY);
              w(P[i], 1);
            }
            delay(5);
            const int sda = P[a], scl = P[c], D = 40;
            for (int i = 0; i < 9; i++) { w(scl, 0); delayMicroseconds(D); w(scl, 1); delayMicroseconds(D); }
            int ack = 0;
            for (int ad : {0x44, 0x45}) {
              w(sda, 1); w(scl, 1); delayMicroseconds(D);
              w(sda, 0); delayMicroseconds(D); w(scl, 0); delayMicroseconds(D);
              for (int i = 7; i >= 0; i--) {
                w(sda, ((ad << 1) >> i) & 1); delayMicroseconds(D);
                w(scl, 1); delayMicroseconds(D); w(scl, 0); delayMicroseconds(D);
              }
              w(sda, 1); delayMicroseconds(D); w(scl, 1); delayMicroseconds(D);
              if (r(sda) == 0) ack = ad;
              w(scl, 0); delayMicroseconds(D);
              w(sda, 0); delayMicroseconds(D); w(scl, 1); delayMicroseconds(D);
              w(sda, 1); delayMicroseconds(D);
              if (r(sda) == 0) ack = 0;  // stuck low is not an ACK
            }
            if (ack) ESP_LOGI("pinfind", "FOUND VCC=%d GND=%d SDA=%d SCL=%d addr=%02x", P[v], P[g], sda, scl, ack);
          }
          idle();
```

The log should show exactly one `FOUND` line, the same one every 15 seconds.

## Powering the sensor from GPIOs

Useful when the board has run out of 3V3 and GND pins. This is what runs now:

```yaml
esphome:
  on_boot:
    - priority: 1050        # after the supply pins, before the I2C bus (1000)
      then:
        - lambda: delay(20);

switch:
  - platform: gpio
    pin: GPIO33             # sensor GND
    id: sht_gnd
    internal: true
    setup_priority: 1100
    restore_mode: ALWAYS_OFF
  - platform: gpio
    pin: GPIO32             # sensor VCC
    id: sht_vcc
    internal: true
    setup_priority: 1100
    restore_mode: ALWAYS_ON

i2c:
  sda: GPIO22
  scl: GPIO21
  frequency: 10kHz          # no pull-up resistors on this module

sensor:
  - platform: sht3xd
    temperature:
      name: "Temperature"
    humidity:
      name: "Humidity"
```

Two details matter: the supply pins must be set **before** the I2C bus starts, and I run the bus slowly because only the ESP32's weak internal pull-ups are used.

Tested with an ESP32 DevKit V1 (30 pin), ESPHome 2026.12.2, ESP-IDF 6.1.1, 20 cm jumper wires.

---

# 中文

绿色小板，中间有长槽，2×3 弯排针，AliExpress 上当 SHT31-DIS 模块卖，丝印 `Sensor-V1.3 3-20201024`。
我参照的针脚图和收到的实物相比，**VCC/GND、SDA/SCL 两对都是反的**。

## 实测可用的针脚

黑色芯片那面朝自己，芯片在上，针尖朝下。

| 排 | 左 | 中 | 右 |
|---|---|---|---|
| 靠近自己 | 不接 | **SDA** | **SCL** |
| 贴着电路板 | 不接 | **GND** | **VCC** |

- I2C 地址 `0x44`。
- 只在**一块**模块上验证过，不同批次可能不同，请先用上面的程序确认。
- 两个没接的脚是什么，没有测。

## 接错时的现象

- 总线上找不到设备，或者出现不存在的地址（我遇到 `0x0B`、`0x0C`）。
- ESPHome 报 `Failed to set heater mode`。
- 用 GPIO 供电时，"VCC" 和 "GND" 之间只有约 0.74 V，不是 3.3 V，说明电源反了，电流正反着穿过芯片。

## 不动线找出针脚

四根线接四个 GPIO，用上面的 ESPHome 代码把 24 种组合逐一试一遍，日志里 `FOUND` 那行就是正确接法。引脚设为最弱驱动（约 5 mA）来限制反接时的电流，但对传感器仍不是零风险。测试时四根线只接 GPIO，不要接 3V3 或 GND。

## 用 GPIO 给传感器供电

3V3 和 GND 不够用时可以这样做。要点有两个：供电脚必须在 I2C 总线启动**之前**设好；模块没有上拉电阻，总线用 10 kHz 慢速。

## License

MIT
