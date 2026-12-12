# tooluniverse-extras

An out-of-tree [ToolUniverse](https://github.com/mims-harvard/ToolUniverse) plugin package
providing non-life-science tools across three domains. It registers through the
`tooluniverse.plugins` entry-point group and is discovered automatically when `tooluniverse`
is imported.

All 11 tools are **keyless** (no API key / `required_env`).

## Tools

### Soil (`soil_tool.py`)
- `SoilGrids_query_properties` — ISRIC SoilGrids soil property values at a lat/lon.
- `SoilGrids_classify_soil_type` — WRB soil-type classification at a lat/lon.
- `USDA_SSURGO_get_soil_at_point` — USDA SSURGO soil map unit at a point (US only).

### Energy / emissions (`carbon_intensity_tool.py`, `epa_ghgrp_tool.py`)
- `CarbonIntensity_get_national_intensity` — UK national carbon intensity (gCO2/kWh).
- `CarbonIntensity_get_generation_mix` — UK generation mix by fuel.
- `EPA_GHGRP_search_facilities` — search US EPA GHGRP facilities.
- `EPA_GHGRP_get_facility_emissions` — annual greenhouse-gas emissions for a facility.

### Nuclear data (`iaea_nds_tool.py`)
- `IAEA_get_nuclide_ground_state` — ground-state properties of a nuclide.
- `IAEA_get_nuclear_levels` — excited nuclear energy levels.
- `IAEA_get_decay_radiation` — decay radiation (alpha/beta/gamma) data.
- `IAEA_get_fission_yields` — fission product yields.

## Install

```bash
pip install tooluniverse
pip install -e /path/to/tooluniverse-extras
```

## Verify

```bash
python -c "from tooluniverse import ToolUniverse; tu = ToolUniverse(); tu.load_tools(); \
print('CarbonIntensity_get_national_intensity' in tu.all_tool_dict)"
```
