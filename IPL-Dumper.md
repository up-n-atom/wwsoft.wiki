# IPL Dumper

## Table of Contents

- [Pocket Challenge V2 Bootstrap](#pocket-challenge-v2-bootstrap)
	- [ASWAN](#aswan)
	- [SPHINX](#sphinx)
	- [SPHINX2](#sphinx2)
- [Pocket Challenge V2 Pin Strapping](#pocket-challenge-v2-pin-strapping)
	- [Pocket Challenge V2](#pocket-challenge-v2)
	- [WonderSwan](#wonderswan)
	- [WonderSwan Color](#wonderswan-color)
	- [SwanCrystal](#swancrystal)
- [Serial Parameters](#serial-parameters)
- [WonderWitch Setup](#wonderwitch-setup)

## Pocket Challenge V2 Bootstrap

### ASWAN

```
MD5     54B915694731CC22E07D3FB8A00EE2DB
SHA-256 BF4480DBEA1C47C8B54CE7BE9382BC1006148F431FBE4277E136351FA74F635E
```

```asm
0000:      FA                       cli
...
0013:      B0 04                    mov  al, 4              ; Init bus
0015:      E6 A0                    out  0xa0, al
...
0024:      B9 00 00                 mov	 cx, 0
                             loc_27:
0027:      E4 A0                    in	 al, 0xa0           ; Wait for MBC
0029:      24 80                    and	 al, 0x80
002b:      75 0C                    jne	 loc_39
002d:      41                       inc	 cx
002e:      81 F9 80 00              cmp	 cx, 0x80
0032:      75 03                    jne	 loc_37
0034:      E9 06 02                 jmp	 loc_23d
                             loc_37:
0037:      EB EE                    jmp  loc_27
                             loc_39:
0039:      E4 B5                    in	 al, 0xb5           ; Key scan
003b:      24 02                    and	 al, 2              
003d:      74 05                    je	 loc_44
003f:      EA 10 00 00 40           ljmp loc_4000_10        ; :) Cartridge ROM
                             loc_44:
0044:      B0 08                    mov  al, 8
...
0230:      E4 A0                    in	 al, 0xa0           ; Lock out
0232:      24 8C                    and	 al, 0x8c
0234:      0C 01                    or	 al, 1
0236:      E6 A0                    out	 0xa0, al
0238:      EA 00 00 FF FF           ljmp loc_ffff_0         ; :( Cartridge ROM
...
```

### SPHINX

```
MD5     880893BD5A7D53FFF826BD76A83D566E
SHA-256 F5A5C044D84CE1681F94E9EF74287CB989784497BE5BD5108DF17908DFA55DB2
```

```asm
0000:      FA                       cli
0001:      FD                       std
0002:      F8                       clc
...
001b:      B0 04                    mov  al, 4              ; Init bus
001d:      E6 A0                    out  0xa0, al
...
002e:      B9 80 00                 mov  cx, 0x80
                             loc_31:
0031:      E4 A0                    in   al, 0xa0           ; Wait for MBC
0033:      A8 80                    test al, 0x80
0035:      75 05                    jne	 loc_3c
0037:      E2 F8                    loop loc_31
0039:      E9 F9 03                 jmp	 loc_435
                             loc_3c:
003c:      E4 B5                    in	 al, 0xb5           ; Key scan
003e:      A8 02                    test al, 2
0040:      74 05                    je	 loc_47
0042:      EA 10 00 00 40           ljmp loc_4000_10        ; :) Cartridge ROM
                             loc_47:
0047:      B8 AA 55                 mov  ax, 0x55aa
...
044c:      E4 A0                    in   al, 0xa0           ; Lock out
044e:      FE C0                    inc  al
0450:      E6 A0                    out  0xa0, al
0455:      EA 00 00 FF FF           ljmp loc_ffff_0         ; :( Cartridge ROM
...
```

### SPHINX2

```
MD5     D3EFF34719A363E586E12B700501ED91
SHA-256 82E96ADDF5AB1CE09A84B6EEDAA904E4CA432756851F7E0CC0649006C183834D
```

```asm
0000:      FA                       cli
0001:      FD                       std
0002:      F8                       clc
...
001b:      B0 04                    mov  al, 4              ; Init bus
001d:      E6 A0                    out  0xa0, al
...
002e:      B9 80 00                 mov  cx, 0x80
                             loc_31:
0031:      E4 A0                    in   al, 0xa0           ; Wait for MBC
0033:      A8 80                    test al, 0x80
0035:      75 05                    jne	 loc_3c
0037:      E2 F8                    loop loc_31
0039:      E9 1B 04                 jmp	 loc_457
                             loc_3c:
003c:      E4 B5                    in	 al, 0xb5           ; Key scan
003e:      A8 02                    test al, 2
0040:      74 05                    je	 loc_47
0042:      EA 10 00 00 40           ljmp loc_4000_10        ; :) Cartridge ROM
                             loc_47:
0047:      B0 08                    mov	 al, 8
...
044c:      E4 A0                    in   al, 0xa0           ; Lock out
044e:      0C 01                    or   al, 1
0450:      E6 A0                    out  0xa0, al
0455:      EA 00 00 FF FF           ljmp loc_ffff_0         ; :( Cartridge ROM
...
```

## Pocket Challenge V2 Pin Strapping
> Ground points used in the following images are for demonstration purposes and may not be the most practical.
>
> No soldering is necessary with the use of 24-28AWG solid-core wire as it can be lodged and held within the vias; Resistor leads make for a snug fit.

### Pocket Challenge V2

No pin strapping is necessary.

### WonderSwan

<a href="https://user-images.githubusercontent.com/234549/85171889-e7cde100-b23d-11ea-934b-d22830e5b2ae.jpg" target="_blank">![WS_PCV2_BS](https://user-images.githubusercontent.com/234549/85171889-e7cde100-b23d-11ea-934b-d22830e5b2ae.jpg)</a>

### WonderSwan Color

<a href="https://user-images.githubusercontent.com/234549/85172130-73e00880-b23e-11ea-8986-b836bf8b1451.jpg" target="_blank">![WSC_PCV2_BS](https://user-images.githubusercontent.com/234549/85172130-73e00880-b23e-11ea-8986-b836bf8b1451.jpg)</a>

### SwanCrystal

<a href="https://user-images.githubusercontent.com/234549/85189162-2a151380-b27a-11ea-8824-17aaebf8db2c.jpg" target="_blank">![SC_PCV2_BS](https://user-images.githubusercontent.com/234549/85189162-2a151380-b27a-11ea-8824-17aaebf8db2c.jpg)</a>

### Serial Parameters

&nbsp; | Value
-|-
**Baud Rate** | 38400
**Data bits** | 8
**Parity** | None
**Stop bits** | 1
**Flow Control** | None

![tera term port setup](https://user-images.githubusercontent.com/234549/114757448-e1a77480-9d29-11eb-9249-fe89f5f5a2f2.JPG)

### WonderWitch Setup

> :warning: Perform the following setup on a non-strapped system

- Connect the serial cable to both the PC and console
- On the console, enter *Fraya Monitor* by holding ``B`` during bootup
- Within *Freya Monitor*, enter ``Setup``, set *Baudrate* to ``38400`` and select ``OK``<br/>
  ![SWJ-7AC003_FREYA120-0000](https://user-images.githubusercontent.com/234549/114760004-ddc92180-9d2c-11eb-86e3-4a5fff52864b.png)
  ![SWJ-7AC003_FREYA120-0001](https://user-images.githubusercontent.com/234549/114760161-08b37580-9d2d-11eb-93bb-906fe16525dc.png)
- __Perform *Soft* backup__
	- Within *Freya Monitor*, select ``Send Soft``<br/>
	  ![SWJ-7AC003_FREYA120-0006](https://user-images.githubusercontent.com/234549/114760290-27197100-9d2d-11eb-8e3d-95bf41ad8036.png)
	- On the receiving PC, initiate an *XMODEM* transfer to receive a file<br/>
	  ![tera term xmodem receive](https://user-images.githubusercontent.com/234549/114758080-92ae0f00-9d2a-11eb-82e4-1f4f1b49f662.JPG)
- Install *IPL Dumper* ``wwsoft``
	- On the sending PC, initiate an *XMODEM* transfer to send the ``wwsoft`` file<br/>
	  ![teratermxmodemsend](https://user-images.githubusercontent.com/234549/114759413-1e746b00-9d2c-11eb-86fc-f3fe0c10b8d3.JPG)
	- Within *Freya Monitor*, select ``Recv Soft``<br/>
	![SWJ-7AC003_FREYA120-0005](https://user-images.githubusercontent.com/234549/114760421-49ab8a00-9d2d-11eb-93dc-36c7556198d0.png)