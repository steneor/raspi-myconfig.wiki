# installation i2c

## Installation test sur PI3B+

```
apt install i2c-tools
```



## Configuration

Avec raspi-config -> 3 Interface Options -> P5 I2C Eneble/disable ...  -> activer I2C

Ce qui rajoute dans /boot/config.txt
dtparam=i2c_arm=on

Pour utiliser le port i2c0 (pin physique 27 et 28)rajouter dans /boot/config.txt
dtoverlay=i2c0

Puis reboot

## Test

Test avec mpc23017 connecté sur i2c0 (pin physique 27 et 28) (gpio bcm 0 et 1)
``root@PI4old:~ # gpio readall`
 `+-----+-----+---------+------+---+---Pi 3B+-+---+------+---------+-----+-----+`
 `| BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |`
 `+-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+`
 `|     |     |    3.3v |      |   |  1 || 2  |   |      | 5v      |     |     |`
 `|   2 |   8 |   SDA.1 | ALT0 | 1 |  3 || 4  |   |      | 5v      |     |     |`
 `|   3 |   9 |   SCL.1 | ALT0 | 1 |  5 || 6  |   |      | 0v      |     |     |`
 `|   4 |   7 | GPIO. 7 |   IN | 1 |  7 || 8  | 1 | ALT0 | TxD     | 15  | 14  |`
 `|     |     |      0v |      |   |  9 || 10 | 1 | ALT0 | RxD     | 16  | 15  |`
 `|  17 |   0 | GPIO. 0 |   IN | 0 | 11 || 12 | 0 | IN   | GPIO. 1 | 1   | 18  |`
 `|  27 |   2 | GPIO. 2 |   IN | 0 | 13 || 14 |   |      | 0v      |     |     |`
 `|  22 |   3 | GPIO. 3 |   IN | 0 | 15 || 16 | 0 | IN   | GPIO. 4 | 4   | 23  |`
 `|     |     |    3.3v |      |   | 17 || 18 | 0 | IN   | GPIO. 5 | 5   | 24  |`
 `|  10 |  12 |    MOSI |   IN | 0 | 19 || 20 |   |      | 0v      |     |     |`
 `|   9 |  13 |    MISO |   IN | 0 | 21 || 22 | 0 | IN   | GPIO. 6 | 6   | 25  |`
 `|  11 |  14 |    SCLK |   IN | 0 | 23 || 24 | 1 | IN   | CE0     | 10  | 8   |`
 `|     |     |      0v |      |   | 25 || 26 | 1 | IN   | CE1     | 11  | 7   |`
 `|   0 |  30 |   SDA.0 | ALT0 | 1 | 27 || 28 | 1 | ALT0 | SCL.0   | 31  | 1   |`
 `|   5 |  21 | GPIO.21 |   IN | 1 | 29 || 30 |   |      | 0v      |     |     |`
 `|   6 |  22 | GPIO.22 |   IN | 1 | 31 || 32 | 0 | IN   | GPIO.26 | 26  | 12  |`
 `|  13 |  23 | GPIO.23 |   IN | 0 | 33 || 34 |   |      | 0v      |     |     |`
 `|  19 |  24 | GPIO.24 |   IN | 0 | 35 || 36 | 0 | IN   | GPIO.27 | 27  | 16  |`
 `|  26 |  25 | GPIO.25 |   IN | 0 | 37 || 38 | 0 | IN   | GPIO.28 | 28  | 20  |`
 `|     |     |      0v |      |   | 39 || 40 | 0 | IN   | GPIO.29 | 29  | 21  |`
 `+-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+`
 `| BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |`
 `+-----+-----+---------+------+---+---Pi 3B+-+---+------+---------+-----+-----+``



`root@PI3:~ # i2cdetect -y 0`
     `0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f`
`00:          -- -- -- -- -- -- -- -- -- -- -- -- --`
`10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`20: 20 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --`
`70: -- -- -- -- -- -- -- --`

Pour un bon usage de commande de carte à relais: Nota après  un démarrage toutes les GPIO sont en entrée
D'abord mettre les gpio à 1
Puis mettre les GPIO en sortie
Puis mettre le GPIO souhaité à 0

root@pi3~ # i2cset -y 0 0x20 0x12 0xff    # registre 0x12 GPIOA tous à 1
root@pi3~ #  i2cset -y 0 0x20 0x00 0x00  # registre 0x00 PORTA tous en sortie
root@pi3~ # i2cset -y 0 0x20 0x12 0xfe   # registre 0x12 GPIOA tous à 0b0000 0001



La correspondance adresses<=>registre est modifiable selon 2  configurations pour le mcp23017 (cf datasheet page 12). On utilisera le  mode par défaut :

| Adresse | Nom du registre | Valeur par défaut | description                                                  |
| ------- | --------------- | ----------------- | ------------------------------------------------------------ |
| 0x00    | IODIRA          | 0b11111111        | PORTA : broche en entrée (1) ou sortie (0)                   |
| 0x01    | IODIRB          | 0b11111111        | PORTB : idem                                                 |
| 0x02    | IPOLA           | 0b00000000        | PORTA : si à 1, inverse la valeur des entrées                |
| 0x03    | IPOLB           | 0b00000000        | PORTB : idem                                                 |
| 0x04    | GPINTENA        | 0b00000000        | PORTA : si à 1, un changement d'état de l'entrée active la sortie d'interruption |
| 0x05    | GPINTENB        | 0b00000000        | PORTB : idem                                                 |
| 0x06    | DEFVALA         | 0b00000000        | PORTA : valeur de comparaison des entées pour générer une interruption (cf INTCONA) |
| 0x07    | DEFVALB         | 0b00000000        | PORTB : idem                                                 |
| 0x08    | INTCONA         | 0b00000000        | PORTA : si 1, génère une interruption si l'entrée est différente de la valeur de comparaison (DEFVALA) |
| 0x09    | INTCONB         | 0b00000000        | PORTB : si à 0, génère une interruption si la valeur de l'entrée change |
| 0x0A    | IOCON           | 0b00000000        | registre général de configuration                            |
| 0x0B    | IOCON           | 0b00000000        | registre général de configuration                            |
| 0x0C    | GPPUA           | 0b00000000        | PORTA : activer(1) ou désactiver(0) la résistance de pull-up (100k) |
| 0x0D    | GPPUB           | 0b00000000        | PORTB : idem                                                 |
| 0x0E    | INTFA           | 0b00000000        | PORTA : indique (bit à 1) quelle(s) broches ont générées l'interruption |
| 0x0F    | INTFB           | 0b00000000        | PORTB : idem                                                 |
| 0x10    | INTCAPA         | 0b00000000        | PORTA : mémorise la valeur du PORT au moment de l'interruption |
| 0x11    | INTCAPB         | 0b00000000        | PORTB : idem                                                 |
| 0x12    | GPIOA           | 0b00000000        | PORTA : modifier/lire l'état des broches                     |
| 0x13    | GPIOB           | 0b00000000        | PORTB : idem                                                 |
| 0x14    | OLATA           | 0b00000000        | PORTA : OUTPUT LATCH REGISTER, modifier/lire l'état des latch |
| 0x15    | OLATB           | 0b00000000        | PORTB : idem                                                 |



## Ressources

[https://wikigeii.iut-troyes.univ-reims.fr/index.php?title=Cours:TPS_2103_tp_mcp23017](https://wikigeii.iut-troyes.univ-reims.fr/index.php?title=Cours:TPS_2103_tp_mcp23017)

[https://github.com/Felipegalind0/RPI5.pinout?tab=readme-ov-file](https://github.com/Felipegalind0/RPI5.pinout?tab=readme-ov-file)

[https://medium.com/@mileperuma/enable-multiple-i2c-ports-on-raspberry-pi-5a8807471737](https://medium.com/@mileperuma/enable-multiple-i2c-ports-on-raspberry-pi-5a8807471737)

[https://www.raspberrypi-spy.co.uk/2013/07/how-to-use-a-mcp23017-i2c-port-expander-with-the-raspberry-pi-part-1/](https://www.raspberrypi-spy.co.uk/2013/07/how-to-use-a-mcp23017-i2c-port-expander-with-the-raspberry-pi-part-1/)

[https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all)
