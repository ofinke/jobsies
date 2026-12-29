# Manifest

This is an evolving document describing current and planned architecture of the application. 

## Architecture

> This is planned architecture updates after the 0.3.0 version

Application is separated into self-sustaining modules. Mostly defined by their folders. The `jobsies` package is shipped with core modules (`jobs`, `database`, ???) and CLI interface module. While the `server` and `worker` are included through the official docker image, or has to be pulled from the source.

Each module should be as self-suficient as possible. This means, for example, that data models for that module should be in `schemas.py`, database tables in `dbtables.py`, database operations in `dbops.py`, etc. Each module should define and expose its interface. To give a more specific example, the `jobs` module defines how jobsie should look like in `BaseJobsie` class, and then how jobsie are executed in `RunnerService` class. 

Core package contains basic application modules:
- `database` to handle db connection engine and base table schema
- `jobs` to define jobsies and how they are executed
- `config` to define interface for handling various configurations