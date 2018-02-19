**We lost the Mains -> Powercon cable, so at the moment the stage box is not powered via a powercon cable, but a normal UK mains plug**

We aim to have our PA system running with consistent AC power throughout. We do this for a few reasons:

* To reduce noise and eliminate the possibility that different parts of the system end up running on different AC phases.
* To reduce the number of extensions and connectors that need to be plugged and unplugged each time the PA kit is used.

For our main meeting kit we ensure this consistency by powering the 'stage box' via a single standard 13amp UK AC plug, which is then split as often as needed to provide as many power sockets as required.

The main PA desk requires power, and that is provided from the 'stage box' via a standard mains cable. Each end of the cable has a colour coded powercon connector rather than a standard mains plug or socket. This is so that we can plug the cables in via a connector that fits into a standard XLR rack mount, i.e. it makes stage box _neater_.

Powercon is a proprietary power connector manufactured by Neutrik [further details are available on Wikipedia](https://en.wikipedia.org/wiki/PowerCon).

![Powercon plug](https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Powercon_stecker_spannungsfuerend.jpg/180px-Powercon_stecker_spannungsfuerend.jpg)  ![Powercon socket](https://upload.wikimedia.org/wikipedia/commons/thumb/2/23/Powercon_buchse_spannungsempfangend.jpg/180px-Powercon_buchse_spannungsempfangend.jpg)

 The key points for us are:

* There's a blue connector for power flows out of the plug into the socket.
* There's a white connector for power flows out of the socket into the plug.
* Connect a plug and socket by an insert and twist motion
* Disconnect via pulling back on the lock and twisting and then pulling the plug out.
* The version that Jubilee use is not rated for disconnection 'under load'. (This means that technically the plug/socket may break if they are disconnected while the system is powered up. See below for a fuller discussion.)


Connections for our PA main kit
-------------------------------
Roughly:

```
        Wall socket
             +
             |
             |
             |
+------------+-------------------------------------------+
|  Stage box (blue socket)                      STAGE BOX|
|            |                                           |
|            +------------------------------+            |
|            |                              |            |
|            |                              |            |
| Stage box (white socket)       Stage box (white socket)|               Main desk (blue socket)
+------------+------------------------------+------------+                       ^
             |                              |                                    |
             |                              |                                    |
             |                              +------------------------------------+
             v
      4 gang extension

```

There are three main cables relating to power:

* Mains -> Blue powercon plug - 3m cable
* White powercon plug -> Blue powercon plug - 20m cable (strapped to an ethernet cable)
* White powercon plug -> 4 gang UK power socket extension


Power loading of our main kit
-----------------------------

We run our entire PA from a single 13amp socket. A 13amp socket will provide around 3kW of electricity, which is plenty for our requirements which are roughly:

* Main PA desk
* Remote breakout box
* Mic receivers
* Headphone amplifiers
* Laptop
* Wifi access point
* Keyboard(s)
* Guitar amp(s)

And may include

* Powered main speakers

### Connection/disconnection

The powercon connectors we use are technically not rated for connection/disconnection 'under load' which means that we *should* turn the whole system on/off at the mains socket not via (un)plugging the powercon connectors.
However, our load is so low, that disconnecting under load has never proven to be an issue for us. Just be careful if someone decides it is a good idea to run an electric fire off of the PA power circuit.