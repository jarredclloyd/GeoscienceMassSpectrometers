<!--
SPDX-FileCopyrightText: Copyright © 2026 Jarred C. Lloyd
SPDX-FileContributor: Jarred C. Lloyd <83tqjge4e@mozmail.com>

SPDX-License-Identifier: CC-BY-4.0
-->

# Mass Spectrometer Instance Schema

## Overview

The **MassSpectrometerInstance** schema describes a specific physical instrument.

Each instance references a corresponding
`MassSpectrometerDefinition` record that describes the vendor-defined
instrument architecture.

Examples:

- Agilent 8900 serial number SG22283203
- Agilent 8900 serial number SG21304086
- Thermo Scientific Neptune Plus serial number N12345

Instance records contain information unique to a specific instrument,
including:

- Manufacturer serial numbers
- Laboratory assignments
- Physical location
- Commissioning dates
- Operational status
- Hardware modifications
- Service history

---

# Required Fields

| Field | Type | Description |
|---------|---------|---------|
| `schema` | String | Must equal `MassSpectrometerInstance`. |
| `schema_version` | String | Metadata schema version. |
| `id` | String | Persistent registry identifier. |
| `definition_id` | String | Referenced instrument definition. |
| `manufacturer_serial_number` | String | Vendor serial number. |

---

# Identifier Design

The registry identifier should be stable and never reused.

Format:

```text
CC-ORG-CLASS-NNNNNN
```

Where:

| Component | Meaning |
|------------|------------|
| `CC` | ISO-3166 country code |
| `ORG` | Registry organisation code |
| `CLASS` | Instrument class |
| `NNNNNN` | Sequential registry number |

Examples:

```text
AU-AM-ICPMS-001
AU-AM-ICPMS-002
AU-AM-MCICPMS-001
AU-AM-TIMS-001
```

Identifiers refer to physical instruments, not laboratory positions.

An identifier is retained if an instrument:

- Changes laboratory
- Changes institution
- Changes owner
- Is refurbished
- Is upgraded

A replacement instrument receives a new identifier.

---

# Structure

```yaml
schema:
schema_version:

id:
doi:

definition_id:

manufacturer_serial_number:

location:
lifecycle:
identifiers:
hardware:
modifications:
references:
notes:
```

---

# Definition Reference

Links the instance to its corresponding definition.

Example:

```yaml
definition_id: agilent_8900_g3665a
```

---

# Manufacturer Serial Number

Vendor-assigned serial number.

Example:

```yaml
manufacturer_serial_number: SG22283203
```

---

# Location

Current instrument location.

```yaml
location:
  country:
  institution:
  facility:
  laboratory:
```

Example:

```yaml
location:
  country: AU

  institution:
    name: University of Adelaide
    ror: https://ror.org/01jvyrv07

  facility:
    name: Adelaide Microscopy

  laboratory:
    name: Environmental Geochemistry
```

---

# Lifecycle

Tracks operational state.

```yaml
lifecycle:
  commission_date:
  decommission_date:
  status:
```

Allowed statuses:

```text
planned
commissioning
operational
maintenance
retired
decommissioned
```

Example:

```yaml
lifecycle:
  commission_date: 2022-09-07

  status: operational
```

---

# Local Identifiers

Local facility identifiers.

```yaml
identifiers:
  local_identifier:
  asset_identifier:
```

Example:

```yaml
identifiers:
  local_identifier: ICPMS01
```

These identifiers may change over time and should not be used as permanent references.

---

# Hardware

Describes currently installed hardware unique to this instrument.

```yaml
hardware:

  sampler_cone:

  skimmer_cone:

  torch:

  detector:
```

Example:

```yaml
hardware:

  sampler_cone:
    material: Nickel
    manufacturer: Agilent

  skimmer_cone:
    material: Nickel
    manufacturer: Agilent
```

---

# Modifications

Tracks departures from the manufacturer definition.

```yaml
modifications:

  - date:
    description:
```

Example:

```yaml
modifications:

  - date: 2026-05-14

    description: Replaced electron multiplier detector

  - date: 2027-03-02

    description: Installed platinum sampler cone
```

---

# References

Supporting documentation specific to this physical instrument.

```yaml
references:
  - title:
```

Examples:

- Installation reports
- Service reports
- Commissioning reports
- Calibration certificates

---

# Notes

Additional information not represented elsewhere.

Example:

```yaml
notes:
  - Instrument relocated from North Terrace campus to Waite campus in 2028.
```

---

# Example Record

```yaml
schema: MassSpectrometerInstance

schema_version: 1.0.0

id: AU-AM-ICPMS-000001

definition_id: agilent_8900_g3665a

manufacturer_serial_number: SG22283203

location:
  country: AU

  institution:
    name: University of Adelaide
    ror: https://ror.org/01jvyrv07

  facility:
    name: Adelaide Microscopy

lifecycle:
  commission_date: 2022-09-07T16:26:23.644952+09:30

  status: operational

identifiers:
  local_identifier: ICPMS01

hardware:

  sampler_cone:
    material: Nickel

  skimmer_cone:
    material: Nickel

modifications: []

notes: []
```