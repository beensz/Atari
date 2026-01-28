# PAC-MAN voor Atari 800XL

Een klassiek Pac-Man spel geschreven in Atari BASIC met GRAPHICS 2 en custom karakter hervorming.

## Features

- **GRAPHICS 2 mode** - Grote karakters (20x12 scherm)
- **Custom karakter hervorming** - Geherdefineerde karakters voor:
  - Pac-Man (4 richtingen met open mond)
  - Spoken (normaal en "bang" modus)
  - Muren met 3D effect
  - Dots en Power Pellets
- **Kleuren** - Gele Pac-Man, rode spoken, blauwe muren
- **Joystick besturing** - Port 1

## Het spel laden

1. Start je Atari 800XL (of emulator zoals Altirra)
2. Laad het BASIC programma:
   ```
   LOAD "D:PACMAN.BAS"
   ```
3. Start het spel:
   ```
   RUN
   ```

## Besturing

- **Joystick Port 1**: Beweeg Pac-Man door het doolhof
- **Trigger**: Start spel / Nieuw spel na Game Over

## Spelregels

- Eet alle dots om het level te voltooien
- Vermijd de spoken (ghosts)
- Eet een power pellet om tijdelijk spoken te kunnen eten
- Spoken vluchten weg tijdens power mode

## Punten

| Item | Punten |
|------|--------|
| Dot | 10 |
| Power Pellet | 50 |
| Spook eten | 200 |
| Level klaar | 500 |

## Technische Details

### Karakter Hervorming

Het spel maakt gebruik van custom karakters door:

1. **RAM reserveren** - 4 pagina's (1KB) voor nieuwe charset
   ```basic
   RAMTOP=PEEK(106)-4
   POKE 106,RAMTOP
   ```

2. **ROM charset kopieren naar RAM**
   ```basic
   FOR I=0 TO 1023
   POKE CHBASE+I,PEEK(57344+I)
   NEXT I
   ```

3. **Nieuwe charset activeren**
   ```basic
   POKE 756,RAMTOP
   ```

4. **Custom karakters definieren** met DATA statements
   - Elk karakter = 8 bytes (8x8 pixels)
   - Karakter N begint op CHBASE + N*8

### Custom Karakters

| Karakter | Code | Beschrijving |
|----------|------|--------------|
| 1 | Pac-Man rechts | Open mond naar rechts |
| 2 | Pac-Man links | Open mond naar links |
| 3 | Pac-Man omhoog | Open mond omhoog |
| 4 | Pac-Man omlaag | Open mond omlaag |
| 5 | Spook | Klassiek spook design |
| 6 | Bang spook | Spook in power mode |
| 7 | Muur | 3D blok patroon |
| 8 | Dot | Kleine stip |
| 9 | Power Pellet | Grote cirkel |
| 10 | Leeg | Leeg vakje |

### Kleuren

```basic
SETCOLOR 0,1,14  : REM Geel (Pac-Man)
SETCOLOR 1,4,8   : REM Rood (Spoken)
SETCOLOR 2,9,6   : REM Blauw (Muren)
SETCOLOR 4,0,0   : REM Zwart (Achtergrond)
```

## Emulators

Dit spel kan gespeeld worden op:
- **Altirra** (aanbevolen)
- Atari800
- MAME
- Echte Atari 800XL hardware

## Bestandsformaat

Het .BAS bestand is in ASCII/text formaat. Voor gebruik op echte hardware of bepaalde emulators moet het mogelijk geconverteerd worden naar tokenized BASIC formaat.
