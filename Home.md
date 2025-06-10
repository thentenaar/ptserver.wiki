
## Getting Started

### Obtaining the Client

The [client versions](https://github.com/thentenaar/ptserver/wiki/Client-Versions)
page contains a list of versions and where to obtain them. You can also
navigate to a specific version using the page navigation tool in the
sidebar.

### Registry Settings

In order for the client to figure out where to connect, it typically
uses the following registry keys:

|                   Key                       |   Type    | Contents                               |
| ------------------------------------------- | --------- | -------------------------------------- |
| ``HKEY_CURRENT_USER\Software\Paltalk\host`` | REG_SZ    | Server IPv4 Address (numbers-and-dots) |
| ``HKEY_CURRENT_USER\Software\Paltalk\port`` | REG_DWORD | Server TCP port number (5001)          |

If these are not present, the client will reach out to the server over
HTTP to obtain the location. ``ptserver`` needs the ``-x`` option to
convey the IP address the client should connect to (if it isn't
``127.0.0.1``.)

### DNS Settings

Paltalk uses a wide variety of various hostnames for a whole array of
purposes. Generally, these addresses either don't resolve nowadays or
point to once-utilized IP addresses.

You'll want to add the following to your ``/etc/hosts`` (or
``C:\windows\system32\drivers\etc\hosts`` for the client.)
You may substitute the IP address of the machine running the server
for ``127.0.0.1``.

<details>
<summary>Hosts Entries</summary>

```
127.0.0.1   www.paltalk.com
127.0.0.1   advertising.paltalk.com
127.0.0.1   router.paltalk-entry.com
127.0.0.1   pt-entry.paltalk.com
127.0.0.1   service.paltalk.com
127.0.0.1   commerce.paltalk.com
127.0.0.1   register.paltalk.com
127.0.0.1   connect.paltalk.com
127.0.0.1   connect.paltalkconnect.com
127.0.0.1   qos.paltalkconnect.com
127.0.0.1   client.paltalk.com
127.0.0.1   games.paltalk.com
127.0.0.1   download.paltalk.com
127.0.0.1   people.paltalk.com
127.0.0.1   centurylink.paltalk.com
127.0.0.1   my.paltalk.com
127.0.0.1   support.paltalk.com
127.0.0.1   home.paltalk.com
127.0.0.1   www.palpersonals.com
127.0.0.1   trk.kissmetrics.com
```
</details>

