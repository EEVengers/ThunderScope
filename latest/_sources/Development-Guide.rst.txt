.. _Development-Guide:

Development Guide
=================

The ThunderScope hardware is supported by a full stack of open-source projects that provide the gateware, drivers, and application software.


.. image:: ./_images/dev-stack-dark.png
    :alt: ThunderScope technology stack description
    :class: only-dark
    
.. image:: ./_images/dev-stack-light.png
    :alt: ThunderScope technology stack description
    :class: only-light

Gateware
--------

ThunderScope LiteX
~~~~~~~~~~~~~~~~~~

The ThunderScope gateware is designed using LiteX.  The gateware is written in Python using a mix of open-source and custom modules.  The LiteX framework produces HDL and the appropriate support files to compile the gateware using AMD's Vivado toolchain.

`ThunderScope LiteX Project <https://github.com/eevengers/thunderscope_litex/>`_

For more information on LiteX, see the `LiteX Framework Project <https://github.com/enjoy-digital/litex>`_ repo on GitHub.

Cross-Platform Kernel Driver
----------------------------

The LiteX DMA provides a base PCIe driver that is ported and expanded to support ThunderScope on all operating systems.  The ThunderScope driver provides an API to read sample data from the DMA, and read/write IOCTLs for the registers present in the gateware.  The individual repositories below provide the source for the LiteX driver on each platform.

`ThunderScope Linux Kernel Driver <https://github.com/EEVengers/ts_litex_driver_linux>`_

`ThunderScope Windows Kernel Driver <https://github.com/EEVengers/ts_litex_driver_win>`_

`ThunderScope MacOS Kernel Driver <https://github.com/EEVengers/ts_litex_driver_macos>`_

Software
--------

libtslitex Library
~~~~~~~~~~~~~~~~~~

The libtslitex project implements the low-level hardware control modules for each part of the ThunderScope hardware.  

`libtslitex Library Project <https://github.com/eevengers/libtslitex>`_

`libtslitex Library Documentation <https://docs.eevengers.com/libtslitex>`_

TS.NET Engine
~~~~~~~~~~~~~

TS.NET is a cross-platform project that provides instrument management and software triggering engine for the ThunderScope.  Written in C# and using the .NET framework, the TS.NET.Engine application uses a socket interface to serve an SCPI interface and data streams to client software.  TS.NET also implements an application used for the ThunderScope test bench and factory calibration procedures.

`TS.NET Project <https://github.com/eevengers/TS.NET>`_

ngscopeclient
~~~~~~~~~~~~~

ngscopeclient is a multi-instrument data analysis GUI application that is the primary way to view and interact with the waveforms captured by the ThunderScope.

`ngscopeclient Project <https://github.com/ngscopeclient/scopehal-apps>`_

`ngscopeclient Development Documentation <https://www.ngscopeclient.org/devdocs/>`_
