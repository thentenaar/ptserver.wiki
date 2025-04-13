
This page lists all the client versions I've been able to find good
download links for, along with version-specific notes and/or patches.
Not all of these versions have been evaluated for compatibility.

Primarily, I've used these builds for the reverse-engineering work:

- 11.8  build 676
- 10.2  build 456
- 9.1   build 205
- 8.2   build 118
- 7.0.4 build 63
- 5.1   PV 75 build 538

Some client versions will need to be patched in order to work with
``ptserver``. The link to download the patch file will be directly
below the download link for that particular version.

**Applying Patches**

Patches are in *IPS* format, and can be applied to your ``paltalk.exe``
with one of the following tools:

- In-Browser: [RomPatcher.js](https://marcrobledo.com/RomPatcher.js) (Hint: ``paltalk.exe`` is your "ROM File")
- Linux: [Floating IPS](https://github.com/Alcaro/Flips/releases/latest)
- MacOS X: [MultiPatch](https://projects.sappharad.com/multipatch/)
- Winblows: [LunarIPS](https://fusoya.eludevisibility.org/lips/) or [Floating IPS](https://github.com/Alcaro/Flips/releases/latest)

The patches are given in a table also, in case you'd rather apply them
manually.

## Paltalk 5.0

```
Circa:          December 2002
Build Number:   482
SHA1:           aeab6de44efe74d1d6b56660e85bdf4aa29bb6e6
SHA3-512:       90f863df259385c33153efe47f3b73922dfe80eae002cc4a465a482580536eb5cb4f8b730ecb92fd278d5c8a784d15e1e77ba19248dcf41e4d81e294a46492b0
Installer SHA1: 4bbe52212819acc373c3052b961f43a16d546d7f
Installer SHA3: 1176b11a231454ef93dd89c90d4c33233aaa0c3984ff21895cf57030fb31290036142184a26378e88e1aeabb9de893d0c6569840f026dea01492f2f47a30a9e3
```

- [Download](https://web.archive.org/web/20030124013025/http://download.paltalk.com:80/download/0.x/pal_install.exe)

### Notes

1. This version was packed with [wwpack32](https://www.wwpack32.venti.pl/).
   Later versions ceased using a packer at all.

**Other Builds**

- [5.0 PV71 Build 488 (Mar. 2003)](https://web.archive.org/web/20030401210134/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [5.0 PV71 Build 496 (May  2003)](https://web.archive.org/web/20031202195905/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 5.1

```
Circa:          June 2004
Build Number:   538
SHA1:           4e05656edc7c4fc46f8780b4aecaeba47e8519a1
SHA3-512:       f01f5fb51a8733315886081b16f8c3b712fee8e43677117d7a8c83582d9b968c39608439da000888849e6475c4e98393757d236ec875d2169a68acad724508c9
Installer SHA1: 1f895ddedceabda05e5bf61f0d5e7949bd26f06b
Installer SHA3: 24798e9a84381cc69ddfafe44bc9d10e9c26e1c3f830309b8ce8a6ae4b0cf0bc5495a7f2f0b5d2ba34dfd821f8bf3d83fbc4b01acfdc7a7f954b5d8e711a7081
```

- [Download](https://web.archive.org/web/20040624164954/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-5.1.538.ips)

### Notes

1. To register a new user, simply login as ``newuser`` to start the
registration flow. Seems they either hid, or forgot to include, the
reigstration option in this version.

2. When sending a file to any version 7.x or greater, the filename
``file.dat`` will be sent when initiating the tranfer. This is due to
the way the file transfer protocol changed after the 5.x series.

3. Uses a fixed port, ``2090`` for incoming file transfers. If you're
behind a NAT, be sure to forward that port to the client.

4. Periodically changes the ``host`` registry value to ``199.106.211.53``,
a hard-coded default, if it fails to download ``location2.txt``. If you
already have the ``host`` and ``port`` set in your registry, the patch
will prevent the client from overwriting them.

5. This version predates the ignore user in room feature, thus I've added
a slash command in ``ptserver`` to allow 5.x to join in on the fun.
``/ignore user on|off`` (``/i`` for short.)

### Bugs

1. Upon completion of a file transfer, this version sends a spurious
   ``DCC_XFER_REJECT``.

<details>
<summary>Patches</summary>

| Offset    |      Old       |     New        |        Description           | Instruction
| --------- | -------------- | -------------- | ---------------------------- | ---------------------- |
| 0xbf5b    | 74 10 83 7d f8 | e9 cc 00 00 00 | Don't download location2.txt | jmp read_from_registry |
| 0x08f6e0  | e8 7b 09 f8 ff | 90 90 90 90 90 | Don't reject completed xfers | nop x5                 |

</details>

**Other Builds**

- [5.1 PV73 Build 524 (Feb. 2004)](https://web.archive.org/web/20040207051147/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [5.1 PV75 Build 546 (Jul. 2004)](https://web.archive.org/web/20040727033459/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 7.0.4

```
Circa:          March 2005
Build Number:   63
SHA1:           4e05656edc7c4fc46f8780b4aecaeba47e8519a1
SHA3-512:       f01f5fb51a8733315886081b16f8c3b712fee8e43677117d7a8c83582d9b968c39608439da000888849e6475c4e98393757d236ec875d2169a68acad724508c9
Installer SHA1: a287c41d818b788bf01d9e383b6d223451216418
Installer SHA3: 02dad903c6809acda4cbfd50d88a94f45bb94335cf997ea70713985ec24284f346ff8cba5ba802eb76c3ff78fc92a0136a8e273d5dcbb065853558ca028e99be
```

- [Download](https://web.archive.org/web/20050302234720/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-7.0.4.63.ips)

### Bugs

1. When in a room, if the user requests and unrequests the mic, and the
client receives the usual ``ROOM_HAND_DOWN`` packet, the client echoes
the ``ROOM_HAND_DOWN`` request back to the server ad infinitum. ``ptserver``
will refrain from sending the packet in this case.

<details>
<summary>Patches</summary>

| Offset    |      Old       |     New        |        Description          | Instruction                |
| --------- | -------------- | -------------- | --------------------------- | -------------------------- |
| 0x2ce22   | 75             | eb             | Don't spam ROOM_HAND_DOWN   | jmp ret                    |

</details>

## Paltalk 8.1

```
Circa:          October 2005
Build Number:   104
SHA1:           d3d2a8cbe0cfa52af47e7c21e4f4b43d7b3cb4a9
SHA3-512:       b497f9fc8cc80a3f46a7beb5c707ec7e1cae2556f5513886690b98f090d92016224647b606084d54d48f816f4070c7829de620f23af6e144c2d6f1bf7506e070
Installer SHA1: 137f4cffa6969d936a152a19092a57d22659441e
Installer SHA3: 8da408bcbad0a345fcfbbd1a253033ddfae4777082c02674bf0e65860e31217862fc48b22579ee70cc9279500e085ea6705dd12eb8e4af8e82ddf9995aeeda3f
```

- [Download](https://web.archive.org/web/20051013065504/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 8.2

```
Circa:          December 2005
Build Number:   118
SHA1:           6143a58056c3230f861be71b6516ba9e45447beb
SHA3-512:       0481f0ed5d73dbe70b06f0386d1481f75ec970881d63e621845e93f4b8b857e9c69576e9328ebdd89c9fe5ef48ef65133e9d17b47504e3779891ef20a83ea517
Installer SHA1: 12b0d7930b8e91952212784791f8b60be479bc3a
Installer SHA3: cfe566533f7a2466f413b78b823824a0b62a110a7bfcd49e57c7519901c8cbd4e2c3fd67ca45a6496c2ce31107dc0bbbb5e94609601eefa6462ec96711b1ef66
```

- [Download](https://web.archive.org/web/20051225024105/http://download.paltalk.com:80/download/0.x/pal_install.exe)

**Other Builds**

- [8.2 Build 120 (Jan. 2006)](https://web.archive.org/web/20060205031928/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 8.3

```
Circa:          March 2006
Build Number:   122
SHA1:           ba075093b85fed7d170b411b9a6632e2d61c7d6a
SHA3-512:       bf040b68372dfc6821788d0fadf9ab5dee596754a2bb9a7c886bbf7e82cda85f6ea1dd0ff63a7c43c9cff5301e58d361a751102233de46ad88e58c0e1b9b77b1
Installer SHA1: f9cc06248968f3a99b580000361ef7466e75ed67
Installer SHA3: 91d41f4faf5597f2ff0bc18708dc4fd5557945973599f75d2ce11520b75e8f82d78e5a1978a56000f91c56d8dad28944f9c3308a4965b5cd0425988e4768b4c2
```

- [Download](https://web.archive.org/web/20060406185017/http://download.paltalk.com:80/download/0.x/pal_install.exe)

**Other Builds**

- [8.3 Build 125 (May 2006)](https://web.archive.org/web/20060615204003/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [8.3 Build 126 (Jun. 2006)](https://web.archive.org/web/20060702082622/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 8.5

```
Circa:          October 2006
Build Number:   152
SHA1:           13a1618c01dcdfa4c7fc1cd2d8b6ee308c5dd6a0
SHA3-512:       170fca7aabdbd0c570241848ddcd5fd341b5a1cff3b2b2112615af3a68190ad4c13fb221caecdfdc5405226cfc7348891bfe4398b797008d973b2cf04718cc4a
Installer SHA1: 0e48884e866ea099b61c8ac433b83840d4793c76
Installer SHA3: b90563220d918c400ceefee01d4d06715a30e2b552bb8634287daefb5b2b13680b9c787747c859b929b14bfb00dcbd8c245f0c3e0b36ba052d39026c6322a09f
```

- [Download](https://web.archive.org/web/20061014174118/http://download.paltalk.com:80/download/0.x/pal_install.exe)

**Other Builds**

- [8.5 Build 157 (Oct. 2006)](https://web.archive.org/web/20061108181013/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 9.0

```
Circa:          December 2006
Build Number:   172
SHA1:           da6a7e431cd4747d27c7847d3b0af328ba3e9f38
SHA3-512:       48a556e3d63bf3cca129d7aade381e5cfc635857871373a3611f08546b42b0b03464e3dcf19799f73f40c02ef7650093dd9c7eaa3047ef4bb8e4447e5f88b19b
Installer SHA1: 251f25e19c4faa61c71f965e610c47a7227fc9b3
Installer SHA3: f1f3d5843605e9aef5433e05104b6bf98744b95b2b2b33f69eaf65c12986345d07e1f968bd4ea9e391ca58ef8aac0bda5252a2fc2557cc1fc3f3c96d220cb881
```

- [Download](https://web.archive.org/web/20061209222810/http://download.paltalk.com:80/download/0.x/pal_install.exe)

**Other Builds**

- [9.0 Build 176 (Dec. 2006)](https://web.archive.org/web/20061231084210/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [9.0 Build 177 (Jan. 2007)](https://web.archive.org/web/20070119152345/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [9.0 Build 180 (Jan. 2007)](https://web.archive.org/web/20070124190629/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [9.0 Build 185 (Feb. 2007)](https://web.archive.org/web/20070225145121/http://download.paltalk.com:80/download/0.x/pal_install.exe)
- [9.0 Build 193 (Mar. 2007)](https://web.archive.org/web/20070407020616/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 9.1

```
Circa:          May 2007
Build Number:   205
SHA1:           dbe320413d099a2e9e7f3e9cab440ce87d709aac
SHA3-512:       dbbf34d54211324d34d19fa6cf46fbadb3258b6a063477a938c9ff640e111646973395cc78ea5cc6cdb2e67098558ac3b83276af164a3605ab2a211916da419b
Installer SHA1: 55c2cccb93a62fca791cdf7bd8634c1b3c7c7da8
Installer SHA3: c1eae5aa1bfdb038e5ef7cf75dde1a11c7b91eba19a6a1a515c9e61780be7c6b9fe985e2f83ef90b883bbb0344289efdcf17d5ed228f7d4ed11e848d52b1f437
```

- [Download](https://web.archive.org/web/20070803224657/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 10.0

```
Circa:          January 2011
Build Number:   396
SHA1:           a1b3eb6491633a83cc2f80d99dfd32971bfafc7e
SHA3-512:       de49a7bbbb835687f9271243616118e0ac37a63364181d7216983a106208ab5fbd01b8a0e80bc010ccde9b4b051b072d9fcc4df94a4c358056f77469d01bf553
Installer SHA1: f82fe224a3201535f6ee4e78ce92d899ba4da0f7
Installer SHA3: 05b90d213c5fdff2c82b0382d2ef7c50339579665eff9e729c5abb38801159be2e9238ac2917766a31aa128d8b3e90b50145072d9ef61359357119223d0775e5
```

- [Download](https://web.archive.org/web/20110210091736/http://download.paltalk.com:80/download/0.x/pal_install.exe)

**Other Builds**

- [10.0 Build 407 (Jul. 2011)](https://web.archive.org/web/20110728142223/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 10.2

```
Circa:          June 2012
Build Number:   456
SHA1:           f86b3f52d37a55cb7a27c1933e7f4e24e1db4dd5
SHA3-512:       63147d0b5f976a539e4566a620c02a0a04d176237b50dc725861ed1a8ef661d853f8cccc8fecf8c5665d2c424aaa8a9bdc7a503f98e8ffc3b9555f140650b5c8
Installer SHA1: 3f959c7236fd99000e5894172f407b344c148547
Installer SHA3: c15d09b3b0589f2d033cf6e7b9ba8ad7e39b609b249637fe4bcb8870d1de297d067bf86b0b02082b63cb5255e46d1172693a223442a7a8c133f824be8dcee48f
```

- [Download](https://web.archive.org/web/20120712060401/https://www.paltalk.com/download/0.x/pal_install_r17721.exe)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-10.2.456.ips)

### Notes

Requires patches to use.

### Bugs

1. When checking the ``ei`` field in the user data packet, the client
   treats the number (representing the server ip) as signed, thus if the
   first octet of the ip address is > 127, it's interpreted as ``LONG_MAX``
   causing the check to fail, and the client to exit after a few seconds.

<details>
<summary>Patches</summary>

| Offset    |      Old       |     New        |        Description          | Instruction                |
| --------- | -------------- | -------------- | --------------------------- | -------------------------- |
| 0x31553e  | 74             | eb             | Always send packet headers  | jmp short $+7              |
| 0x31f444  | 74             | eb             | Don't fail ei matching      | jmp short $+66             |

</details>

**Other Builds**

- [10.2 Build 474 (Oct. 2012)](https://web.archive.org/web/20121115203318/http://download.paltalk.com:80/download/0.x/pal_install.exe)

## Paltalk 11.3

```
Circa:          January 2014
Build Number:   553
SHA1:           6bafe266822430961e66f4d0f7f47ac6fb2f843c
SHA3-512:       16f3e41f7a6e465e1e7eca50dea4eb1ce51a1cbc0626251616eff83683e57fdcfddaed484ab192ba9bbd7c79f61c85b9e2b6e6634d994e10290af0389bce4417
Installer SHA1: a4fdc37b9aebc1259bc2b633f4b9daab4d20b49c
Installer SHA3: 1f48b858b4d1944658082b9ac9fc814df1fb4fc66a971ee02bb026f46029034205bb88fb8a81fa7e103bc4863cefcb1b9a7e770036829fc1e917a014ae52ecf3
```

- [Download](https://web.archive.org/web/20140209031646/http://download.paltalk.com/download/0.x/pal_install_r120052.exe)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-11.3.553.ips)

### Notes

Deletes the ``host`` and ``port`` keys from the registry after reading them.

<details>
<summary>Patches</summary>

| Offset    |      Old       |     New        |        Description          | Instruction                |
| --------- | -------------- | -------------- | --------------------------- | -------------------------- |
| 0x3dab86  | 68 a8          | eb 23          | Don't delete host/port      | jmp short $+37             |

</details>

## Paltalk 11.7

```
Circa:          July 2015
Build Number:   616
SHA1:           33fdc4d980789b0c7d32e0182555f02b703943a9
SHA3-512:       d557c430d6b2859047aa898fe12814376a9555a5ec5d105016530c2f815ef61795c064e514a1abba31ae2502e50e7eb2e5e1527f5677b326de19d262c51aecdc
Installer SHA1: 32cfe2acfd0720648265a4c99461a1eef346f9bb
Installer SHA3: dce9f7ff49a4da78a9ee86c386956abd67353dc91050da4ffbda493e59d32842c9cfa525303e7784bb88ffcaf469b307e982920e807ed5907a605752da52fe8f
```

- [Download](https://web.archive.org/web/20150805031812/http://downloads.paltalk.com/installs/latest/pal_install_en.7z)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-11.7.616.ips)

### Notes

Requires patches to use.

### Breaking Changes

1. The length field in the protocol packets was extended to be 32-bits
   wide, but the logic itself rejects any incoming packet with a size
   exceeding a 16 bit unsigned integer.

### Bugs

1. When reading the ``host`` value from the registry (as a wide string,)
   the client specifies a buffer size of 12 bytes. It would seem they
   wanted to store the 32-bit integer form of the address, as ``REG_DWORD``,
   but wound up using a wide string and doing a host lookup against the
   value anyhow. The buffer it uses is almost 256 bytes wide.

2. When reading the ``port`` value from the registry, the client passes
   a buffer size of 0 bytes; and sets the port value to 0 thereafter.

<details>
<summary>Patches</summary>

| Offset    |              Old              |             New                 |        Description            | Instruction                |
| --------- | ----------------------------- | ------------------------------- | ----------------------------- | -------------------------- |
| 0x1e9f0   | 55                            | c3                              | Disable QOS reporting         | ret                        |
| 0x122c4b  | 74                            | eb                              | Don't delete host/port        | jmp nothing_to_delete      |
| 0x4668fe  | e8 0d 30 04                   | b8 05 00 00                     | No QOS json                   | mov eax, 5                 |
| 0x4a8a4a  | 0c                            | 7f                              | reg: Better len for host      | push 7fh                   |
| 0x4a8a5c  | 00                            | 04                              | reg: Correct len for port     | push 4                     |
| 0x4a8a71  | c7 85 ac fe ff ff 00 00 00 00 | 90 90 90 90 90 90 90 90 90 90   | reg: Don't nuke the port      | nop x10                    |
| 0x4a9058  | 8b 94                         | 99 95                           | registry before web router    | dd do_registry_lookup      |
| 0x4a905c  | 99 95                         | 8b 94                           | registry before web router    | dd do_web_router_lookup    |
| 0x4b84a5  | 0f 84 02 01                   | e9 03 01 00                     | Use 16-bit length on recv     | jmp len_16bit              |
| 0x4bf160  | 15 70 0b a6 00                | d6 90 90 90 90                  | Use 16-bit length on send     | call htonl -> htons        |
| 0x4bf18b  | 08                            | 06                              | Header size adjustment (send) | mov esi,6                  |
| 0x4bf1a8  | 08                            | 06                              | Header size adjustment (send) | mov eax,6                  |
| 0x4bf1b0  | 08                            | 06                              | Header size adjustment (send) | cmp eax, 6                 |
| 0x4d8602  | e8 39 05 00 00                | 83 c4 18 90 90                  | Disable google analytics      | add esp, 18h ; nop x2      |

</details>

## Paltalk 11.8

```
Circa:          September 2021
Build Number:   676
SHA1:           c0223c1661389bd9b6ab56d5feb25a87a5e150e3
SHA3-512:       84a455ffb45ecc2e48c66f87aa9572c4f4c13d35d90e33abfa85316335f89e4b280552f2936c414d4d6eca13f6c026e3f82163067413376535a03ac383fd509e
Installer SHA1: 7941637dbb72df29437f5c7f390f4346553fb5be
Installer SHA3: 89d7492f08774548f800a56b95c88fb7dc9fccb8cc52deef86dfeac11d532634bd1356bc26deff722eaaa235860b3e179666e597f7cfc84abb34436481c25c72
```

- [Download](https://web.archive.org/web/20231118024404/http://downloads.paltalk.com/installs/latest/pal_install_en.7z)
- [IPS Patchset](https://github.com/thentenaar/ptserver/raw/refs/heads/master/patch/paltalk-11.8.676.ips)

### Notes

Final build?

May have been a beta/test build? Has a plethora of debug strings and
registry toggles for the enjoyment of all who peek beneath the hood.

Requires patches to use.

### Bugs

1. Buffer size bug when reading ``host`` from the registry.

<details>
<summary>Patches</summary>

| Offset    |      Old       |     New        |        Description          | Instruction                |
| --------- | -------------- | -------------- | --------------------------- | -------------------------- |
| 0xf403b   | 74             | eb             | Don't delete host/port      | jmp nothing_to_delete      |
| 0x36fce0  | 55             | c3             | Disable QOS reporting       | ret                        |
| 0x42ef36  | e8 f5 08 02    | b8 05 00 00    | No QOS json                 | mov eax, 5                 |
| 0x44df92  | 00             | 7f             | reg: Better len for host    | push 7fh                   |
| 0x44dee3  | 83 e8 00       | 90 90 48       | registry before web router  | nop x2 ; dec eax           |
| 0x44deee  | 85             | 84             | registry before web router  | jnz bail -> jz bail        |
| 0x45c2a0  | 0f b7 03 66 83 | e9 0b 01 00 00 | Use 16-bit length on recv   | jmp len_16bit              |
| 0x463569  | 15 84 db a5 00 | d6 0f b7 c0 90 | Use 16-bit length on send   | call esi ; movzx eax, ax   |
| 0x4635be  | 08             | 06             | Header size adjustment      | add eax, 6                 |
| 0x4635c9  | 08             | 06             | Header size adjustment      | push 6                     |
| 0x4635d2  | 08             | 06             | Header size adjustment      | cmp eax, 6                 |
| 0x47be82  | e8 39 05 00 00 | 83 c4 18 90 90 | Disable google analytics    | add esp, 18h ; nop x2      |

</details>

