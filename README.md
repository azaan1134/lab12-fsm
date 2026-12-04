# Лаб 12: Загварт суурилсан тест ба мини model checker

F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)

- **Овог нэр:** С. Азжаргал
- **Оюутны код:** B232270052
- **Үйлдлийн систем:** Windows 11 (Git Bash)

### `java -version`

```
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)
```

### `mvn -version`

```
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\Program Files\apache-maven-3.9.16
Java version: 17.0.20.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

---

## Хэсэг A: FSM (Mermaid)

`GumballMachine.java`-ийн толгой дахь спецификациас зурсан. Шилжилтийн шошго нь `event [guard] / activity (буцаах утга)` хэлбэртэй.

```mermaid
stateDiagram-v2
    [*] --> IDLE : new GumballMachine(n) [n > 0]
    [*] --> SOLD_OUT : new GumballMachine(n) [n == 0]

    IDLE --> READY : T1 insertCoin / hasCoin=true (true)
    IDLE --> IDLE : T2 ejectCoin / үл тоомсорлоно (false)
    IDLE --> IDLE : T3 turnCrank / үл тоомсорлоно (false)
    IDLE --> IDLE : T4 refill(n) [n > 0] / gumballs += n (true)

    READY --> READY : T5 insertCoin / илүү зоосыг буцаана (false)
    READY --> IDLE : T6 ejectCoin / зоос буцаана, hasCoin=false (true)
    READY --> IDLE : T7 turnCrank [gumballs > 1] / бохь гаргана, hasCoin=false (true)
    READY --> SOLD_OUT : T8 turnCrank [gumballs == 1] / бохь гаргана, hasCoin=false (true)
    READY --> READY : T9 refill(n) [n > 0] / gumballs += n (true)

    SOLD_OUT --> SOLD_OUT : T10 insertCoin / зоосыг шууд буцаана (false)
    SOLD_OUT --> SOLD_OUT : T11 ejectCoin / үл тоомсорлоно (false)
    SOLD_OUT --> SOLD_OUT : T12 turnCrank / үл тоомсорлоно (false)
    SOLD_OUT --> IDLE : T13 refill(n) [n > 0] / gumballs += n (true)
```

- Эхлэлийн 2 шилжилт + 13 шилжилт: IDLE 4 (T1–T4), READY 5 (T5–T9), SOLD_OUT 4 (T10–T13).
- READY + turnCrank нь guard-аараа хоёр шилжилт болно: `[gumballs > 1]` → IDLE (T7), `[gumballs == 1]` → SOLD_OUT (T8).
- Үл тоомсорлогдох (өөр рүүгээ буцах) шилжилтүүд: T2, T3, T5, T10, T11, T12.
- `refill(n)` `[n <= 0]` нь ямар ч төлөвт өөрчлөлтгүй, `false` буцаана. Диаграмыг ачаалахгүйн тулд үүнийг доорх хүснэгтэд R0 мөрөөр тэмдэглэсэн.
- T8-ийн activity-д `hasCoin=false` гэж бичсэн. Учир нь I3 (`hasCoin <=> READY`) инвариант SOLD_OUT төлөвт `hasCoin == false` байхыг шаарддаг.
