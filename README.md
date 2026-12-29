# Yalla Mobility

### Smart Public Transportation & Real-Time Fleet Tracking

![Status](https://img.shields.io/badge/Status-Functional%20Prototype-2ea44f)
![Flutter](https://img.shields.io/badge/Flutter-Mobile%20Development-02569B)
![Firebase](https://img.shields.io/badge/Firebase-Real--Time%20Data-FFCA28)

## Overview

Yalla Mobility is a smart transportation platform designed to address uncertainty in public transportation. It connects passengers, drivers and transport operators through an integrated system, providing real-time vehicle information and centralised fleet monitoring.

## The Problem

Passengers often lack reliable information about bus locations, estimated arrival times and available capacity. Transportation operators also need a centralised view of their vehicles, drivers and routes.

## The Solution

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

## Product Screenshots

### Mobile Application Interfaces

| Role Selection | Paths and Routes | Passenger Information |
|:---:|:---:|:---:|
| <img src="screenshots/Defining%20the%20role.jpg" width="220" alt="Role selection"> | <img src="screenshots/Defining%20paths%20and%20lines.jpg" width="220" alt="Route selection"> | <img src="screenshots/Display%20full%20details%20to%20the%20user.jpg" width="220" alt="Passenger information"> |

| Driver Dashboard | Details | Evaluation |
|:---:|:---:|:---:|
| <img src="screenshots/Driver%27s%20dashboard.jpg" width="220" alt="Driver dashboard"> | <img src="screenshots/Show%20details.jpg" width="220" alt="Details"> | <img src="screenshots/Evaluation.jpg" width="220" alt="Evaluation"> |

### Administration Dashboard

![Administration dashboard overview](screenshots/dashboard_1.png)

![Administration dashboard details](screenshots/dashboard_2.png)

### Trip History

<img src="screenshots/Trip%20Logs.jpg" width="300" alt="Trip logs">

## Technology Stack

| Technology | Role |
|---|---|
| Flutter | Mobile application development |
| Firebase | Shared data and real-time synchronisation |
| GPS & Geolocation | Vehicle location tracking |
| Interactive Maps | Visualising vehicles and transport information |
| Web Dashboard | Administrative and operational interfaces |

## Engineering Focus

Yalla Mobility demonstrates practical experience in:

- Mobile application development
- Real-time data synchronisation
- Location-based services
- Systems integration
- Multi-role application design
- Operational data visualisation

## Project Status

**Functional prototype.** The current implementation demonstrates the core transportation workflow. Further testing and production-readiness improvements are planned.

This repository is a technical portfolio case study. The application source code is not publicly distributed.

## Contributors

- Hamza Alfaouri
- Mohammad Rashid

## Contact

Connect with me on [LinkedIn](https://www.linkedin.com/in/hamza-alfaouri-682895290).
