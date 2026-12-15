.. zephyr:code-sample:: ble_peripheral_low_power
   :name: Low Power Peripheral
   :relevant-api: bluetooth

   Advertise as a connectable Bluetooth LE peripheral and sleep whenever idle.

Overview
********

Similar to the :zephyr:code-sample:`ble_peripheral_hr` sample, but without any
GATT services (HRS, BAS, DIS) and with no periodic work. The main thread blocks
until a connect or disconnect event, so the system can enter its lowest power
state between Bluetooth events. Advertising restarts after a disconnection.

Requirements
************

* A board with Bluetooth LE and power management support

Building and Running
********************

.. zephyr-app-commands::
   :zephyr-app: samples/bluetooth/peripheral_low_power
   :board: lp_em_cc2340r53
   :goals: build flash
