.. _Version_History:

===============
Version History
===============

.. towncrier release notes start

v0.30.8 (2027-01-01)
====================

New Features
------------

- Watcher: for GlycolSensorSupplyFlowChiller alarms, updated num_samples from 25 to 60 to reduce frequency of false alarms due to CSC reconnection. (`SSW-3390 <https://rubinobs.atlassian.net//browse/SSW-3390>`_)


Bug Fixes
---------

- Switched Keysight Electrometers (101, 102, 103) to use TCPIP/SCPI raw socket port. (`SSW-3245 <https://rubinobs.atlassian.net//browse/SSW-3245>`_)


v0.30.7 (2026-12-17)
====================

Other Changes and Additions
---------------------------

- Synchronized ``EAS/v10/_init.yaml`` with the ``v9`` tuning made since ``v10`` was created: glycol dew point constraint disabled (``glycol_dew_point_margin: -100``), TMA convergence ``timeout`` 60 s, ``fan_speed_max`` 1500, ``fan_glycol_heater_offset_max`` -2.0.
  Retuned ``EAS/v10`` nighttime louver control: inside windspeed target 4.0 m/s with 0.5 m/s deadband, upwind/downwind steps 25%/50%, outside wind direction averaged over 120 s, inside anemometers averaged over 60 s, nighttime adjustment interval 60 s (was 15 s). (`SVAB-28 <https://rubinobs.atlassian.net//browse/SVAB-28>`_)


v0.30.6 (2026-12-16)
====================

New Features
------------

- Updated Watcher configuration (SCC-33): Added Simonyi M1M3 Glass Surface DewPointDepression alarm with limits. (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)
- Updates Electrometer:103 config to be a Keysight instead of a Keithley. (`RSO-1239 <https://rubinobs.atlassian.net//browse/RSO-1239>`_)


Other Changes and Additions
---------------------------

- Added location details for Main Generator 1 and Main Generator 2 (ESS:305 and ESS:306). (`SSW-3247 <https://rubinobs.atlassian.net//browse/SSW-3247>`_)


v0.30.5 (2026-11-19)
====================

Other Changes and Additions
---------------------------

- Updated Watcher configuration (SCC-33): Changed DewPointDepression and Humidity alarm names to help clarify their location. (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)


v0.30.4 (2026-11-18)
====================

New Features
------------

- Updated Watcher configuration (SCC-33): WeatherStation & Simonyi Humidity alarms have been removed. (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)
- Updated Watcher configuration (SCC-33): Simonyi External DewPointDepression is now WeatherStation DewPointDepression and has the new limits (2°C/1°C) and new hysteresis (0.2 → 0.85°C). (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)
- Updated Watcher configuration (SCC-33): Simonyi DewPointDepression internal alarms are now separated into ESS 111, 112, and 113 alarms. Each is a warning alarm at 2°C. (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)
- Updated Watcher configuration (SCC-33): AT External DewPointDepression has been removed. (`RSO-1189 <https://rubinobs.atlassian.net//browse/RSO-1189>`_)


v0.30.3 (2026-11-11)
====================

Other Changes and Additions
---------------------------

- Added M1M3 flow meters. (`SSW-3141 <https://rubinobs.atlassian.net//browse/SSW-3141>`_)
- Added ESS 132 (M1M3 Thermal Gradients). (`SSW-3141 <https://rubinobs.atlassian.net//browse/SSW-3141>`_)


v0.30.2 (2026-11-11)
====================

Other Changes and Additions
---------------------------

- Updated EAS v9 configuration: reduced the TMA convergence timeout from 3600 s to 60 s. (`SVAB-28 <https://rubinobs.atlassian.net//browse/SVAB-28>`_)
- Updated EAS v9 configuration: changed the maximum fan glycol heater offset from -1.6 to -2.0. (`SVAB-28 <https://rubinobs.atlassian.net//browse/SVAB-28>`_)
- Updated EAS v9 configuration: disabled the glycol dew point constraint. (`SVAB-28 <https://rubinobs.atlassian.net//browse/SVAB-28>`_)
- Updated EAS v9 configuration: reduced maximum TMA fan speed from 1700 to 1500. (`SVAB-28 <https://rubinobs.atlassian.net//browse/SVAB-28>`_)


v0.30.1 (2026-11-05)
====================

Other Changes and Additions
---------------------------

- Changed VEC-04 fan windspeed threshold from 10 m/s to 30 m/s. (`SCC-32 <https://rubinobs.atlassian.net//browse/SCC-32>`_)


v0.30.0 (2026-10-16)
====================

New Features
------------

- Updated EAS configuration to schema v10, adding the louver section for nighttime louver control and the in-dome anemometer ESS indices. The v9 configuration is kept for EAS versions from before OSW-1891. (`OSW-2426 <https://rubinobs.atlassian.net//browse/OSW-2426>`_)


v0.29.0 (2026-09-30)
====================

New Features
------------

- Updated Watcher configuration to add ClosedLoopDisabled alarm for Summit and BTS. (`OSW-2923 <https://rubinobs.atlassian.net//browse/OSW-2923>`_)
- Updated Watcher configuration to add MTImageIngestionLag alarm for Summit and BTS. (`SSW-2997 <https://rubinobs.atlassian.net//browse/SSW-2997>`_)
- Updated Watcher configuration to add Telemetry alarm for missing DIMM:1 telemetry for Summit and BTS. (`SSW-2997 <https://rubinobs.atlassian.net//browse/SSW-2997>`_)
- Updated Watcher configuration to add MTAOSLag alarm for Summit and BTS. (`SSW-2997 <https://rubinobs.atlassian.net//browse/SSW-2997>`_)


Documentation
-------------

- Add support for towncrier. (`OSW-2923 <https://rubinobs.atlassian.net//browse/OSW-2923>`_)


Other Changes and Additions
---------------------------

- Update license headers. (`OSW-2923 <https://rubinobs.atlassian.net//browse/OSW-2923>`_)
