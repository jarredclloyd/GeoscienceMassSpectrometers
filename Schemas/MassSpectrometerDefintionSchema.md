<!--
SPDX-FileCopyrightText: Copyright © 2026 Jarred C. Lloyd
SPDX-FileContributor: Jarred C. Lloyd <83tqjge4e@mozmail.com>

SPDX-License-Identifier: CC-BY-4.0
-->

# Mass Spectrometer Definition Schema

## Overview

The **MassSpectrometerDefinition** schema describes a manufacturer-defined mass spectrometer configuration. A definition record contains information that is common to all physical instances of an instrument model and is intended to be referenced by one or more instrument instance records.

Examples include:

- Agilent 8900 ICP-QQQ (G3665A)
- Thermo Scientific Neptune Plus
- Nu Instruments Nu Plasma II
- Isotopx Phoenix TIMS

The schema captures:

- Instrument identity and manufacturer information
- Instrument classification
- Ion source
- Mass analysis architecture
- Cell gas handling capabilities
- Detector configuration
- Supporting documentation and reference material

Physical instrument details such as serial numbers, commissioning dates, laboratory ownership, maintenance history, and modifications should be recorded in a separate `MassSpectrometerInstance` record.

---

# Required Fields

| Field | Type | Description |
|---------|---------|---------|
| `schema` | String | Must equal `MassSpectrometerDefinition`. |
| `schema_version` | String | Semantic version of the metadata schema. |
| `id` | String | Globally unique identifier for the instrument definition. |
| `identity` | Object | Instrument identity information. |
| `instrument_class` | String | Instrument classification. |

---

# Top-Level Fields

## schema

Constant value:

```yaml
schema: MassSpectrometerDefinition
```

---

## schema_version

Schema version using semantic versioning.

Example:

```yaml
schema_version: 1.0.0
```

---

## id

Unique machine-readable identifier for the instrument definition.

### Rules

- Lowercase letters (`a-z`)
- Numbers (`0-9`)
- Underscores (`_`)
- Hyphens (`-`)

### Examples

```yaml
id: agilent_8900_g3665a
```

```yaml
id: thermo_neptune_plus
```

```yaml
id: nu_plasma_ii_hr
```

---

## introduced_year

Year the instrument model was introduced.

Example:

```yaml
introduced_year: 2016
```

---

# Identity

Manufacturer and product identity information.

## Structure

```yaml
identity:
  manufacturer:
  model:
  vendor_model_code:
  name:
  variants:
```

## Fields

| Field | Type | Required | Description |
|---------|---------|---------|---------|
| `manufacturer` | String | ✓ | Instrument manufacturer. |
| `model` | String | ✓ | Vendor model name or designation. |
| `vendor_model_code` | String |  | Vendor-specific model code or ordering code. |
| `name` | String |  | Human-readable instrument name. |
| `variants` | Array[String] |  | Available configurations or variants. |

## Example

```yaml
identity:
  manufacturer: Agilent
  model: 8900
  vendor_model_code: G3665A
  name: Agilent 8900 ICP-QQQ

  variants:
    - S-lens
    - X-lens
```

---

# Instrument Class

High-level instrument classification.

## Allowed Values

```text
ICP-MS
ICP-MS/MS
MC-ICP-MS
TIMS
SIMS
Q-ICP-MS
SF-ICP-MS
IRMS
Noble Gas MS
Other
```

## Example

```yaml
instrument_class: ICP-MS/MS
```

---

# Ion Source

Describes the method used to generate ions.

## Structure

```yaml
ion_source:
  type:
```

## Example

```yaml
ion_source:
  type: inductively coupled plasma
```

### Common Values

```text
inductively coupled plasma
thermal ionisation
secondary ion source
electron impact
gas source
```

---

# Mass Analysis

Describes the ion-optical architecture responsible for mass analysis.

## Structure

```yaml
mass_analysis:
  configuration:
  components:
```

---

## Configuration

Concise description of the overall mass-analysis architecture.

### Examples

```yaml
configuration: QoQ
```

```yaml
configuration: MC-Sector
```

```yaml
configuration: Sector
```

```yaml
configuration: TOF
```

---

## Components

Ordered list describing the mass-analysis pathway.

### Structure

```yaml
components:
  - type:
    role:
    vendor_name:
    xml_name:
```

| Field | Type | Description |
|---------|---------|---------|
| `type` | String | Physical component type. |
| `role` | String | Functional purpose. |
| `vendor_name` | String | Vendor terminology used in manuals. |
| `xml_name` | String | Vendor software or XML identifier. |
| `gases_supported` | Array[String] | Supported gases, where applicable. |

---

### Example: Agilent 8900

```yaml
mass_analysis:
  configuration: QoQ

  components:
    - type: quadrupole mass analyser
      role: precursor filter
      vendor_name: Q1
      xml_name: QF

    - type: octopole reaction system
      role: reaction cell
      vendor_name: ORS
      xml_name: Cell

    - type: quadrupole mass analyser
      role: product filter
      vendor_name: Q2
      xml_name: QS
```

---

# Cell Gas Inlets

Describes gas inlets associated with collision/reaction cells.

## Structure

```yaml
cell_gas_inlets:
  - name:
    gases_supported:
    calibration_gas:
    notes:
```

---

## Gas Inlet

### Example

```yaml
- name: Helium Cell Gas Inlet

  gases_supported:
    - He
```

---

## Calibration Gas

Defines the default gas mixture used to calibrate a gas inlet.

### Example

```yaml
calibration_gas:
  composition:

    - gas: He
      fraction:
        value: 90
        unit: percent

    - gas: NH3
      fraction:
        value: 10
        unit: percent

  full_scale:
    value: 10
    unit: mL/minute
```

---

## Gas Mixture Components

### Structure

```yaml
- gas:
  fraction:
    value:
    unit:
```

### Example

```yaml
- gas: NH3
  fraction:
    value: 10
    unit: percent
```

---

# Detector

Describes the detector used by the instrument.

## Structure

```yaml
detector:
  type:
```

## Example

```yaml
detector:
  type: electron multiplier
```

### Common Values

```text
electron multiplier
faraday cup
faraday array
daly detector
secondary electron multiplier
microchannel plate
```

---

# References

Structured references supporting the instrument definition.

## Structure

```yaml
references:
  - title:
    publisher:
    document_type:
    revision:
    year:
    manual_part_number:
    sha256:
```

## Example

```yaml
references:
  - title: Agilent 8900 Triple Quadrupole ICP-MS Hardware Maintenance Manual

    publisher: Agilent Technologies

    document_type: Maintenance Manual

    revision: A

    year: 2016

    manual_part_number: G3666-90000
```

---

# Vendor Extensions

Optional location for vendor-specific metadata that does not belong in the core schema.

## Example

```yaml
vendor_extensions:

  agilent:

    software:
      masshunter_version: 5.2

    xml_names:
      q1: QF
      q2: QS
      cell: Cell
```

This field may contain arbitrary vendor-specific information and should not be relied upon for cross-platform interoperability.

---

# Complete Example

```yaml
schema: MassSpectrometerDefinition
schema_version: 1.0.0

id: agilent_8900_g3665a

introduced_year: 2016

identity:
  manufacturer: Agilent
  model: 8900
  vendor_model_code: G3665A
  name: Agilent 8900 ICP-QQQ

  variants:
    - S-lens
    - X-lens

instrument_class: ICP-MS/MS

ion_source:
  type: inductively coupled plasma

mass_analysis:
  configuration: QoQ

  components:
    - type: quadrupole mass analyser
      role: precursor filter
      vendor_name: Q1
      xml_name: QF

    - type: octopole reaction system
      role: reaction cell
      vendor_name: ORS
      xml_name: Cell

    - type: quadrupole mass analyser
      role: product filter
      vendor_name: Q2
      xml_name: QS

detector:
  type: electron multiplier
```

---

# Design Principles

1. Definitions describe instrument models, not individual instruments.

2. Physical instruments should be represented by separate instance records.

3. Mass-analysis architectures should be represented explicitly through ordered components.

4. Vendor terminology should be preserved where useful but not replace generic descriptions.

5. The schema should remain extensible for future support of ICP-MS, MC-ICP-MS, TIMS, SIMS, IRMS, noble gas MS, TOF, Orbitrap, and other mass spectrometer classes.