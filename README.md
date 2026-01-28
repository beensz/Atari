# PAC-MAN voor Atari 800XL

Een klassiek Pac-Man spel geschreven in Atari BASIC.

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

- **Joystick**: Beweeg Pac-Man door het doolhof

## Spelregels

- Eet alle dots (.) om het level te voltooien
- Vermijd de spoken (ghosts)
- Eet een power pellet (O) om tijdelijk spoken te kunnen eten

## Punten

| Item | Punten |
|------|--------|
| Dot (.) | 10 |
| Power Pellet (O) | 50 |
| Spook eten | 200 |

## Functies

- 3 levens
- Meerdere levels
- 3 spoken met simpele AI
- Power-up systeem
- Score tracking

## Technische details

- Geschreven in Atari BASIC
- Gebruikt GRAPHICS mode 1+16
- Joystick input via STICK(0)
- Sound effects via SOUND commando

## Emulators

Dit spel kan gespeeld worden op:
- Altirra (aanbevolen)
- Atari800
- MAME
- Of echte Atari 800XL hardware
