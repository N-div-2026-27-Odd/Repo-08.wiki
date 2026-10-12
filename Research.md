aimport json
from dataclasses import dataclass, asdict
from typing import List, Optional

@dataclass
class CupSpecifications:
    cup_types: List[str]                  # e.g., ["Single-wall", "Double-wall", "Ripple-wall"]
    volume_range_ml: str                 # e.g., "150ml - 350ml"
    max_height_mm: float                 # Maximum cup height in mm
    max_diameter_mm: float               # Maximum cup brim diameter in mm
    target_volume_reduction_pct: float   # Target reduction percentage (e.g., 70-80%)

@dataclass
class ActuationMechanism:
    mechanism_type: str                  # e.g., "Lead Screw", "Rack and Pinion", "Slider-Crank", "Pneumatic Cylinder"
    prime_mover: str                     # e.g., "High-Torque DC Geared Motor (12V/24V, 60 RPM)"
    rated_torque_kgcm: float             # Required rated torque
    stroke_length_mm: float              # Travel distance of the crushing plate
    cycle_time_seconds: float            # Time to complete 1 full crush + retract stroke

@dataclass
class SensingAndSafety:
    feed_detection_sensor: str           # e.g., "IR Proximity Sensor" or "Ultrasonic Sensor"
    position_limit_switches: str         # e.g., "Micro-limit switches (Top & Bottom travel limits)"
    safety_interlock: str                # e.g., "Door/Chamber reed switch (auto-kill switch)"
    current_overload_protection: bool    # True: stops motor if jamming occurs via current sense
    emergency_stop_present: bool         # Manual override physical latching E-stop

@dataclass
class StructuralDetails:
    frame_material: str                  # e.g., "Mild Steel square tubing (20x20mm)" or "Aluminum extrusion 2020"
    chamber_material: str                # e.g., "Transparent Acrylic / Polycarbonate sheet (3-4mm)"
    crushing_plate_material: str         # e.g., "3mm Mild Steel or Stainless Steel (SS304)"
    bin_capacity_crushed_cups: int       # Storage capacity of collection bin

@dataclass
class CostAndPower:
    operating_voltage_v: float           # e.g., 12.0 or 24.0 V DC
    power_rating_w: float                # e.g., 40W to 60W
    estimated_component_cost_inr: float  # Estimated prototype cost in local currency

@dataclass
class AutomaticPaperCupCrusherSpecs:
    project_title: str
    design_revision: str
    cup_specs: CupSpecifications
    actuation: ActuationMechanism
    sensing_safety: SensingAndSafety
    structure: StructuralDetails
    power_and_cost: CostAndPower

    def display_summary(self):
        print(f"=== {self.project_title} (Rev: {self.design_revision}) ===")
        print("\n1. Cup & Input Target:")
        print(f"   - Target Types: {', '.join(self.cup_specs.cup_types)}")
        print(f"   - Size Envelope: Max {self.cup_specs.max_height_mm}mm H x {self.cup_specs.max_diameter_mm}mm D ({self.cup_specs.volume_range_ml})")
        print(f"   - Volume Reduction Goal: {self.cup_specs.target_volume_reduction_pct}%")

        print("\n2. Drive & Actuation System:")
        print(f"   - Mechanism: {self.actuation.mechanism_type}")
        print(f"   - Motor/Actuator: {self.actuation.prime_mover}")
        print(f"   - Stroke Length: {self.actuation.stroke_length_mm} mm")
        print(f"   - Cycle Duration: {self.actuation.cycle_time_seconds} s")

        print("\n3. Sensing & Safety:")
        print(f"   - Cup Detection: {self.sensing_safety.feed_detection_sensor}")
        print(f"   - Stroke Limits: {self.sensing_safety.position_limit_switches}")
        print(f"   - Chamber Interlock: {self.sensing_safety.safety_interlock}")
        print(f"   - Overload/Jam Protection: {'Included' if self.sensing_safety.current_overload_protection else 'None'}")
        print(f"   - Emergency Stop: {'Included' if self.sensing_safety.emergency_stop_present else 'None'}")

        print("\n4. Structural & Materials:")
        print(f"   - Frame: {self.structure.frame_material}")
        print(f"   - Chamber Enclosure: {self.structure.chamber_material}")
        print(f"   - Crushing Ram: {self.structure.crushing_plate_material}")
        print(f"   - Bin Storage Capacity: ~{self.structure.bin_capacity_crushed_cups} cups")

        print("\n5. Power & Commercials:")
        print(f"   - Supply: {self.power_and_cost.operating_voltage_v}V DC ({self.power_and_cost.power_rating_w}W)")
        print(f"   - Estimated BOM Cost: ₹{self.power_and_cost.estimated_component_cost_inr:,.2f}")

    def save_to_json(self, filename: str = "cup_crusher_specs.json"):
        with open(filename, "w") as f:
            json.dump(asdict(self), f, indent=4)
        print(f"\n[+] Detailed specification saved to '{filename}'")


def create_baseline_paper_cup_crusher() -> AutomaticPaperCupCrusherSpecs:
    """Populates baseline pertinent engineering data for an automatic crusher."""
    return AutomaticPaperCupCrusherSpecs(
        project_title="Automatic Paper Cup Crusher Machine",
        design_revision="v1.0-Automated",
        cup_specs=CupSpecifications(
            cup_types=["Standard Single-Wall Coffee Cup", "Double-Wall Tea Cup", "Vending Machine Cup"],
            volume_range_ml="150 ml - 350 ml",
            max_height_mm=110.0,
            max_diameter_mm=80.0,
            target_volume_reduction_pct=75.0
        ),
        actuation=ActuationMechanism(
            mechanism_type="Vertical Motorized Lead Screw / Rack & Pinion",
            prime_mover="12V High-Torque Planetary Geared DC Motor (30-45 RPM, ~15-20 kg.cm)",
            rated_torque_kgcm=18.0,
            stroke_length_mm=90.0,
            cycle_time_seconds=6.5
        ),
        sensing_safety=SensingAndSafety(
            feed_detection_sensor="TCRT5000 / Sharp Optical IR Sensor at entry chute",
            position_limit_switches="Roller lever microswitches at top and bottom limits",
            safety_interlock="Magnetic reed switch on access door / acrylic cover",
            current_overload_protection=True,
            emergency_stop_present=True
        ),
        structure=StructuralDetails(
            frame_material="20x20mm Aluminum T-Slot Extrusion or Mild Steel Angle Plate",
            chamber_material="4mm Clear Acrylic Sheet (for visibility & finger safety)",
            crushing_plate_material="3mm Laser-cut Mild Steel / Aluminum Disc",
            bin_capacity_crushed_cups=80
        ),
        power_and_cost=CostAndPower(
            operating_voltage_v=12.0,
            power_rating_w=45.0,
            estimated_component_cost_inr=3800.00
        )
    )


if __name__ == "__main__":
    crusher = create_baseline_paper_cup_crusher()
    crusher.display_summary()
    crusher.save_to_json("automatic_paper_cup_crusher_info.json")


<img src="sandbox:/mnt/data/automatic_paper_cup_crusher_first_table.png" alt="Automatic Paper Cup Crusher Chart">









https://youtu.be/1VX6MGkcZn4?si=1yUPjMH-aTXFR0iY

https://youtu.be/ansARGeblZs?si=0XbQiZsh_CJVs-q2