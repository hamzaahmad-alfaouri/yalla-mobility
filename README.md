# Yalla Mobility

### Smart Public Transportation & Real-Time Fleet Tracking

![Status](https://img.shields.io/badge/Status-Functional%20Prototype-2ea44f)
![Flutter](https://img.shields.io/badge/Flutter-Mobile%20Development-02569B)
![Firebase](https://img.shields.io/badge/Firebase-Real--Time%20Data-FFCA28)

## Overview

Yalla Mobility is a smart transportation platform built to address uncertainty in public transportation. It connects passengers, drivers and transportation operators through a unified, real-time system, enabling informed travel decisions and centralised fleet monitoring.

## The Problem

Passengers often lack reliable information about bus locations, arrival times and available capacity. Transportation operators also need a centralised view of their vehicles, drivers and routes.

## The Solution

Yalla Mobility brings these capabilities together through three interconnected interfaces:

| Component | Purpose |
|---|---|
| Passenger Application | Track nearby buses and plan journeys |
| Driver Application | Share live GPS location and occupancy |
| Administration Dashboard | Manage vehicles, drivers, routes and operational reports |

## System Architecture

```mermaid
flowchart LR
    D[Driver Application] -->|Location and occupancy updates| F[(Firebase)]
    F -->|Real-time data| P[Passenger Application]
    F -->|Fleet and operational data| A[Administration Dashboard]
```

## Core Features

### Passenger Application
- Real-time bus locations on an interactive map
- Live passenger occupancy information
- Estimated arrival times
- Proximity notifications for approaching buses

### Driver Application
- Continuous GPS location sharing
- Passenger occupancy updates
- Route-related operational information

### Administration Dashboard
- Bus, driver and route management
- Real-time fleet visualisation
- Operational reports and statistics

## Technology Stack

| Technology | Role |
|---|---|
| Flutter | Mobile application development |
| Firebase | Shared data and real-time synchronisation |
| GPS & Geolocation | Location tracking |
| Interactive Maps | Visualising vehicles and transport information |
| Web Dashboard | Administrative and operational interfaces |

## Engineering Focus

This project demonstrates practical experience in mobile development, real-time systems, location-based services, system integration and the design of multiple user interfaces around a shared data model.

## Project Status

Functional prototype. The current implementation demonstrates the core transportation workflow. Further testing and production-readiness improvements are planned.

This repository documents the project for portfolio purposes. The application source code is not publicly distributed.

## Contributors

- Hamza Alfaouri
- Mohammad Rashid

## Contact

For questions or collaboration, connect with me on [LinkedIn](https://www.linkedin.com/in/hamza-alfaouri-682895290).
