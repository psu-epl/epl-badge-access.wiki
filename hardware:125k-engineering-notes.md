# Engineering Notes for 125k hardware

## PSU ID Card Type and Format
The RFID transponder embedded in the PSU ID cards appears to be a Microchip ATA55XX series. When scanned with a Proxmark reader, the card reports as:

```
{
  "Created": "proxmark3",
  "FileType": "t55x7",
  "Card": {
    "ConfigBlock": "00107060"
  },
  "blocks": {
    "0": "00107060",
    "1": "--------",
    "2": "--------",
    "3": "--------",
    "4": "00000000",
    "5": "00000000",
    "6": "00000000"
  }
}
```

Note the `--` in the above output denotes a redacted byte for privacy, as this is the actual data on the card. The `ConfigBlock` contains the configuration of the card as it was programmed, and in this case the options can be deciphered from the following diagram in the [datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/ATA5577C-Read-Write-LF-RFID-IDIC-100-to-150-kHz-Data-Sheet-DS70005357B.pdf):


![basic_options](../assets/125k_basic_options.png)

The config block in binary is:

```
00000000 00010000 01110000 01100000
```

Which gives:

|parameter            |value                |
|---------------------|---------------------|
| Master Key          | 0000                |
| Data Bit Rate       | RF/50               |
| Modulation          | FSK2a               |
| PSK CF              | N/A (not using PSK) |
| Max Block           | 3                   |
| PWD                 | 0                   |
| Sequence Terminator | 0                   |
| Init Delay          | 0                   |

To summarize the important parts:

1. There is no password on the card, anybody can read it
2. the data rate is 125k/50 or 2500 bits/second
3. The modulation is FSK/8 – FSK/10 with a 0 being RF/8 (= 15.625k), and a 1 being RF/10 (= 12.5k)
4. The 'data' on the card consists of 3 blocks of 32 bits each, for a total of 96 bits. (Note the output on the proxmark above has all 0s for everything after line 3, with line 0 being the config block which is not normally transmitted.) So, a normal "read" of the card is expected to be 96 bits.

The actual binary data in the data section of the card can be in any arbitrary format, but after reading a couple of cards it became apparent that the data is Manchester encoded and contains a start marker of three zeros followed by three ones, ordinarily not expected to occur in Manchester encoding. So the card data will look like the following:

```
000111XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

Because the data is Manchester encoded, it makes the demodulation task much simpler.


## Available Reader Hardware

125k RFID in general is fairly old, and it's difficult to find any kind of reader ICs that are still supported by the vendor. An attempt was made to adapt an NXP HTRC110 reader IC to the task, but it was not possible because that specific IC was designed to read NXP's proprietary HITAG format.

After failing to find a suitable IC, it was decided to just demodulate the signal using a simple RF receiver circuit consisting of an envelope detector, a low-pass filter, an amplifier, and a comparator. 