# Contributing

Questions and ideas go to [Discussions](../../discussions), bugs and requests for devices to
[Issues](../../issues/new/choose). This page is for changes to the code: what is where, which files a script writes, how
to test without hardware, and what a pull request needs. Before a larger change, say in an issue what you plan.

## What to change where

| You want | Change | Tests |
|---|---|---|
| another model of an existing class | nothing here: make the catalog product for yourself with `distill/knxprod_products.py --append` ([Adding products](docs/building-knxprod.md#adding-products)). If the model needs a quirk, that is a change of its class | |
| a value from a Zigbee device | `zlink_attr_ep()` in `firmware/main/zlink.c`: cluster and attribute become a datapoint; a value of a sleeping device goes without an `INI_` bit, as the battery does. `zb_setup_reports()` in `firmware/main/zb.c`: binding and reporting | `firmware/test/host/zlink_test.c` |
| a command to a Zigbee device | `zcl_cmd()` in `firmware/main/zlink.c`; the request itself in `firmware/main/zb.c` | `firmware/test/host/zlink_test.c` |
| a device class, new or changed | `distill/z2m_to_knx.py`, see [below](#a-new-device-class) | `tests/test_class_*.py` |

A class sees only what the firmware passes on. If a value is missing there, the firmware comes first, in a pull request
of its own.

The firmware knows no device model: what differs between the models of a class belongs in the class's model table.

`ep_register()` in `firmware/main/zb.c` gives the gateway's endpoint the clusters Basic, On/Off, Level, Color Control and
Identify. A value of another cluster needs no entry there: with esp-zigbee-lib 2.1.0, reports and read answers of
temperature (0x0402), humidity (0x0405) and battery (0x0001) from a test device arrived in `zb.c` without one. The console
command `rd` reads any attribute, so you can look at a device before you write code.

No host test compiles `firmware/main/zb.c`, the part that talks to the Zigbee stack. Keep decisions out of it and put them
into a header that a test can include, as `zbstart.h`, `ep_pick.h` and `avail.h` do. What arrives in the Zigbee task goes
through the queues of `zlink.c` and `pair.c` and never blocks there.

## Files a script writes

- `templates/<class>/manifest.json` and `templates/<class>/<class>.be` are the output of `distill/z2m_to_knx.py`. The
  commented Berry source is in that script; the `.be` file is what is left of it without comments and indentation. Do not
  edit them by hand, and send them along as the script writes them. Only `templates/zigbee-gateway/manifest.json` is
  written by hand.
- `producer/*.xml` are the product files. Those of the device classes carry the project's signature, and
  `producer/issued.json` lists what has been given out. Leave `producer/` out of a pull request: it is made with the release
  key when a change goes into a release, together with the lists of devices and versions in `README.md` and `docs/`.

On a fresh checkout the script changes nothing. The same must hold for the existing classes after your change:

    python3 distill/z2m_to_knx.py distill/data/ikea-26.57.0.jsonl --vendor IKEA
    git status --short templates/

## A new device class

1. **Definitions.** They come from zigbee-herdsman-converters 26.57.0, one line per definition. Keep the file to the models
   of the new class:

       npm install --prefix /tmp/z2m zigbee-herdsman-converters@26.57.0
       node distill/dump_z2m.cjs /tmp/z2m /tmp/z2m.jsonl
       grep '"model":"SBHT-203C"' /tmp/z2m.jsonl > distill/data/<name>-26.57.0.jsonl

   `distill/z2m_to_knx.py` writes every class it finds a model for, with the models of this run only. Given all definitions
   of a vendor, it would replace the products of the existing classes under the same application number and version.
2. **Script.** In `distill/z2m_to_knx.py`: an entry in `CLASSES` (application number, names, number of the object
   "Available") and, for a new kind of device, a section of the catalog in `SECTIONS`; a function that decides whether a
   definition fits the class and what goes into its model table; the Berry source; a function that builds the manifest;
   and the branches in `build()` and `main()`. `classify_switch()`, `BERRY_SWITCH` and `build_switch()` are the shortest
   example. Refuse what does not fit, with a reason.
3. **New ground.** The existing classes read the model names from `zigbeeModel` only; a definition without it names them in
   `fingerprint`. None has a parameter below zero or an object of DPT 9: `default_bytes()` in `tools/knxprod_gen.py` and
   `segment()` in `tests/vmtest.py` write unsigned numbers.
4. **Firmware.** Two places in `firmware/main/vdev.c` need an entry for a new class: `order_of()`, and, if its devices
   sleep, the default for a device of which that is not known yet (the call of `zlink_sleepy()`).
5. **Tests.** `tests/test_class_<name>.py`, after the pattern of `tests/test_class_switch.py`.
6. **Numbers.** The application number comes from the maintainer; ask in the issue. Once a version has been given out, its
   object numbers and parameters keep their meaning in every later version.

What a class can do is in [berry/PROTOCOL.md](berry/PROTOCOL.md). It runs only when something arrives: a group telegram, a
value from the device, its parameters, or its start. Nothing calls it periodically, a call may take 2 s at most, and its
state is gone after a restart. Every class in use is one Berry VM in the RAM of the ESP32-C6, so keep it short.

## Battery devices

A sleeping device takes a request only while it is awake. Binding and reporting are set up twice: when the device has
joined (`firmware/main/pair.c`), on endpoint 1 and before ETS has given it an application, and after linking
(`firmware/main/zlink.c`). The second time it is usually asleep. `firmware/main/avail.h` says when a sleeping device
counts as gone. No battery sensor has run with the gateway yet, so expect work there.

## Tests

They need no hardware and no ESP-IDF, only gcc, Python 3 and the Python package `cryptography` (43 or later), and take
less than a minute. From the top of the checkout:

    T=$(mktemp -d)
    cd firmware/test/host
    for t in avail_test ep_pick_test kgtjson_test link_sim pair_test tplmem_test vdev_sem zbstart_test zlink_test; do
        gcc -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer -Wno-format \
            -I stubs -I ../../main -o "$T/$t" "$t.c" && "$T/$t" | tail -1
    done
    cd ../../..
    berry/build_hostvm.sh
    for t in tests/test_*.py; do python3 "$t" | tail -1; done

Every line has to end without a failure. [firmware/test/host/README.md](firmware/test/host/README.md) describes the host
tests, the fuzzers included. The firmware is built with ESP-IDF 6.0.1, see
[docs/building-firmware.md](docs/building-firmware.md); no test above replaces that build.

On a pull request GitHub runs these tests and the fuzzers, compares `templates/` with what the script writes, and builds
the firmware for both boards ([tests.yml](.github/workflows/tests.yml)). For a first contribution, a maintainer has to
start the run.

## Trying a class on your own gateway

The released firmware runs only templates signed with the project's keys. Build the firmware with a key of your own in
`TRUST` ([Templates of your own](docs/templates.md#templates-of-your-own)), and give the test a number of its own, outside
0xC000–0xC3FF:

    python3 tools/knxprod_gen.py templates/<class> --app-number 0xCF07 --app-name "My test" \
        --sign-key my-template-key.pem -o /tmp/my-test.xml

With such a number the gateway reports the order number and the hardware type of the dimmable light (properties 15 and
78); the class runs all the same (tried with the dimmable light under 0xCF07, from a bench tool, not with ETS).

Neither the key nor the number belongs in the pull request. Do not hand out product files with the number the class gets
here: for ETS they would be another application than the released one, and every device loaded from them would have to be
replaced.

## The pull request

- One topic, with tests. A change to the firmware and a new class are two pull requests.
- Say what you tested, with which device and which firmware version, and what you did not test. If the change is about a
  device, add the console lines from its join.
- It does not matter which tools you write with. You answer for what you send: read it, run it, and do not state what you
  have not seen.
- Contributions are licensed like the project, GPL-3.0-only with the additional permission in [NOTICE.md](NOTICE.md).
