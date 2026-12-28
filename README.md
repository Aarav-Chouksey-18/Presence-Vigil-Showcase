# Presence Vigil

**Embedded systems · Local-first event processing · Raspberry Pi**

Presence Vigil is a distributed, local-first prototype that aggregates wireless device observations from embedded receivers and visualizes their recency and receiver health in a browser dashboard. The project explores lightweight event processing, system integration and responsible interpretation of device observations.

![Presence Vigil dashboard with illustrative device records](assets/dashboard.png)

## Architecture

![Receiver and aggregator architecture](assets/architecture.png)

Two receivers contribute observations to a local Raspberry Pi aggregator. A browser interface presents the latest observations and receiver status. The design separates device recency from receiver liveness.

## Event-processing examples

![Observation deduplication](assets/deduplication.png)

A controlled replay of five fictional messages demonstrates the distinction between raw incoming reports, unique device records and receiver/device pairs.

![Observation expiry windows](assets/expiry-windows.png)

A controlled-clock fixture illustrates independently expiring receiver health and device-recentness windows.

## Project scope

- ESP8266 and Raspberry Pi embedded-system integration
- MQTT-based event flow and Python aggregation
- Dashboard presentation and receiver-state handling
- Offline synthetic tests for deduplication and timeout behavior

All demonstration records are fictional. A radio observation is evidence of a device signal, rather than a conclusion about any individual.

This public repository contains project documentation and illustrative figures. The original implementation and operational data are retained privately.
