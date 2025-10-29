# Waveshare Relay Board Plugin pre Domoticz (gpiod)

Plugin na ovládanie Waveshare RPi Relay Board (B) cez Domoticz pomocou modernej `gpiod` knižnice.

## ✨ Funkcie

- ✅ Ovládanie 8 relé kanálov cez GPIO
- ✅ Použitie modernej `libgpiod` (náhrada za deprecated WiringPi/sysfs)
- ✅ Active LOW logika (správne pre Waveshare Relay Board)
- ✅ Automatické vytvorenie 8 switch zariadení v Domoticz
- ✅ Minimálna inštalácia - len jeden balík

## 📋 Požiadavky

- Raspberry Pi (testované na RPi 3/4/5)
- Debian 13 alebo novší / Raspberry Pi OS
- Domoticz 2025.2 alebo novší
- Waveshare RPi Relay Board (B)
- Python 3.x (už nainštalované v systéme)

## 🔌 GPIO Mapping

| Relé    | BCM GPIO | Fyzický Pin |
|---------|----------|-------------|
| Relay 1 | GPIO 5   | Pin 29      |
| Relay 2 | GPIO 6   | Pin 31      |
| Relay 3 | GPIO 13  | Pin 33      |
| Relay 4 | GPIO 16  | Pin 36      |
| Relay 5 | GPIO 19  | Pin 35      |
| Relay 6 | GPIO 20  | Pin 38      |
| Relay 7 | GPIO 21  | Pin 40      |
| Relay 8 | GPIO 26  | Pin 37      |

**Poznámka:** Relé sú ACTIVE LOW - GPIO LOW (0) = Relé ZAP, GPIO HIGH (1) = Relé VYP

## 📥 Inštalácia

### Automatická inštalácia (odporúčané)

```bash
# Stiahni súbory
cd ~
# Tu prekopíruj plugin.py a install.sh do tohto adresára

# Spusti inštalačný skript
chmod +x install.sh
sudo ./install.sh
```

### Manuálna inštalácia

```bash
# 1. Nainštaluj python3-gpiod
sudo apt update
sudo apt install -y python3-gpiod

# 2. Vytvor plugin adresár
sudo mkdir -p /home/pi/domoticz/plugins/WaveshareRelayGPIOD

# 3. Skopíruj plugin
sudo cp plugin.py /home/pi/domoticz/plugins/WaveshareRelayGPIOD/

# 4. Nastav práva
sudo chown -R pi:pi /home/pi/domoticz/plugins/WaveshareRelayGPIOD
sudo chmod +x /home/pi/domoticz/plugins/WaveshareRelayGPIOD/plugin.py

# 5. Reštartuj Domoticz
sudo systemctl restart domoticz
```

## ⚙️ Konfigurácia v Domoticz

1. Otvor Domoticz web rozhranie (http://[IP_ADRESA]:8080)
2. Choď do **Setup → Hardware**
3. Pridaj nový hardvér:
   - **Name:** Relay Board (alebo čokoľvek chceš)
   - **Type:** Waveshare Relay Board (gpiod)
   - **GPIO Chip:** gpiochip0 (default)
4. Klikni **Add**
5. Plugin automaticky vytvorí 8 switch zariadení (Relay 1-8)
6. Zariadenia nájdeš v **Switches** sekcii

## 🎮 Použitie

Po pridaní hardvéru sa objavia 8 prepínačov:
- **Relay 1** až **Relay 8**

Každý prepínač má dva stavy:
- **ON** (zelená) = Relé zapnuté (GPIO LOW)
- **OFF** (šedá) = Relé vypnuté (GPIO HIGH)

Môžeš ich ovládať:
- Cez web rozhranie
- Cez scény a scripty
- Cez API
- Cez mobilnú aplikáciu

## 🐛 Riešenie problémov

### Plugin sa nezobrazuje v Domoticz

```bash
# Skontroluj Domoticz log
tail -f /tmp/domoticz.log

# Skontroluj či je plugin správne nainštalovaný
ls -la /home/pi/domoticz/plugins/WaveshareRelayGPIOD/

# Reštartuj Domoticz
sudo systemctl restart domoticz
```

### Relé nereagujú

```bash
# Skontroluj či python3-gpiod je nainštalované
dpkg -l | grep gpiod

# Skontroluj oprávnenia GPIO
ls -la /dev/gpiochip*

# Otestuj GPIO manuálne
sudo gpioinfo gpiochip0 | grep -E "(5|6|13|16|19|20|21|26)"
```

### Chyba "Permission denied" na GPIO

```bash
# Pridaj Domoticz používateľa do gpio skupiny
sudo usermod -a -G gpio pi

# Alebo pre vlastného používateľa
sudo usermod -a -G gpio domoticz

# Reštartuj systém
sudo reboot
```

### GPIO sú už použité

```bash
# Zisti ktorý proces používa GPIO
sudo lsof | grep gpiochip

# Uvoľni GPIO
sudo gpioset gpiochip0 5=1 6=1 13=1 16=1 19=1 20=1 21=1 26=1
```

## 🔧 Pokročilé nastavenia

### Zmena GPIO Chip

Ak používaš iné GPIO zariadenie, môžeš zmeniť `GPIO Chip` parameter v nastaveniach hardvéru:
- `gpiochip0` - hlavný GPIO chip (default)
- `gpiochip1` - dodatočný GPIO expandér
- atď.

### Testovanie GPIO mimo Domoticz

```bash
# Nainštaluj gpio tools
sudo apt install gpiod

# Zisti informácie o GPIO
gpioinfo gpiochip0

# Nastav GPIO 5 na LOW (relé ZAP)
gpioset gpiochip0 5=0

# Nastav GPIO 5 na HIGH (relé VYP)
gpioset gpiochip0 5=1

# Otestuj všetky relé naraz
gpioset gpiochip0 5=0 6=0 13=0 16=0 19=0 20=0 21=0 26=0  # Všetky ZAP
gpioset gpiochip0 5=1 6=1 13=1 16=1 19=1 20=1 21=1 26=1  # Všetky VYP
```

## 📚 Technické detaily

### Prečo gpiod namiesto WiringPi?

- **WiringPi** je deprecated a neudržiavaný od 2019
- **sysfs GPIO interface** (/sys/class/gpio) je deprecated od kernel 4.8
- **gpiod** je moderný, oficiálne podporovaný spôsob prístupu k GPIO
- **libgpiod** je súčasťou Linux kernelu a aktívne udržiavaná

### Active LOW logika

Waveshare Relay Board používa optočleny s ACTIVE LOW logikou:
- GPIO **HIGH (1)** = optočlen nevedie = relé **VYP**
- GPIO **LOW (0)** = optočlen vedie = relé **ZAP**

Plugin automaticky invertuje logiku, takže v Domoticz:
- Switch **ON** = GPIO LOW = Relé **ZAP** ✅
- Switch **OFF** = GPIO HIGH = Relé **VYP** ✅

## 📖 Referencie

- [Waveshare RPi Relay Board (B) Wiki](https://www.waveshare.com/wiki/RPi_Relay_Board_(B))
- [libgpiod Documentation](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/about/)
- [Domoticz Python Plugin API](https://www.domoticz.com/wiki/Developing_a_Python_plugin)
- [GPIO Character Device](https://www.kernel.org/doc/html/latest/driver-api/gpio/using-gpio.html)

## 📝 Licencia

MIT License - voľne použiteľné pre komerčné aj nekomerčné účely.

## 👨‍💻 Autor

Custom plugin pre Domoticz 2025.2 + Debian 13

## 🆘 Podpora

Pri problémoch:
1. Skontroluj `/tmp/domoticz.log`
2. Otestuj GPIO manuálne pomocou `gpioset`
3. Skontroluj `dmesg` pre kernel chyby
4. Over správnosť zapojenia podľa Waveshare wiki

---

**Verzia:** 1.0.0  
**Posledná aktualizácia:** Október 2025
