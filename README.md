# Fuel-tuning-
"""
AutoPeakPerformance01 - Fuel Injection Tuning Calculator
Author: Samuel Mburu
Description: Calculates injector pulse width, fuel requirements, and basic tuning adjustments
for gasoline engines. Useful for diagnostics and performance tuning.
"""

import numpy as np

class FuelTuner:
    def __init__(self):
        self.fuel_density = 0.74  # kg/L for gasoline
        self.stoich_afr = 14.7    # Gasoline stoichiometric AFR
        self.injector_flow_rate = 300  # cc/min (change to your injectors)
        
    def calculate_injector_pw(self, rpm, load_maf_gs, target_afr=12.5, num_cylinders=4, duty_cycle_max=0.85):
        """
        Calculate required injector pulse width in milliseconds
        """
        # Air mass per cycle per cylinder (approximate)
        air_mass_per_cyl = (load_maf_gs * 1000) / (rpm * num_cylinders / 60 / 2)  # grams per cycle
        
        # Required fuel mass
        fuel_mass = air_mass_per_cyl / target_afr  # grams
        
        # Injector flow rate in g/s
        flow_gps = (self.injector_flow_rate * self.fuel_density / 60) / 1000
        
        # Base pulse width (ms)
        pw_base = (fuel_mass / flow_gps) * 1000
        
        # Duty cycle safety
        duty_cycle = (pw_base * rpm) / (120000 / num_cylinders)  # for 4-stroke
        
        if duty_cycle > duty_cycle_max:
            print(f"⚠️  WARNING: Duty cycle too high ({duty_cycle:.1%}) - Consider larger injectors!")
        
        return round(pw_base, 2), round(duty_cycle * 100, 1)
    
    def suggest_tuning_adjustment(self, measured_afr, target_afr):
        """Calculate fuel trim correction"""
        correction = (measured_afr / target_afr) * 100 -
