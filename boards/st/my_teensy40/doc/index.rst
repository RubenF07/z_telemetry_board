.. _my_teensy40:

My Teensy 4.0 (PJRC Teensy 4.0)
###############################

Custom in-repo board definition (``boards/st/my_teensy40``), derived from
Zephyr's ``pjrc/teensy4`` / ``teensy40`` board. The board identifier is
``my_teensy40``, so build and flash with ``west build -b my_teensy40 .`` and
``west flash``.

The user LED is exposed through the ``led0`` alias (``board_led`` = ``gpio2``
pin 3, Teensy pin 13).

Overview
********

The Teensy is a complete USB-based microcontroller development system, in a
very small footprint, capable of implementing many types of projects. All
programming is done via the USB port.

.. figure:: img/teensy40.jpg
   :align: center
   :alt: Teensy 4.0

   (Credit: https://www.pjrc.com)

Hardware
********

- MIMXRT1062DVL6A MCU (600 MHz, 1024 KB on-chip memory)
- 16 Mbit QSPI Flash
- User LED
- USB 2.0 host connector

See the `Teensy 4.0 Website`_ for a complete hardware description.

For more information, check the `i.MX RT1060 Datasheet`_.

Supported Features
==================

The Teensy 4.0 board configuration supports the following hardware
features:

+-----------+------------+----------------------+
| Interface | Controller | Driver/Component     |
+===========+============+======================+
| ADC       | on-chip    | adc                  |
+-----------+------------+----------------------+
| CLOCK     | on-chip    | clock_control        |
+-----------+------------+----------------------+
| FLASH     | on-chip    | flash                |
+-----------+------------+----------------------+
| GPIO      | on-chip    | gpio                 |
+-----------+------------+----------------------+
| I2C       | on-chip    | i2c                  |
+-----------+------------+----------------------+
| I2S       | on-chip    | i2s                  |
+-----------+------------+----------------------+
| NVIC      | on-chip    | arch/arm             |
+-----------+------------+----------------------+
| PWM       | on-chip    | pwm                  |
+-----------+------------+----------------------+
| RTC       | on-chip    | system clock         |
+-----------+------------+----------------------+
| SPI       | on-chip    | spi                  |
+-----------+------------+----------------------+
| CAN       | on-chip    | can                  |
+-----------+------------+----------------------+
| UART      | on-chip    | serial               |
+-----------+------------+----------------------+
| USB       | on-chip    | usb                  |
+-----------+------------+----------------------+
| TRNG      | on-chip    | entropy              |
+-----------+------------+----------------------+
| WDT       | on-chip    | watchdog             |
+-----------+------------+----------------------+

Other hardware features have not been enabled yet for this board.

Connections and IOs
===================

Pin mappings from Teensy to MIMXRT1062 SoC.

+-----+------------+-------------------------------------+
| Pin | Pad ID     | Usage                               |
+=====+============+=====================================+
|  0  | AD_B0_03   | GPIO1_3 / UART6_RX / CAN2_RX        |
+-----+------------+-------------------------------------+
|  1  | AD_B0_02   | GPIO1_2 / UART6_TX / CAN2_TX        |
+-----+------------+-------------------------------------+
|  2  | EMC_04     | GPIO4_4                             |
+-----+------------+-------------------------------------+
|  3  | EMC_05     | GPIO4_5                             |
+-----+------------+-------------------------------------+
|  4  | EMC_06     | GPIO4_6                             |
+-----+------------+-------------------------------------+
|  5  | EMC_08     | GPIO4_8                             |
+-----+------------+-------------------------------------+
|  6  | B0_10      | GPIO2_10                            |
+-----+------------+-------------------------------------+
|  7  | B1_01      | GPIO2_17 / UART4_RX                 |
+-----+------------+-------------------------------------+
|  8  | B1_00      | GPIO2_16 / UART4_TX                 |
+-----+------------+-------------------------------------+
|  9  | B0_11      | GPIO2_11                            |
+-----+------------+-------------------------------------+
| 10  | B0_00      | GPIO2_0                             |
+-----+------------+-------------------------------------+
| 11  | B0_02      | GPIO2_2                             |
+-----+------------+-------------------------------------+
| 12  | B0_01      | GPIO2_1                             |
+-----+------------+-------------------------------------+
| 13  | B0_03      | GPIO2_3 / LED                       |
+-----+------------+-------------------------------------+
| 14  | AD_B1_02   | GPIO1_18 / UART2_TX                 |
+-----+------------+-------------------------------------+
| 15  | AD_B1_03   | GPIO1_19 / UART2_RX                 |
+-----+------------+-------------------------------------+
| 16  | AD_B1_07   | GPIO1_23 / UART3_RX / I2C3_SCL      |
+-----+------------+-------------------------------------+
| 17  | AD_B1_06   | GPIO1_22 / UART3_TX / I2C3_SDA      |
+-----+------------+-------------------------------------+
| 18  | AD_B1_01   | GPIO1_17 / I2C1_SDA                 |
+-----+------------+-------------------------------------+
| 19  | AD_B1_00   | GPIO1_16 / I2C1_SCL                 |
+-----+------------+-------------------------------------+
| 20  | AD_B1_10   | GPIO1_26 / UART8_TX                 |
+-----+------------+-------------------------------------+
| 21  | AD_B1_11   | GPIO1_27 / UART8_RX                 |
+-----+------------+-------------------------------------+
| 22  | AD_B1_08   | GPIO1_24 / CAN1_TX                  |
+-----+------------+-------------------------------------+
| 23  | AD_B1_09   | GPIO1_25 / CAN1_RX                  |
+-----+------------+-------------------------------------+
| 24  | AD_B0_12   | GPIO1_12 / UART1_TX / I2C4_SCL      |
+-----+------------+-------------------------------------+
| 25  | AD_B0_13   | GPIO1_13 / UART1_RX / I2C4_SDA      |
+-----+------------+-------------------------------------+
| 26  | AD_B1_14   | GPIO1_30 / SPI3_MOSI                |
+-----+------------+-------------------------------------+
| 27  | AD_B1_15   | GPIO1_31 / SPI3_SCK                 |
+-----+------------+-------------------------------------+
| 28  | EMC_32     | GPIO3_18 / UART7_RX                 |
+-----+------------+-------------------------------------+
| 29  | EMC_31     | GPIO4_31 / UART7_TX                 |
+-----+------------+-------------------------------------+
| 30  | EMC_37     | GPIO3_23 / CAN3_RX                  |
+-----+------------+-------------------------------------+
| 31  | EMC_36     | GPIO3_22 / CAN3_TX                  |
+-----+------------+-------------------------------------+
| 32  | B0_12      | GPIO2_12                            |
+-----+------------+-------------------------------------+
| 33  | EMC_07     | GPIO4_7                             |
+-----+------------+-------------------------------------+

Teensy 4.0 pins 34-39:

+-----+------------+-------------------------------------+
| 34  | SD_B0_03   | GPIO3_15                            |
+-----+------------+-------------------------------------+
| 35  | SD_B0_02   | GPIO3_14                            |
+-----+------------+-------------------------------------+
| 36  | SD_B0_01   | GPIO3_13                            |
+-----+------------+-------------------------------------+
| 37  | SD_B0_00   | GPIO3_12                            |
+-----+------------+-------------------------------------+
| 38  | SD_B0_05   | GPIO3_17                            |
+-----+------------+-------------------------------------+
| 39  | SD_B0_04   | GPIO3_16                            |
+-----+------------+-------------------------------------+

Programming and Debugging
*************************

Flashing
========

The Teensy 4.0 ships with a dedicated bootloader chip, which supports flashing
using USB. This allows easy flashing of new images, but does not support
debugging the device.

#. Build this application for the board:

   .. code-block:: console

      west build -b my_teensy40 .

#. Connect the board to your host computer using USB.

#. Tap the reset button to enter bootloader mode.
   Red LED blinks.

#. Flash the image:

   .. code-block:: console

      west flash

   ``west flash`` uses the ``teensy`` runner and needs ``teensy_loader_cli``
   on ``PATH`` (otherwise pass it explicitly with
   ``west flash --teensy <path-to-teensy_loader_cli>``). The board enables
   ``CONFIG_BUILD_OUTPUT_HEX``, so the generated ``.hex`` is what gets flashed.

#. You should see the orange LED (Teensy pin 13, alias ``led0``) blink.

Configuring a Console
=====================

.. tabs::

   .. group-tab:: UART-Console

      By default console output is mapped to teensy pins 0 (RX1) and 1 (TX1). Connect a usb-to-serial adapter
      to use this serial console. Use the following settings with your serial terminal of choice (minicom, putty,
      etc.):

      - Speed: 115200
      - Data: 8 bits
      - Parity: None
      - Stop bits: 1

   .. group-tab:: USB-Console

      By mapping the console output to USB, a usb-to-serial adapter is no longer required.
      Utilizing the :ref:`snippet-cdc-acm-console` and a config option will enable this feature.

      #. If application code doesn´t enable USB device support, this must be done via Kconfig option.

         .. code-block:: kconfig

            CONFIG_USB_DEVICE_INITIALIZE_AT_BOOT=y

      #. Build application including the snippet.

         .. zephyr-app-commands::
            :zephyr-app: samples/basic/blinky
            :snippets: cdc-acm-console
            :board: my_teensy40
            :goals: flash
            :compact:

      #. After application startup a serial device named like
         ``tty.usbmodem14203`` should appear on your host computer.
         You can use e.g. ``Serial Monitor`` plugin for VScode to monitor.

References
**********

.. target-notes::

.. _Teensy 4.0 Website:
   https://www.pjrc.com/store/teensy40.html

.. _i.MX RT1060 Datasheet:
   https://www.nxp.com/docs/en/nxp/data-sheets/IMXRT1060CEC.pdf
