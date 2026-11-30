Disabled the EAS ``day_louvers`` feature (``EAS/v9`` and ``EAS/v10`` ``_init.yaml``) to temporarily stop constant daytime louver demands.
Synchronized ``EAS/v10/_init.yaml`` with the ``v9`` tuning made since ``v10`` was created: glycol dew point constraint disabled (``glycol_dew_point_margin: -100``), TMA convergence ``timeout`` 60 s, ``fan_speed_max`` 1500, ``fan_glycol_heater_offset_max`` -2.0.
