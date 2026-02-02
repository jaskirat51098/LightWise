# Database Schema Design

This document explains how data is stored and processed in the LightWise system, covering both real-time telemetry data and summarized data used for analytics and dashboards.

---

## DynamoDB (Real-Time Data)

DynamoDB is used to store live data received from streetlight devices, such as sensor readings and system events.

**Data stored includes:**
- Streetlight ID  
- Timestamp  
- Sensor values (light, motion, temperature, etc.)  
- Event type  

This table is optimized for high-frequency, time-series data.

---

## SQL Database (Summary Data)

The SQL database (PostgreSQL) is used to store processed and summarized data derived from raw telemetry.

This data includes:
- Hourly and daily aggregates  
- Strongly typed columns with indexes  
- Data optimized for dashboards, reports, and analytics  

The frontend dashboard primarily reads data from this database.

---

## Data Flow Overview

1. Streetlight devices send data via LoRaWAN.  
2. Raw telemetry is received by AWS IoT Core.  
3. AWS Lambda processes the incoming data.  
4. Raw, real-time data is stored in DynamoDB.  
5. Aggregated and summarized data is stored in the SQL database.  

---

## Data Formatting & Processing

### Ingestion & Processing

- LoRaWAN devices send **raw telemetry only**.  
- Data is received by **AWS IoT Core**.  
- **AWS Lambda** performs:
  - Validation  
  - Normalization  
  - Timestamp enrichment  

---

### DynamoDB (Raw Time-Series)

- Stores **raw, high-frequency telemetry data**  
- **Partition Key:** `streetlight_id`  
- **Sort Key:** `timestamp`  
- **Attributes:** sensor values, event type, processed_at  

---

### SQL (PostgreSQL – Summarized Data)

- Stores **hourly and daily aggregates**  
- Uses indexed, strongly typed columns  
- Optimized for reporting and dashboard queries  

---

### User / Organization Data

- User and organization metadata  
- Future billing or payment-related information  
- Stored in SQL for relational access  
