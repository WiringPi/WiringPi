# Dokumentation WiringPi-Bibliothek

Die WiringPi-Bibliothek ermöglicht den Zugriff auf die GPIO-Pins des Raspberry Pi. In dieser Dokumentation finden Sie Informationen zu den verfügbaren Funktionen und deren Verwendung. 
Seit Version 3 werden nun auch wieder Erweiterungen an der Schnittstelle vorgenommen. Bei Neuimplementierungen sollte man auf die aktuellen bzw. neuen Funktionen setzen.  
Das alte [GPIO Sysfs Interface for Userspace](https://www.kernel.org/doc/Documentation/gpio/sysfs.txt) wird nun nicht mehr unterstützt. 

**ACHTUNG:** Diese Dokumemtation ist noch in Arbeit und somit unvollständig.  
Die Inhalte dieser Dokumentation wurden mit Sorgfalt und nach bestem Wissen und Gewissen erstellt. Die Autoren übernehmen jedoch keine Gewähr für die Richtigkeit, Vollständigkeit und Aktualität der bereitgestellten Informationen. Die Nutzung der Inhalte der Dokumentation erfolgt auf eigene Gefahr.  
Für Schäden materieller oder immaterieller Art, die durch die Nutzung oder Nichtnutzung der dargebotenen Informationen oder durch die Nutzung fehlerhafter und unvollständiger Informationen verursacht wurden, wird grundsätzlich keine Haftung übernommen.

## Installation

Leider steht die WiringPi Library nicht direkt in Raspberry Pi OS zur Verfügung, darum muss sie manuelle installiert weden.
Entweder man lädt sich ein Debian-Paket herunter oder erstellt es manuell. 

**Debian-Paket erstellen:**

```bash
sudo apt install git
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi
./build debian
mv debian-template/wiringpi_3.16_arm64.deb .
```

**Debian-Paket installieren:**

```bash
sudo apt install ./wiringpi_3.16_arm64.deb
```

**Debian-Paket deinstallieren:**

```bash
sudo apt purge wiringpi
```


## Pin-Nummerierung und Raspbery Pi Modelle

GPIOs: https://pinout.xyz/pinout/wiringpi

**Raspberry Pi Modelle mit 40-Pin GPIO J8 Header:**

 | BCM | WPI |   Name  | Physisch  | Name    | WPI | BCM |
 |-----|-----|---------|:---------:|---------|-----|-----|
 |     |     |     3V3 |  1  I  2  | 5V      |     |     |
 |   2 |   8 |   SDA.1 |  3  I  4  | 5V      |     |     |
 |   3 |   9 |   SCL.1 |  5  I  6  | GND     |     |     |
 |   4 |   7 | GPIO. 7 |  7  I  8  | TxD     | 15  | 14  |
 |     |     |     GND |  9  I  10 | RxD     | 16  | 15  |
 |  17 |   0 | GPIO. 0 | 11  I  12 | GPIO. 1 | 1   | 18  |
 |  27 |   2 | GPIO. 2 | 13  I  14 | GND     |     |     |
 |  22 |   3 | GPIO. 3 | 15  I  16 | GPIO. 4 | 4   | 23  |
 |     |     |     3V3 | 17  I  18 | GPIO. 5 | 5   | 24  |
 |  10 |  12 |    MOSI | 19  I  20 | GND     |     |     |
 |   9 |  13 |    MISO | 21  I  22 | GPIO. 6 | 6   | 25  |
 |  11 |  14 |    SCLK | 23  I  24 | CE0     | 10  | 8   |
 |     |     |     GND | 25  I  26 | CE1     | 11  | 7   |
 |   0 |  30 |   SDA.0 | 27  I  28 | SCL.0   | 31  | 1   |
 |   5 |  21 | GPIO.21 | 29  I  30 | GND     |     |     |
 |   6 |  22 | GPIO.22 | 31  I  32 | GPIO.26 | 26  | 12  |
 |  13 |  23 | GPIO.23 | 33  I  34 | GND     |     |     |
 |  19 |  24 | GPIO.24 | 35  I  36 | GPIO.27 | 27  | 16  |
 |  26 |  25 | GPIO.25 | 37  I  38 | GPIO.28 | 28  | 20  |
 |     |     |     GND | 39  I  40 | GPIO.29 | 29  | 21  |


**Raspberry Pi 1B Rev. 2 mit 26-Pin GPIO P1 Header:**

 | BCM | WPI |   Name  | Physisch |  Name    | WPI | BCM |
 |-----|-----|---------|:--------:|----------|-----|-----|
 |     |     |     3V3 |  1 I 2   |  5V      |     |     |
 |   2 |   8 |   SDA.1 |  3 I 4   |  5V      |     |     |
 |   3 |   9 |   SCL.1 |  5 I 6   |  GND     |     |     |
 |   4 |   7 | GPIO. 7 |  7 I 8   |  TxD     | 15  | 14  |
 |     |     |     GND |  9 I 10  |  RxD     | 16  | 15  |
 |  17 |   0 | GPIO. 0 | 11 I 12  |  GPIO. 1 | 1   | 18  |
 |  27 |   2 | GPIO. 2 | 13 I 14  |  GND     |     |     |
 |  22 |   3 | GPIO. 3 | 15 I 16  |  GPIO. 4 | 4   | 23  |
 |     |     |     3V3 | 17 I 18  |  GPIO. 5 | 5   | 24  |
 |  10 |  12 |    MOSI | 19 I 20  |  GND     |     |     |
 |   9 |  13 |    MISO | 21 I 22  |  GPIO. 6 | 6   | 25  |
 |  11 |  14 |    SCLK | 23 I 24  |  CE0     | 10  | 8   |
 |     |     |     GND | 25 I 26  |  CE1     | 11  | 7   |



**Raspberry Pi 1B Rev. 1 mit 26-Pin GPIO P1 Header:**

 | BCM | WPI |   Name  | Physisch |  Name   | WPI | BCM |
 |-----|-----|---------|:--------:|---------|-----|-----|
 |     |     |     3V3 |  1 I 2   | 5V      |     |     |
 |   0 |   8 |   SDA.0 |  3 I 4   | 5V      |     |     |
 |   1 |   9 |   SCL.0 |  5 I 6   | GND     |     |     |
 |   4 |   7 | GPIO. 7 |  7 I 8   | TxD     | 15  | 14  |
 |     |     |     GND |  9 I 10  | RxD     | 16  | 15  |
 |  17 |   0 | GPIO. 0 | 11 I 12  | GPIO. 1 | 1   | 18  |
 |  21 |   2 | GPIO. 2 | 13 I 14  | GND     |     |     |
 |  22 |   3 | GPIO. 3 | 15 I 16  | GPIO. 4 | 4   | 23  |
 |     |     |     3V3 | 17 I 18  | GPIO. 5 | 5   | 24  |
 |  10 |  12 |    MOSI | 19 I 20  | GND     |     |     |
 |   9 |  13 |    MISO | 21 I 22  | GPIO. 6 | 6   | 25  |
 |  11 |  14 |    SCLK | 23 I 24  | CE0     | 10  | 8   |
 |     |     |     GND | 25 I 26  | CE1     | 11  | 7   |


**Hinweise**  
Beachten Sie die abweichende Pin-Nummern und den I2C0 bei Raspberry Pi 1B Rev. 1!


## Initialisierung

Am Beginn muss eine Initialisierung der WiringPi Library erfolgen.
Dazu muss eine der folgenden Funktionen aufgerufen werden:

Veraltete Funktionen (nicht mehr verwenden):  

``wiringPiSetup`` verwendet WiringPi-Nummerierung (WPI) der GPIO's und greift direkt auf die GPIO-Register zu.  
``wiringPiSetupGpio`` verwendet BCM-Nummerierung der GPIO's und greift direkt auf die GPIO-Register zu.  
``wiringPiSetupPhys`` verwendet physikalische Pin-Nummerierung der GPIO's und greift direkt auf die GPIO-Register zu.  
``wiringPiSetupSys`` verwendet BCM-Nummerierung und ruft ab Version 3.4 die neue Funktion ``wiringPiSetupGpioDevice`` auf, um die Kompatibilität auch mit neuen Kerneln zu gewährleisten.
In Version 2 wurde noch das virtuelle Dateisystem /sys/class/gpio verwendet. Der Export der GPIO's musste allerdings extern vor der Initialsierung erfolgen! Die Funktion ist veraltet und soll nicht
mehr benutzt werden!

**Ab Version 3.4:**  
``wiringPiSetupPinType`` entscheidet ob nun WiringPi, BCM oder physische Pin-Nummerierung verwendet wird, anhand des Parameters pinType. Es führt also die ersten 3 Setup-Funktionen auf eine zusammen.  
``wiringPiSetupGpioDevice`` ist der Nachfolger der ``wiringPiSetupSys`` Funktion und verwendet nun "GPIO Character Device Userspace API" in Version 2 (ab WiringPi Version 3.16). Nähere Informationen findet man bei https://docs.kernel.org/driver-api/gpio/driver.html. Anhand des Parameters pinType wird wieder entschieden, welche Pin-Nummerierung verwendet wird.  
Bei dieser Variante wird nicht direkt auf den GPIO-Speicher (DMA) zugegriffen sondern über eine Kernel Schnittstelle, die mit Benutzerrechten verfügbar ist. Nachteil ist der eingeschränkte Funktionsumfang und die niedrige Performance. 


### wiringPiSetup V2 (veraltet)

Inialisierung WiringPi in klassischer Art.  
>>>
```C
int wiringPiSetupGpio(void)
```  

``Rückgabewert``:  Fehlerstatus  
>  0 ... kein Fehler  

**Beispiel:**

```C
wiringPiSetupGpio();
```

### wiringPiSetup V3

Inialisierung WiringPi.  
>>>
```C
int wiringPiSetupPinType(enum WPIPinType pinType)
```  

``pinType``: Art der Pin-Nummerierung  
 - WPI_PIN_BCM ... BCM-Nummerierung  
 - WPI_PIN_WPI ... WiringPi-Nummerierung  
 - WPI_PIN_PHYS ... physikalische Nummerierung  

``Rückgabewert``:  Fehlerstatus  
> 0 ... kein Fehler  
> -1 ... Fehler ungültiger Parameter

**Beispiel:**

```C
wiringPiSetupPinType(WPI_PIN_BCM);
```

**Hinweis:**

WiringPi versucht zunächst das Gerät mit vollem Zugriff – bei den klassischen BCM-Pi-Modellen `/dev/mem`, beim RP1 (Pi 5) die PCIe-`resource1`-Datei der RP1-Southbridge (siehe `wiringPiGlobalMemoryAccess()` weiter unten) – das jeweils root oder `CAP_SYS_RAWIO` erfordert. Schlägt das fehl, wird auf `/dev/gpiomem` (BCM) bzw. `/dev/gpiomem0` (RP1/Pi 5) zurückgefallen; das gewährt nur Zugriff auf den GPIO-Bereich, PWM- und GPIO-Clock-Funktionen sind dann nicht verfügbar. Selbst wenn `/dev/mem` als root geöffnet werden konnte, kann ein einzelner `mmap()`-Aufruf für einen bestimmten Registerbereich vom Kernel dennoch verweigert werden (z. B. durch `CONFIG_STRICT_DEVMEM`), während andere Bereiche erfolgreich gemappt werden. Bei den klassischen BCM-Pi-Modellen (1–4) werden PWM- und Clock-Register daher unabhängig vom GPIO-Bereich gemappt: Schlägt eines davon fehl, bricht WiringPi *nicht* ab, sondern fällt auf reinen GPIO-Betrieb zurück – die betroffenen PWM-/Clock-Funktionen ignorieren sich dann mit einer Warnung auf stderr, statt abzustürzen. Auf dem RP1 (Pi 5) teilen sich GPIO/PWM/Clock ein gemeinsames Mapping, ein Fehlschlag dort ist daher fatal und bricht das Setup ab. Mit `wiringPiGlobalMemoryAccess()` lässt sich vorab prüfen, welche Zugriffsebene verfügbar ist.

**Debian und andere Distributionen mit Standardkernel (#463):**

Der Debian-Kernel ist mit `CONFIG_STRICT_DEVMEM` und `CONFIG_IO_STRICT_DEVMEM` gebaut und hat kein `/dev/gpiomem`. Bei den klassischen BCM-Pi-Modellen (1–4, Zero, Zero 2) lässt sich `/dev/mem` als root zwar öffnen, der Kernel verweigert aber das `mmap()` der GPIO-Register (`EPERM`), weil der Treiber `pinctrl-bcm2835` den Bereich belegt. root hilft hier nicht. `wiringPiSetup()`, `wiringPiSetupGpio()`, `wiringPiSetupPhys()` und `wiringPiSetupPinType()` brechen dann ab mit:

```
wiringPiSetup: mmap (GPIO) failed: Operation not permitted
  The kernel denies access to I/O memory via /dev/mem (CONFIG_IO_STRICT_DEVMEM), ...
```

Zwei Auswege:

- `iomem=relaxed` in die Kernel-Kommandozeile aufnehmen. Unter Debian `cmdline.txt` nicht direkt ändern (das Paket `raspi-firmware` überschreibt sie), sondern in `/etc/default/raspi-extra-cmdline` eintragen, `sudo update-initramfs -u` ausführen und neu starten.
- `wiringPiSetupGpioDevice()` verwenden (GPIO-Character-Device `/dev/gpiochip*`). Das geht ohne `iomem=relaxed` und ohne root, wenn der Benutzer auf `/dev/gpiochip*` zugreifen darf, z. B. mit der udev-Regel `SUBSYSTEM=="gpio", KERNEL=="gpiochip*", GROUP="gpio", MODE="0660"`. PWM, GPIO-Clock und Pad-Drive sind so nicht verfügbar.

Der Pi 5 (RP1) ist nicht betroffen, dort mappt WiringPi die PCIe-Ressource des RP1. Unter Debian sind I2C (`modprobe i2c-dev`), SPI und UART im Device Tree standardmäßig nicht aktiv (je nach Board).

### wiringPiGlobalMemoryAccess

Prüft unabhängig von `wiringPiSetup()`, welche Stufe des speichergemappten Hardware-Zugriffs verfügbar ist – ein Fallback auf `/dev/gpiomem`/`/dev/gpiomem0` findet dabei *nicht* statt. Nützlich, um Zugriffsprobleme (z. B. fehlendes root/`CAP_SYS_RAWIO`, oder eine `CONFIG_STRICT_DEVMEM`-Einschränkung des Kernels für einen bestimmten Registerbereich) vor dem Aufruf einer der Setup-Funktionen zu diagnostizieren.

Bei den klassischen BCM-Pi-Modellen wird dazu direkt `/dev/mem` geöffnet. Auf dem RP1 (Pi 5) wird stattdessen `/sys/bus/pci/devices` nach dem Eintrag durchsucht, dessen `vendor`-/`device`-Dateien `0x1de4`/`0x0001` enthalten (die PCI-Vendor-/Device-ID der RP1-Southbridge). Anschließend wird die `resource1`-Datei dieses Geräts im sysfs geöffnet und gemappt (PCI-BAR1, 4 MiB) – diese Datei ist das über PCIe bereitgestellte Registerfenster für GPIO/PWM/Clock und verhält sich dafür wie `/dev/mem` (gleiche Anforderung an root/`CAP_SYS_RAWIO`).

```C
enum WPIGlobalMemoryAccess wiringPiGlobalMemoryAccess(void)
```

``Rückgabewert``: Stufe des Speicherzugriffs

> WPI_GLOBAL_MEM_NONE (0)      ... `/dev/mem` (bzw. bei RP1 die PCIe-`resource1`-Datei) konnte gar nicht geöffnet/gemappt werden  
> WPI_GLOBAL_MEM_GPIO_ONLY (1) ... nur der GPIO-Registerbereich ist zugänglich  
> WPI_GLOBAL_MEM_GPIO_PWM (2)  ... GPIO-, PWM- und Clock-Registerbereich sind alle zugänglich

**Beispiel:**

```C
if (wiringPiGlobalMemoryAccess() < WPI_GLOBAL_MEM_GPIO_PWM) {
  printf("PWM-Funktionen sind auf diesem System eventuell nicht verfügbar.\n");
}
```

## Basisfunktionen

### pinMode

Ändert den Modus eines GPIO-Pins.
>>>
```C
void pinMode(int pin, int mode)
```  

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``mode``: Modus.  
 - INPUT ... Eingang  
 - OUTPUT ... Ausgang  
 - PWM_OUTPUT ... PWM Ausgang (Frequenz und Puls-Pause Verhältnis konfigurierbar)  
 - PWM_MS_OUTPUT ...  PWM Ausgang mit Modus MS (Mark/Space) (Ab Version 3)
 - PWM_BAL_OUTPUT ... PWM Ausgang mit Modus BAL (Balanced)  (Ab Version 3)
 - GPIO_CLOCK ... Frequenz Ausgang 
 - PM_OFF ... Freigabe

**Beispiel:**

```C
pinMode(17, OUTPUT);
```

**Support:**  
PM_OFF setzt den GPIO zurück (Input) und gibt ihn frei. PWM wird beendet.  
Raspberry Pi 5 unterstützt den PWM BAL (Balanced) Modus nicht. Bei PWM_OUTPUT wird der MS Modus aktiviert.
GPIO_CLOCK wird bei Raspberry Pi 5 (RP1) aktuell noch nicht unterstützt.

**PWM Ausgang**  
PWM_OUTPUT aktiviert den angegeben PWM Ausgang mit den Einstellungen: 
 - Modus: BAL-Balanced (Pi0-4), MS-Mark/Space (Pi 5)
 - Range: 1024  
 - Divider: 32  

Um sicher zu stellen, dass der Ausgang ohne aktiver Frequenz startet, sollte man vor der Aktivierung ``pwmWrite(PWM_GPIO, 0);`` ausführen. 
Danach können die entsprechenden Clock und Range Werte angepasst werden, ohne das bereits ungewollt eine Frequenz ausgegeben wird.


### pinMode


### digitalWrite

Setzt den Wert eines GPIO-Pins.
>>>
```C
void digitalWrite(int pin, int value)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``value``: Der logische Wert.  
 - HIGH ... Wert 1 (elektisch ~3,3 V)  
 - LOW ... Wert 0 (elektisch ~0 V / GND)

**Beispiel:**

```C
pinMode(17, OUTPUT);
DigitalWrite(17, HIGH);
```


### pullUpDnControl

Ändert den internen Pull-Up/Down Widerstand.  
>>>
```C
void pullUpDnControl (int pin, int pud)
```  

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``pud``: Der Widerstand.  
 - PUD_OFF ... Kein Widerstand   
 - PUD_UP ... Pull-Up Widerstand (~50 kOhm)
 - PUD_DOWN ... Pull-Down Widerstand (~50 kOhm)

**Beispiel:**

```C
pullUpDnControl(17, PUD_DOWN);
```


### digitalRead

Liest den Wert eines GPIO-Pins.
>>>
```C
int digitalRead(int pin)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``Rückgabewert``: Der logische gelesene Wert.  
> HIGH ... Wert 1  
> LOW ... Wert 0  

**Beispiel:**

```C
pinMode(17, INPUT);
pullUpDnControl(17, PUD_DOWN);
int value = digitalRead(17);
if (value==HIGH) 
{
    // your code
}
```


### setPadDrive

Setzt den Pad-Treiber (Ausgangstreiberstärke) für eine gesamte GPIO Pad-Gruppe.
>>>
```C
void setPadDrive(int group, int value)
```

``group``: Die zu konfigurierende Pad-Gruppe.
 - Beim Raspberry Pi 0-4 (BCM283x): `0`, `1` oder `2` — Gruppe 0 = GPIO 0-27, Gruppe 1 = GPIO 28-45, Gruppe 2 = GPIO 46-53.
 - Beim Raspberry Pi 5 (RP1) wird nur Gruppe `0` unterstützt und betrifft dabei alle GPIOs gleichzeitig; andere Werte werden ignoriert.
 - `-1` ist ein spezieller, reiner Lesewert: es wird nichts verändert, stattdessen wird die aktuell eingestellte Treiberstärke aller Pads/Pins auf der Konsole ausgegeben.

``value``: Die Treiberstärke, `0`-`7`, in 2 mA Schritten (`0` = 2 mA ... `7` = 16 mA).

**Support:**  
Beim Raspberry Pi 5 (RP1) bietet die Hardware nur 4 diskrete Treiberstufen. Der angeforderte Wert (`0`-`7`) wird daher auf die nächstliegende von RP1 unterstützte Stufe (2 mA, 4 mA, 8 mA oder 12 mA) abgebildet und gleichzeitig auf alle Pins angewendet — RP1 kennt keine getrennte Gruppensteuerung.  
`setPadDrive` steht auch über die Kommandozeile als `gpio drive <group> <value>` zur Verfügung.

**Beispiel:**

```C
setPadDrive(0, 7); // Gruppe 0 (GPIO 0-27) auf maximale Treiberstärke setzen (16 mA bei Pi 0-4 / 12 mA bei Pi 5)
```


### setPadDrivePin

Setzt den Pad-Treiber (Ausgangstreiberstärke) für einen einzelnen GPIO-Pin. Nur beim Raspberry Pi 5 (RP1) verfügbar; bei allen anderen Modellen hat der Aufruf keine Wirkung.
>>>
```C
void setPadDrivePin(int pin, int value)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``value``: Die Treiberstärke, `0`-`3` (`0` = 2 mA, `1` = 4 mA, `2` = 8 mA, `3` = 12 mA).

**Support:**  
Im Gegensatz zu `setPadDrive` betrifft diese Funktion immer nur den angegebenen Pin.  
`setPadDrivePin` steht auch über die Kommandozeile als `gpio drivepin <pin> <value>` zur Verfügung.

**Beispiel:**

```C
setPadDrivePin(17, 3); // Treiberstärke von GPIO 17 auf 12 mA setzen (nur Pi 5)
```


## Interrupts

### wiringPiISR

Registriert eine Interrupt Service Routine (ISR) bzw. Funktion die bei Flankenwechsel ausgeführt wird.
Es werden bei dieser klassischen Version keine Parameter and die ISR übergeben.  

>>>
```C
int wiringPiISR(int pin, int mode, void (*function)(void));
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``mode``: Auslösende Flankenmodus
 - INT_EDGE_RISING ... Steigende Flanke  
 - INT_EDGE_FALLING ... Fallende Flanke  
 - INT_EDGE_BOTH ... Steigende und fallende Flanke  

``*function``: Funktionspointer für ISR  
``Rückgabewert``:   
 > 0 ... Erfolgreich  
<!-- > <>0 ... Fehler, zur Zeit nicht implementiert -->

Beispiel siehe [wiringPiISRStop](#wiringPiISRStop).

### wiringPiISR2

Registriert eine Interrupt Service Routine (ISR) bzw. Funktion die bei Flankenwechsel ausgeführt wird.
Es werden erweiterte Parameter an die ISR übergeben.

>>>
```C
int wiringPiISR2(int pin, int edgeMode, void (*function)(struct WPIWfiStatus wfiStatus, void* userdata), unsigned long debounce_period_us, void* userdata);
```

``pin``: Der gewünschte Pin (BCM\-, WiringPi\- oder Pin\-Nummer).  

``edgeMode``: Auslösender Flankenmodus

 - INT_EDGE_RISING ... Steigende Flanke  
 - INT_EDGE_FALLING ... Fallende Flanke  
 - INT_EDGE_BOTH ... Steigende und fallende Flanke  

``*function``: Funktionspointer für ISR mit Parameter struct WPIWfiStatus und einem Pointer:   
```C
struct WPIWfiStatus {
    int statusOK;               // -1: error (return of 'poll' command), 0: timeout, 1: irq processed, next data values are valid if needed
    unsigned int pinBCM;        // gpio as BCM pin
    int edge;                   // INT_EDGE_FALLING or INT_EDGE_RISING
    long long int timeStamp_us; // time stamp in microseconds
};
```
 
``debounce_period_us``: Entprellzeit in Microsekunden, 0 schaltet das Entprellen ab  
``userdata``: Pointer der beim Aufruf der ISR übergeben wird     

``Rückgabewert``:   
 > 0 ... Erfolgreich  
<!-- > <>0 ... Fehler, zur Zeit nicht implementiert -->

 Beispiel siehe [waitForInterrupt2](#waitForInterrupt2).

### wiringPiISRStop

Deregistriert die Interrupt Service Routine (ISR) auf einem Pin.

>>>
```C
int wiringPiISRStop (int pin);
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``Rückgabewert``:  

> 0 ... Erfolgreich  
<!-- > <>0 ... Fehler, zur Zeit nicht implementiert -->


**Beispiel:**

>>>
```C
static volatile int edgeCounter;

static void isr(void) {
  edgeCounter++;
}

int main (void) {
    wiringPiSetupPinType(WPI_PIN_BCM);
    edgeCounter = 0;

    wiringPiISR(17, INT_EDGE_RISING, &isr);

    Sleep(1000);
    printf("%d rising edges\n", edgeCounter);

    wiringPiISRStop(17);
}
```


### waitForInterrupt

Funktion ist nicht mehr verfügbar, es wird nur noch die ``waitForInterrupt2`` unterstützt!


### waitForInterrupt2

Wartet auf einen Aufruf der Interrupt Service Routine (ISR) mit Timeout und Entprellzeit in Mikrosekunden.  
Blockiert das Programm bis zum Eintreffen der auslösenden Flanke oder bis zum Ablauf des Timeouts.  
Diese Funktion sollte nicht verwendet werden.

>>>
```C
struct WPIWfiStatus wfiStatus waitForInterrupt2(int pin, int edgeMode, int ms, unsigned long debounce_period_us)
```

``pin``: Der gewünschte Pin (BCM\-, WiringPi\- oder Pin\-Nummer).  
``edgeMode``: Auslösender Flankenmodus

 - INT_EDGE_RISING ... Steigende Flanke  
 - INT_EDGE_FALLING ... Fallende Flanke  
 - INT_EDGE_BOTH ... Steigende und fallende Flanke  
 
``ms``: Timeout in Milisekunden.
 - \-1 ... Warten ohne Timeout
 - 0 ... Wartet nicht
 - 1-n ... Wartet maximal n Millisekunden
 
``debounce_period_us``: Entprellzeit in Microsekunden, 0 schaltet Entprellen ab.  

``Rückgabewert``:
```C
struct WPIWfiStatus {
    int statusOK;               // -1: error (return of 'poll' command), 0: timeout, 1: irq processed, next data values are valid if needed
    unsigned int pinBCM;        // gpio as BCM pin
    int edge;                   // INT_EDGE_FALLING or INT_EDGE_RISING
    long long int timeStamp_us; // time stamp in microseconds
};
```  

**Beispiel:**

```C
/*
 * isr_debounce.c:
 *	Wait for Interrupt test program  WiringPi >=3.16 - ISR2 method
 *
 *
 */

#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <stdlib.h>
#include <unistd.h>
#include <wiringPi.h>
#include <time.h>

#define BOUNCETIME 3000 // microseconds
#define BOUNCETIME_WFI  300
#define TIMEOUT    10000
//*************************************
// BCM pins
// IRQpin : setup as input with internal pullup. Connected with push button to GND with 1K resistor in series.
// OUTpin : connected to a LED with 470 Ohm resistor in series to GND. Toggles LED with every push button pressed.
//*************************************
#define IRQpin     16
#define OUTpin     12

int toggle = 0;

static void wfi(struct WPIWfiStatus wfiStatus, void* userdata) {
//  struct timeval now;
  long long int timenow, diff;
  struct timespec curr;
  char *edgeType;

  if (clock_gettime(CLOCK_MONOTONIC, &curr) == -1) {
        printf("clock_gettime error");
        return;
  }

  timenow = curr.tv_sec * 1000000LL + curr.tv_nsec/1000L; // convert to microseconds
  diff = timenow - wfiStatus.timeStamp_us;
  if (wfiStatus.edge == INT_EDGE_RISING)
      edgeType = "rising";
  else if (wfiStatus.edge == INT_EDGE_FALLING)
      edgeType = "falling";
  else
      edgeType = "none";
  printf("gpio BCM = %d, IRQ edge = %s, timestamp = %lld microseconds, timenow = %lld, diff = %lld\n", wfiStatus.pinBCM, edgeType, wfiStatus.timeStamp_us, timenow, diff);
  if (toggle == 0) {
    digitalWrite (OUTpin, HIGH);
    toggle = 1;
  }
  else {
    digitalWrite (OUTpin, LOW);
    toggle = 0;
  }
}


int main (void)
{
  int major, minor;
  wiringPiVersion(&major, &minor);
  printf("\nISR debounce test (WiringPi %d.%d)\n\n", major, minor);

  wiringPiSetupGpio();
  pinMode(IRQpin, INPUT);
  // pull up/down mode (PUD_OFF, PUD_UP, PUD_DOWN) => down
  pullUpDnControl(IRQpin, PUD_UP);
  pinMode(OUTpin, OUTPUT);
  digitalWrite (OUTpin, LOW) ;

  printf("Testing waitForInterrupt on both edges IRQ @ GPIO%d, timeout is %d\n", IRQpin, TIMEOUT);
  struct WPIWfiStatus wfiStatus = waitForInterrupt2(IRQpin, INT_EDGE_BOTH, TIMEOUT, BOUNCETIME_WFI);
  if (wfiStatus.statusOK < 0) {
    printf("waitForInterrupt returned error\n");
    pinMode(OUTpin, INPUT);
    return 0;
  }
  else if (wfiStatus.statusOK == 0) {
    printf("waitForInterrupt timed out\n\n");
  }
  else {
    if (wfiStatus.edge == INT_EDGE_FALLING)
        printf("waitForInterrupt: GPIO pin %d falling edge fired at %lld microseconds\n\n", wfiStatus.pinBCM, wfiStatus.timeStamp_us);
    else
        printf("waitForInterrupt: GPIO pin %d rising edge fired at %lld microseconds\n\n", wfiStatus.pinBCM, wfiStatus.timeStamp_us);
  }
  
  printf("Testing IRQ @ GPIO%d on both edges and bouncetime %d microseconds. Toggle LED @ GPIO%d on IRQ.\n\n", IRQpin, BOUNCETIME, OUTpin);
  printf("To stop program hit return key\n\n");

  wiringPiISR2(IRQpin, INT_EDGE_BOTH, &wfi, BOUNCETIME, NULL); 

  getc(stdin);

  wiringPiISRStop (IRQpin);
  pinMode(OUTpin, INPUT);

  return 0;
}
```

Ausgabe am Terminal:

```
pi@RaspberryPi:~/wiringpi-test-v3.16 $ gcc -o isr_debounce isr_debounce.c -l wiringPi
pi@RaspberryPi:~/wiringpi-test-v3.16 $ ./isr_debounce

ISR debounce test (WiringPi 3.16)

Testing waitForInterrupt on both edges IRQ @ GPIO16, timeout is 10000
waitForInterrupt: GPIO pin 16 falling edge fired at 256522528012 microseconds

Testing IRQ @ GPIO16 on both edges and bouncetime 3000 microseconds. Toggle LED @ GPIO12 on IRQ.

To stop program hit return key

gpio BCM = 16, IRQ edge = rising, timestamp = 256522668010 microseconds, timenow = 256522668017, diff = 7
gpio BCM = 16, IRQ edge = falling, timestamp = 256536364014 microseconds, timenow = 256536364021, diff = 7
gpio BCM = 16, IRQ edge = rising, timestamp = 256536952011 microseconds, timenow = 256536952018, diff = 7
gpio BCM = 16, IRQ edge = falling, timestamp = 256537856010 microseconds, timenow = 256537856016, diff = 6
gpio BCM = 16, IRQ edge = rising, timestamp = 256538744011 microseconds, timenow = 256538744018, diff = 7
gpio BCM = 16, IRQ edge = falling, timestamp = 256539664010 microseconds, timenow = 256539664017, diff = 7
gpio BCM = 16, IRQ edge = rising, timestamp = 256540516010 microseconds, timenow = 256540516016, diff = 6
gpio BCM = 16, IRQ edge = falling, timestamp = 256541560013 microseconds, timenow = 256541560022, diff = 9
gpio BCM = 16, IRQ edge = rising, timestamp = 256542360010 microseconds, timenow = 256542360016, diff = 6
gpio BCM = 16, IRQ edge = falling, timestamp = 256543320012 microseconds, timenow = 256543320020, diff = 8
gpio BCM = 16, IRQ edge = rising, timestamp = 256544092021 microseconds, timenow = 256544092029, diff = 8
^C
pi@RaspberryPi:~/wiringpi-test-v3.16 $
```

### pulseInNS / pulseIn

Misst die Länge eines einzelnen Pulses (HIGH- oder LOW-Pegel) an einem GPIO-Pin.
>>>
```C
unsigned long long pulseInNS(int pin, int level, unsigned long long timeout_ns)
unsigned int        pulseIn   (int pin, int level, unsigned int       timeout_us)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``level``: Welcher Puls gemessen werden soll.
 - HIGH ... Wartet, bis der Pin von LOW auf HIGH wechselt, startet die Zeitmessung und wartet dann auf den Wechsel zurück auf LOW.
 - LOW ... Wie oben, jedoch für einen LOW-Puls (HIGH → LOW → HIGH).

``timeout_ns`` / ``timeout_us``: Bricht ab und gibt `0` zurück, wenn innerhalb dieser Zeit kein vollständiger Puls erkannt wird.  
``Rückgabewert``: Die gemessene Pulslänge, oder `0` bei Timeout.
 - `pulseInNS`: ``timeout_ns`` in Nanosekunden, Rückgabewert in **Nanosekunden** (Auflösung der Kernel-Edge-Timestamps).
 - `pulseIn`: ``timeout_us`` in **Mikrosekunden**, Rückgabewert in **Mikrosekunden** (entspricht Arduinos `pulseIn()`-Konvention).

**Support:**  
`pulseIn`/`pulseInNS` registrieren intern für die Dauer des Aufrufs eine eigene ISR (über `wiringPiISR2`) und melden sie danach wieder ab — nicht auf einem Pin verwenden, der bereits über `wiringPiISR`/`wiringPiISR2` eine ISR registriert hat.  

**Beispiel:**

```C
pinMode(17, INPUT);
unsigned int us = pulseIn(17, HIGH, 1000); // bis zu 1000us auf einen HIGH-Puls warten
if (us == 0)
    printf("Timeout, kein Puls erkannt\n");
else
    printf("Pulslaenge: %u us\n", us);
```


### frequencyIn

Misst die Frequenz eines Signals an einem GPIO-Pin, indem steigende Flanken über ein festes Zeitfenster gezählt werden.
>>>
```C
unsigned long long frequencyIn(int pin, unsigned long window_ms)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``window_ms``: Messfenster in Millisekunden. Die Funktion registriert dafür eine ISR für steigende Flanken (`INT_EDGE_RISING`), wartet `window_ms`, und meldet die ISR danach wieder ab.  
``Rückgabewert``: Die gemessene Frequenz in Hz, berechnet aus der Zeitspanne zwischen der ersten und letzten erfassten Flanke (nicht aus der Fensterlänge selbst). Liefert `0`, wenn während des Fensters weniger als 2 Flanken erfasst wurden.

**Support:**  
Es werden ausschließlich steigende Flanken gezählt; es gibt keinen Parameter, um fallende oder beide Flanken auszuwählen.  
`window_ms` sollte groß genug gewählt werden, um genügend Flanken zu erfassen — bei sehr niedrigen Frequenzen kann ein kurzes Fenster weniger als 2 Flanken liefern und `0` zurückgeben.  
Wie `pulseIn`/`pulseInNS` registriert auch `frequencyIn` für die Dauer des Aufrufs eine eigene ISR — nicht auf einem Pin verwenden, der bereits eine ISR registriert hat.

**Beispiel:**

```C
pinMode(17, INPUT);
unsigned long long freq = frequencyIn(17, 200); // Messung über ein 200ms Fenster
printf("Frequenz: %llu Hz\n", freq);
```


## Hardware PWM (Pulsweitenmodulation)

Verfügbare GPIOs:  https://pinout.xyz/pinout/pwm

### pwmWrite

Verändert den PWM Wert des Pins. Mögliche Werte sind 0-{PWM Range} 

>>>
```C
pwmWrite(int pin, int value)
```

``pin``: Der gewünschte Pin (BCM-, WiringPi- oder Pin-Nummer).  
``value``: PWM Wert

### pwmSetRange

Setzt den Bereich für den PWM-Wert für alle PWM Pins bzw. PWM Kanäle.  
Für die Berechnung der PWM Frequenz (M/S Mode) gilt 19200/divisor/range.
Bei Befehl ``pinMode(pin,PWM_OUTPUT)`` wird automatisch der Wert 1024 für den Teiler gesetzt. 

>>>
```C
pwmSetRange (unsigned int range)
```

``range``: PWM Range

**Hinweis:**

Auf dem Raspberry Pi 5 (RP1) kann ein PWM-Kanal an die gemeinsamen Range-/Duty-Register gebunden werden (`BIND`-Flag). Ist das `BIND`-Flag eines Kanals beim Aufruf von `pwmSetRange`/`pwmSetChannelRange` bereits gesetzt, wird der Duty-Wert des Kanals von `COMMON_DUTY` übernommen und `BIND` automatisch gelöscht, bevor die neue Range gesetzt wird. WiringPi selbst setzt `BIND` nie – das betrifft nur den Fall, dass ein anderes Programm es vorher aktiviert hat.

### pwmSetMode

Setzt den PWM Modus für alle PWM Pins bzw. PWM Kanäle.   

>>>
```C
pwmSetMode(int mode);
```

``mode``: PWM Modus
 - PWM_MODE_MS ... Mark/Space Modus (PWM Frequenz fix)  
 - PWM_MODE_BAL ... Balanced Modus (PWM Frequenz variabel)

**Support:**  
Raspberry Pi 5 unterstützt den Balanced Modus nicht!


### pwmSetClock

Setzt den Teiler für den PWM Basistakt. Der Basistakt ist für alle Raspberry Pis auf 1900 kHz normiert.  
Für die Berechnung der PWM Frequenz (M/S Mode) gilt 19200/divisor/range.
Bei Befehl ``pinMode(pin,PWM_OUTPUT)`` wird automatisch der Wert 32 für den Teiler gesetzt. 

>>>
```C
pwmSetClock(int divisor)
```

``divisor``: Teiler  (Raspberry Pi 4: 1-1456, alle anderen 1-4095) 
- 0 ... Deaktivert den PWM Takt bei Raspberry Pi 5, bei anderen Pi's wird divisor 1 benutzt    

**Support:**  
Der Raspberry Pi 4 hat aufgrund seines höheren internen Basistakt nur einen Einstellbereich von 1-1456.  
Ansonsten gilt 0-4095 für einen gültigen Teiler.


**Beispiel:**

```C
int main (void) {
    wiringPiSetupGpio() ;

    pwmSetRange(1024);
    pwmSetClock(35);
    pwmWrite(18, 512);
    pinMode(18, PWM_MS_OUTPUT);
    double freq = 19200.0/(double)pwmc/(double)pwmr;
    printf("PWM 50%% @ %g kHz", freq);
    delay(250);
    pinMode(18, PM_OFF);
}
```


## I2C - Bus


``wiringPiI2CRawWrite`` und ``wiringPiI2CRawRead`` sind die neuen Funktionen der Version 3 mit denen nun direkt I2C-Daten gesendet und gelesen weden können.  
Die anderen Schreib- und Lese-Funktionen verwenden das SMBus-Protokoll, das üblicherweise bei I2C-Chips Verwendung findet.


### wiringPiI2CSetup

Öffnet den default I2C-Bus und adressiert das angegebene Gerät / Slave.

>>>
```C
wiringPiI2CSetup(const int devId)
```

``devId``: I2C-Gerät / Slave Adresse.  
``Rückgabewert``:  Datei Handle zum I2C-Bus   
> -1 ... Fehler bzw. EXIT (Programm Beendigung)

**Beispiel**
>>>
```C
int fd = wiringPiI2CSetup(0x20);
```


### wiringPiI2CSetupInterface

Öffnet den angebenen I2C-Bus und adressiert das angegebene I2C-Gerät / Slave.

>>>
```C
wiringPiI2CSetupInterface(const char *device, int devId)
```

``devId``: I2C-Gerät / Slave Adresse.  
``Rückgabewert``:  Datei Handle zum I2C-Bus   
> -1 ... Fehler bzw. EXIT (Programm Beendigung)

**Beispiel**
>>>
```C
int fd = wiringPiI2CSetupInterface("/dev/i2c-1", 0x20);
```


### wiringPiI2CWrite

Einfaches schreiben auf einen I2C-Slave. Manche Geräte benötigen keine Adressierung eines Registers.

### wiringPiI2CWriteReg8

Schreibt 8-Bit Daten auf ein Register am Geräte.

### wiringPiI2CWriteReg16

Schreibt 16-Bit Daten auf ein Register am Geräte.

### wiringPiI2CWriteBlockData

Schreibt entsprechend der angeben Größe Daten auf ein Register am Geräte.

### wiringPiI2CRawWrite

Schreiben von Daten zu einem I2C-Slave.

>>>
```C
int wiringPiI2CRawWrite(int fd, const uint8_t *values, uint8_t size)
```

``fd``: Datei Handle.  
``values``: Quellpuffer.  
``size``: Anzahl der Bytes die vom Quellpuffer geschrieben werden sollen.  
``Rückgabewert``:  Anzahl der Bytes die geschrieben wurden.

**Beispiel**
>>>
```C
int fd = wiringPiI2CSetup(I2C_ADDR);
if (fd>0) {
    uint8_t i2cvalue = 0x55;
    int result = wiringPiI2CRawWrite(fd, &i2cvalue, 1);
    if (1 == result) {
        // 1 byte from i2cvalue send to I2C_ADDR slave  
    } else {
        // error
    }
} else {
    // error
}
```


### wiringPiI2CRead

Einfaches lesen vom I2C-Slave. Manche Geräte benötigen keine Adressierung eines Registers.

### wiringPiI2CReadReg8

Liest 8-Bit Daten vom Register am Geräte.


### wiringPiI2CReadReg16

Liest 16-Bit Daten vom Register am Geräte.


### wiringPiI2CReadBlockData

Liest entsprechend der angeben Größe Daten vom Register am Geräte.


### wiringPiI2CRawRead

Lesen von Daten von einem I2C-Slave.

>>>
```C
int wiringPiI2CRawRead(int fd, uint8_t *values, uint8_t size)
```

``fd``: Datei Handle.  
``values``: Zielpuffer.  
``size``: Anzahl der Bytes die in den Zielpuffer gelesen werden sollen.  
``Rückgabewert``:  Anzahl der Bytes die gelesen wurden.

**Beispiel**
>>>
```C
int fd = wiringPiI2CSetup(I2C_ADDR);
if (fd>0) {
    uint8_t i2cvalue;
    int result = wiringPiI2CRawRead(fd, &i2cvalue, 1);
    if (1 == result) {
        // 1 byte received from I2C_ADDR and stored to i2cvalue  
    } else {
        // error
    }
} else {
    // error
}
```


## SPI - Bus

Funktionen die mit ``wiringPiSPIx`` beginnen sind neu in der Version 3, mit ihnen kann auch die SPI-Bus Nummer angegeben werden. 
Dies ist vorallem nützlich für das Compute Module das über mehere SPI-Busse (0-7) verfügt.
Die alten Funktionen bleiben erhalten beziehen sich allerdings immer auf den SPI Bus 0 der am 40-GPIO Anschluss verfügbar ist.


### wiringPiSPISetup / wiringPiSPISetupMode / wiringPiSPIxSetupMode

Öffnet den angegebenen SPI-Bus.

>>>
```C
int wiringPiSPISetup(int channel, int speed)

int wiringPiSPISetupMode(int channel, int speed, int mode)

int wiringPiSPIxSetupMode(const int number, const int channel, const int speed, const int mode)
```

``number``: SPI Nummer (typisch 0, bei Compute Modul 0-6).  
``channel``: SPI Kanal (typisch 0 oder 1, bei Compute Modul oder entsprechenden overlay 0-4).  
``speed``: SPI Taktrate.  
``mode``: SPI Modus (https://www.kernel.org/doc/Documentation/spi/spidev).  
``Rückgabewert``:  Datei Handle zum SPI-Bus  
> -1 ... Fehler bzw. EXIT (Programm Beendigung)

**Beispiel**
>>>
```C
const int spiChannel = 1;
const int spiSpeedInit = 250000; // Hz
int hSPI;

if ((hSPI = wiringPiSPISetup (spiChannel, spiSpeed)) < 0) {
    //error
}

//operate SPI

wiringPiSPIClose(spiChannel);
```

### wiringPiSPIDataRW / wiringPiSPIxDataRW 

Eine synchrone Schreibe- und Leseoperation am geöffneten SPI Bus wird duchgeführt. Dabei werden die gesendetet Daten von dem empfangenen überschrieben. 

>>>
```C
int wiringPiSPIDataRW (int channel, unsigned char *data, int len)
int wiringPiSPIxDataRW (const int number, const int channel, unsigned char *data, const int len)
```

``number``: SPI Nummer (typisch 0, bei Compute Modul 0-7).  
``channel``: SPI Kanal (typisch 0 oder 1, bei Compute Modul 0-3).  
``data``: Datenpuffer  
``len``: Größe von ``data`` Puffer bzw. der Daten.  
``Rückgabewert``:  Rückgabewert des ``ioctl`` Befehls (https://man7.org/linux/man-pages/man2/ioctl.2.html)  
<0 ... Fehler, siehe ``errno`` für Fehlernummer

**Beispiel**
>>>
```C
const int spiChannel = 1;
const int spiSpeedInit = 250000; // Hz
int hSPI;

if ((hSPI = wiringPiSPIxSetupMode (0, spiChannel, spiSpeed, 0)) < 0) {
    //error
}
unsigned char spiData[3];
int returnvalue;

spiData[0] = 0b11010000;
spiData[1] = 0;
spiData[2] = 0;
returnvalue = wiringPiSPIxDataRW(0, spiChannel, spiData, 3);
if (returnvalue<=0) {
  printf("SPI transfer error: %d\n", errno);
}

wiringPiSPIxClose(0, spiChannel);
```

### wiringPiSPIGetFd / wiringPiSPIxGetFd

Liefert den Datei Handel zum geöffneten SPI-Bus. Um z.B. eigene SPI-Funktion aufrufen zu können.

>>>
```C
int wiringPiSPIGetFd(int channel)
int wiringPiSPIxGetFd(const int number, int channel)
```

``number``: SPI Nummer (typisch 0, bei Compute Modul 0-7).  
``channel``: SPI Kanal (typisch 0 oder 1, bei Compute Modul 0-3).  
``Rückgabewert``:  Datei Handle zum SPI-Bus  
> -1 ... Ungültig bzw. nicht geöffnet 

**Beispiel**
>>>
```C
const int spiChannel = 1;
const int spiSpeedInit = 250000; // Hz
int hSPI;

if ((hSPI = wiringPiSPISetup (spiChannel, spiSpeed)) < 0) {
    //error
}

int fd_spi = wiringPiSPIGetFd(spiChannel);

wiringPiSPIClose(spiChannel);
```
