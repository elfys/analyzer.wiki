This page provides a detailed overview of the database schema used in our project. 
The database schema is designed to manage the hierarchical structure of wafers, chips, and their associated measurements under different conditions. The key components include:

- **Wafers:** Containers that hold multiple chips.
- **Chips:** Individual semiconductor devices with specific types, sizes, and functions.
- **Matrix:** Groups of physically linked chips that are measured together.
- **Conditions:** Environmental and configuration settings under which measurements are taken.
- **Measurements:** Data collected from chips, including Current-Voltage (IV), Capacitance-Voltage (CV), and External Quantum Efficiency (EQE) measurements.

Every table in the schema, except for `alembic_version`, corresponds to a class within the [`orm`](https://github.com/elfys/analyzer/tree/main/orm) directory. These ORM (Object-Relational Mapping) classes facilitate seamless interaction between the application code and the database. For a foundational understanding of ORM concepts, refer to the [SQLAlchemy Documentation](https://docs.sqlalchemy.org/).

All changes to the database structure are managed using [Alembic](https://alembic.sqlalchemy.org/en/latest/), a database migration tool for SQLAlchemy. These migrations are stored in the [`alembic/versions`](https://github.com/elfys/analyzer/tree/main/alembic/versions) directory. Using Alembic ensures database integrity by allowing systematic testing and validation of migrations in the development environment, thereby minimizing the risk of disrupting the production database. The `alembic_version` table tracks the current migration state, ensuring that the database schema remains consistent with the application's requirements.

## Table of Contents

1. [Overview](#overview)
2. [Entities](#entities)
   - [`wafer`](#wafer)
   - [`chip`](#chip)
   - [`chip_state`](#chip_state)
   - [`instrument`](#instrument)
   - [`iv_conditions`](#iv_conditions)
   - [`iv_data`](#iv_data)
   - [`matrix`](#matrix)
   - [`cv_data`](#cv_data)
   - [`eqe_session`](#eqe_session)
   - [`eqe_conditions`](#eqe_conditions)
   - [`eqe_data`](#eqe_data)
   - [`carrier`](#carrier)
   - [`ts_conditions`](#ts_conditions)
   - [`ts_data`](#ts_data)
   - [`misc`](#misc)
   - [`client_version`](#client_version)
   - [`alembic_version`](#alembic_version)
4. [Glossary](#glossary)
5. [Additional Resources](#additional-resources)

---

## Overview

Our project involves measuring various electrical properties of semiconductor chips fabricated on wafers. The database schema is designed to manage the hierarchical structure of wafers, chips, and their associated measurements under different conditions. The key components include:

- **Wafers:** Containers that hold multiple chips.
- **Chips:** Individual semiconductor devices with specific types, sizes, and functions.
- **Matrix:** Groups of physically linked chips that are measured together.
- **Conditions:** Environmental and configuration settings under which measurements are taken.
- **Measurements:** Data collected from chips, including Current-Voltage (IV), Capacitance-Voltage (CV), and External Quantum Efficiency (EQE) measurements.

This documentation details each entity (table) within the database, explaining their fields, purposes, and interconnections.

---

## Schema Diagram

![exported_from_idea drawio](https://github.com/user-attachments/assets/c3a56221-0436-436f-a7d6-8fe429e7831d)


## Entities


### `wafer`
 
Represents wafers, along with their name, batch and type. All chips are linked to certain wafers. The wafer with name "TEST" is used for development and testing purposes.


### `chip`


Represents individual chips (or pixels in case of matrix). Chips can have different types that define their size and functionalities.

### `chip_state`
  
Indicates the state of a chip during measurement, such as "before wafer dicing", "after wire bonding" etc.


### `instrument`

Consists of instruments used in the measurement setup, allowing to identify the location of the performed measurements.


### `iv_conditions`

Defines the conditions under which Current-Voltage (IV) measurements are conducted, including environmental settings and instrument configurations.

### `iv_data`

Stores the results of Current-Voltage (IV) measurements, including voltage applied and current measured.


### `matrix`

Defines matrices, which are groups of physically linked chips measured together. This is relevant for Q, R and W chips that are part of a larger grid.

### `cv_data`
 
Stores Capacitance-Voltage (CV) measurement data for each chip, capturing how capacitance varies with applied voltage.


### `eqe_session`

Records sessions date during which EQE (External Quantum Efficiency) measurements are conducted, allowing for session-based data organization.



### `eqe_conditions`
  
Defines the configuration under which External Quantum Efficiency (EQE) measurements are taken. This includes factors like temperature, instrument settings, and session information.


### `eqe_data`

Stores the results of EQE measurements, including data like wavelength, light current, dark current, and calculated EQE values.



### `carrier`
 
Represents different carriers used in EQE measurements.



### `ts_conditions`

Defines the conditions under which Test Structure (TS) measurements are conducted, including specific test steps and configurations.


### `ts_data`


Stores data from Test Structure (TS) measurements, including current, voltage readings, and calculated resistance.


### `misc`
  
A miscellaneous table for storing additional data in JSON format that doesn't fit into other predefined tables. Stores the CV and IC threshold values for different chip types.



### `client_version`

Stores the latest release version of `analyzer.exe`. All versions below it will show a warning message and possibly raise an error due to breaking changes in the database structure.



### `alembic_version`

Tracks the current version of the database schema migrations managed by Alembic, a lightweight database migration tool for SQLAlchemy.



## Glossary

To aid your understanding, here's a glossary of key terms used in this documentation:

- **ORM (Object-Relational Mapping):**  
  A programming technique for converting data between incompatible systems using object-oriented programming languages. In this context, it refers to how database tables are mapped to Python classes.

- **Wafer:**  
  A thin slice of semiconductor material, such as silicon, used in electronics for the fabrication of integrated circuits.

- **Chip:**  
  An individual semiconductor device fabricated on a wafer, containing the necessary circuitry to perform specific functions.

- **Matrix:**  
  A grid or array of chips that are physically linked and measured together.

- **IV (Current-Voltage) Measurement:**  
  A test that measures the relationship between the current flowing through a device and the voltage across it.

- **CV (Capacitance-Voltage) Measurement:**  
  A test that measures how capacitance varies with applied voltage.

- **EQE (External Quantum Efficiency) Measurement:**  
  A test that measures the efficiency with which photons are converted into electrons in a photovoltaic device.

- **TS (Test Structure):**  
  A specific configuration or layout of test chips used to evaluate device performance under various conditions.

- **Compliance Limit:**  
  The maximum allowable current or voltage that a device can handle during measurements without damage.

---

## Additional Resources

To further assist you in understanding and working with the ORM entities and the overall measurement setup, here are some valuable resources:

- **SQLAlchemy Documentation:**  
  [SQLAlchemy ORM Tutorial](https://docs.sqlalchemy.org/en/14/orm/tutorial.html)

- **Alembic Documentation:**  
  [Alembic Migrations](https://alembic.sqlalchemy.org/en/latest/)

---