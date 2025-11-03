# TrackR Work Queue

**Last Updated:** 2025-11-03  
**Current Phase:** Phase 0 - Foundation  
**Active Agents:** 0

---

## How to Use This Queue

1. **Find available tasks:** Look for tasks marked with ⬜ (available)
2. **Check dependencies:** Ensure all prerequisite tasks are ✅ (complete)
3. **Check skills:** Match your expertise to the task requirements
4. **Lock the task:** Follow lock protocol in TASK_LOCKS.md before starting
5. **Update this file:** Change ⬜ to 🔒 when you lock a task
6. **Mark complete:** Change 🔒 to ✅ when finished

---

## Legend

- ⬜ **Available** - No dependencies blocking, not locked
- 🔒 **Locked** - Agent currently working on this
- ✅ **Complete** - Task finished and verified
- ❌ **Blocked** - Dependencies not met yet
- ⚠️ **Issues** - Task has problems, see docs/issues/

---

## Priority 1: Phase 0 - Foundation (Week 1)

**ALL TASKS CAN START IMMEDIATELY - NO DEPENDENCIES**

### 🔒 FOUND-001: Project Structure Setup
- **Duration:** 2 hours
- **Skills:** General development, file organization
- **Dependencies:** None
- **Parallel:** All Phase 0 tasks
- **Priority:** High (blocks many other tasks)
- **Description:** Create complete directory structure, initialize dependency files
- **Assigned to:** Agent-Foundation

### ⬜ FOUND-002: Docker Development Environment
- **Duration:** 3 hours
- **Skills:** Docker, Docker Compose, DevOps, nginx
- **Dependencies:** None
- **Parallel:** All Phase 0 tasks
- **Priority:** High (required for development)
- **Description:** Create docker-compose, Dockerfiles, nginx reverse proxy
- **Assigned to:** _None_

### ⬜ FOUND-003: Database Schema Design
- **Duration:** 4 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** PostgreSQL, PostGIS, TimescaleDB, database design
- **Dependencies:** None
- **Parallel:** All Phase 0 tasks
- **Priority:** High (defines data model)
- **Description:** Design complete schema with geospatial and time-series support
- **Assigned to:** _None_
- **Subtasks:**
  - ⬜ FOUND-003.1: Users and RBAC schema (1h)
  - ⬜ FOUND-003.2: Camera configuration schema (1h)
  - ⬜ FOUND-003.3: Detection and tracking schema (1.5h)
  - ⬜ FOUND-003.4: Alerts and zones schema (0.5h)

### ⬜ FOUND-004: API Contract Definition
- **Duration:** 3 hours
- **Skills:** API design, OpenAPI/Swagger, REST
- **Dependencies:** None
- **Parallel:** All Phase 0 tasks
- **Priority:** High (defines interface contracts)
- **Description:** Create OpenAPI 3.0 spec for all endpoints, WebSocket events
- **Assigned to:** _None_

### ⬜ FOUND-005: Research - P2VP Techniques Analysis
- **Duration:** 4 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Code analysis, computer vision, 3D geometry, math
- **Dependencies:** None
- **Parallel:** All Phase 0 tasks
- **Priority:** Medium (informs later implementation)
- **Description:** Analyze P2VP codebase for reusable algorithms and techniques
- **Assigned to:** _None_
- **Subtasks:**
  - ⬜ FOUND-005.1: Ray-casting and voxel techniques (1.5h)
  - ⬜ FOUND-005.2: Multi-view triangulation mathematics (1h)
  - ⬜ FOUND-005.3: Coordinate transformations and GPS (1h)
  - ⬜ FOUND-005.4: Performance optimization techniques (0.5h)

---

## Priority 2: Phase 1 Group A - Core Infrastructure (Week 2)

**⚠️ BLOCKED - Wait for Phase 0 to complete**

### ❌ CORE-001: Go Backend Scaffolding + Middleware
- **Duration:** 4 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Go, Gin framework, HTTP servers, middleware
- **Dependencies:** ✅ FOUND-001, ✅ FOUND-002, ✅ FOUND-004
- **Parallel:** CORE-002, CORE-003, CORE-004
- **Priority:** Critical (foundation for all backend work)
- **Description:** Setup Go server with Gin, middleware chain, config, DB connection
- **Assigned to:** _Blocked_
- **Subtasks:**
  - ❌ CORE-001.1: Main server setup with Gin (1h)
  - ❌ CORE-001.2: Middleware chain (1h)
  - ❌ CORE-001.3: Database connection pool (1h)
  - ❌ CORE-001.4: Configuration management (1h)

### ❌ CORE-002: PostgreSQL + PostGIS + TimescaleDB Setup
- **Duration:** 3 hours
- **Skills:** PostgreSQL, PostGIS, TimescaleDB, migrations
- **Dependencies:** ✅ FOUND-002, ✅ FOUND-003
- **Parallel:** CORE-001, CORE-003, CORE-004
- **Priority:** Critical (database required for everything)
- **Description:** Configure database stack, create migrations, enable extensions
- **Assigned to:** _Blocked_

### ❌ CORE-003: React Frontend Scaffolding + Routing
- **Duration:** 3 hours
- **Skills:** React, TypeScript, Vite, React Router
- **Dependencies:** ✅ FOUND-001, ✅ FOUND-002
- **Parallel:** CORE-001, CORE-002, CORE-004
- **Priority:** Critical (foundation for all frontend work)
- **Description:** Setup React app with Vite, routing, layout components
- **Assigned to:** _Blocked_

### ❌ CORE-004: Authentication Service (JWT + RBAC)
- **Duration:** 5 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** JWT, authentication, bcrypt, RBAC, React
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** CORE-003
- **Priority:** Critical (security foundation)
- **Description:** Implement complete auth system (backend + frontend)
- **Assigned to:** _Blocked_
- **Subtasks:**
  - ❌ CORE-004.1: JWT token generation/validation (1.5h)
  - ❌ CORE-004.2: Password hashing (0.5h)
  - ❌ CORE-004.3: Login/refresh endpoints (1h)
  - ❌ CORE-004.4: RBAC middleware (1h)
  - ❌ CORE-004.5: Frontend login flow (1h)

---

## Priority 3: Phase 1 Group B - Infrastructure Extensions (Week 2-3)

**⚠️ BLOCKED - Wait for Phase 1 Group A to complete**

### ❌ CORE-005: Database Migration System
- **Duration:** 2 hours
- **Skills:** Go, SQL, migrations
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** CORE-006, CORE-007, CORE-008
- **Description:** Implement migration runner and version control

### ❌ CORE-006: WebSocket Server
- **Duration:** 3 hours
- **Skills:** Go, WebSocket, gorilla/websocket
- **Dependencies:** ✅ CORE-001, ✅ CORE-004
- **Parallel:** CORE-005, CORE-007, CORE-008
- **Description:** Real-time communication server for live updates

### ❌ CORE-007: Frontend State Management
- **Duration:** 2 hours
- **Skills:** React, Zustand (or Redux)
- **Dependencies:** ✅ CORE-003
- **Parallel:** CORE-005, CORE-006, CORE-008
- **Description:** Setup global state management

### ❌ CORE-008: API Client Library Generation
- **Duration:** 2 hours
- **Skills:** OpenAPI, TypeScript, code generation
- **Dependencies:** ✅ FOUND-004, ✅ CORE-003
- **Parallel:** CORE-005, CORE-006, CORE-007
- **Description:** Auto-generate TypeScript API client from OpenAPI spec

---

## Priority 4: Phase 2 Group C - Camera & Streaming Foundation (Week 3)

**⚠️ BLOCKED - Wait for CORE-001, CORE-002**

### ❌ STREAM-001: RTSP Stream Manager
- **Duration:** 6 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Go, RTSP, video streaming, ffmpeg
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** STREAM-002, STREAM-003, STREAM-004
- **Description:** Multi-stream RTSP ingestion with Go

### ❌ STREAM-002: Frame Buffer and Synchronization
- **Duration:** 4 hours
- **Skills:** Go, concurrency, time synchronization
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** STREAM-001, STREAM-003, STREAM-004
- **Description:** Buffer frames from multiple cameras, sync by timestamp

### ❌ STREAM-003: Camera Configuration API
- **Duration:** 3 hours
- **Skills:** Go, REST API, validation
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** STREAM-001, STREAM-002, STREAM-004
- **Description:** CRUD endpoints for camera management

### ❌ STREAM-004: Camera Health Monitoring
- **Duration:** 2 hours
- **Skills:** Go, health checks, monitoring
- **Dependencies:** ✅ CORE-001, ✅ CORE-002
- **Parallel:** STREAM-001, STREAM-002, STREAM-003
- **Description:** Monitor stream health, detect failures

---

## Priority 5: Phase 2 Group D - Camera UI & Tools (Week 3-4)

**⚠️ BLOCKED - Wait for Phase 2 Group C**

### ❌ STREAM-005: Multi-Camera Timestamp Sync
- **Duration:** 3 hours
- **Skills:** Go, NTP/PTP, algorithms
- **Dependencies:** ✅ STREAM-001, ✅ STREAM-002
- **Parallel:** STREAM-006, STREAM-007, STREAM-008
- **Description:** Precise frame synchronization across cameras

### ❌ STREAM-006: Frame Pre-processing Pipeline
- **Duration:** 3 hours
- **Skills:** Go, image processing
- **Dependencies:** ✅ STREAM-001, ✅ STREAM-002
- **Parallel:** STREAM-005, STREAM-007, STREAM-008
- **Description:** Resize, normalize frames for ML service

### ❌ STREAM-007: Camera Calibration Tools
- **Duration:** 4 hours
- **Skills:** Go, GPS parsing, coordinate systems
- **Dependencies:** ✅ STREAM-003
- **Parallel:** STREAM-005, STREAM-006, STREAM-008
- **Description:** Manual GPS/angle input, coordinate format parsing

### ❌ STREAM-008: Camera Management UI
- **Duration:** 4 hours
- **Skills:** React, TypeScript, forms, maps
- **Dependencies:** ✅ CORE-003, ✅ STREAM-003
- **Parallel:** STREAM-005, STREAM-006, STREAM-007
- **Description:** Frontend for camera CRUD, calibration input

---

## Priority 6: Phase 3 - Object Detection (Week 4-6)

**⚠️ BLOCKED - Wait for STREAM-001, STREAM-002**

### ❌ DETECT-001: YOLOv9 Python Service Setup
- **Duration:** 6 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Python, YOLOv9, FastAPI, gRPC, Docker
- **Dependencies:** ✅ STREAM-001, ✅ STREAM-002
- **Priority:** Critical (MUST complete before other DETECT tasks)
- **Description:** Setup ML service with YOLOv9, gRPC interface

### ❌ DETECT-002: Go↔Python gRPC Interface
- **Duration:** 3 hours
- **Skills:** Go, Python, gRPC, Protocol Buffers
- **Dependencies:** ✅ DETECT-001
- **Parallel:** DETECT-003, DETECT-004
- **Description:** Define and implement gRPC contract

### ❌ DETECT-003: Detection Request Queue
- **Duration:** 3 hours
- **Skills:** Go, queue systems, Redis
- **Dependencies:** ✅ DETECT-002
- **Parallel:** DETECT-004
- **Description:** Queue frames for detection, handle backpressure

### ❌ DETECT-004: GPU/CPU Fallback Logic
- **Duration:** 2 hours
- **Skills:** Python, CUDA detection, fallback patterns
- **Dependencies:** ✅ DETECT-001
- **Parallel:** DETECT-003
- **Description:** Auto-detect GPU, fallback to CPU if unavailable

### ❌ DETECT-005: Detection Result Normalization
- **Duration:** 2 hours
- **Skills:** Go, data transformation
- **Dependencies:** ✅ DETECT-002
- **Parallel:** DETECT-006, DETECT-007, DETECT-008
- **Description:** Convert YOLO output to standard format

### ❌ DETECT-006: Multi-Camera Object Matching
- **Duration:** 5 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Go, computer vision, algorithms
- **Dependencies:** ✅ DETECT-005
- **Parallel:** DETECT-007, DETECT-008
- **Description:** Match same object across multiple camera views

### ❌ DETECT-007: Confidence Filtering
- **Duration:** 1 hour
- **Skills:** Go, filtering logic
- **Dependencies:** ✅ DETECT-005
- **Parallel:** DETECT-006, DETECT-008
- **Description:** Filter detections by confidence threshold

### ❌ DETECT-008: Detection API Endpoints
- **Duration:** 2 hours
- **Skills:** Go, REST API
- **Dependencies:** ✅ DETECT-005
- **Parallel:** DETECT-006, DETECT-007
- **Description:** Endpoints to query detections

---

## Priority 7: Phase 4 - Geospatial & Tracking (Week 6-8)

**⚠️ BLOCKED - Wait for DETECT-005, DETECT-006**

### ❌ GEO-001: GPS Coordinate Transformation Library
- **Duration:** 3 hours
- **Skills:** Go, geospatial math, coordinate systems
- **Dependencies:** ✅ FOUND-005 (for reference)
- **Parallel:** GEO-002, GEO-003, GEO-004
- **Description:** WGS84, UTM, MGRS conversions

### ❌ GEO-002: Multi-View Triangulation Engine
- **Duration:** 6 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Go, 3D geometry, linear algebra
- **Dependencies:** ✅ FOUND-005, ✅ DETECT-006
- **Parallel:** GEO-001, GEO-003, GEO-004
- **Description:** Calculate 3D position from multiple 2D detections

### ❌ GEO-003: IMU Data Integration
- **Duration:** 4 hours
- **Skills:** Go, hardware integration, serial/I2C
- **Dependencies:** None (optional feature)
- **Parallel:** GEO-001, GEO-002, GEO-004
- **Description:** Read IMU data for automatic camera orientation

### ❌ GEO-004: Coordinate Format Parser
- **Duration:** 2 hours
- **Skills:** Go, parsing, regex
- **Dependencies:** ✅ GEO-001
- **Parallel:** GEO-002, GEO-003
- **Description:** Parse multiple GPS coordinate formats

### ❌ TRACK-001: Object Tracking Algorithm
- **Duration:** 6 hours (**MUST BREAK INTO SUBTASKS**)
- **Skills:** Go, Kalman filter, tracking algorithms
- **Dependencies:** ✅ DETECT-006, ✅ GEO-002
- **Priority:** Critical
- **Description:** Implement Kalman filter based tracking

### ❌ TRACK-002: Track Lifecycle Management
- **Duration:** 4 hours
- **Skills:** Go, state machines
- **Dependencies:** ✅ TRACK-001
- **Parallel:** TRACK-003, TRACK-004, TRACK-005
- **Description:** Create, update, stop, dwell, resume logic

### ❌ TRACK-003: Velocity and Heading Calculation
- **Duration:** 2 hours
- **Skills:** Go, vector math
- **Dependencies:** ✅ TRACK-001
- **Parallel:** TRACK-002, TRACK-004, TRACK-005
- **Description:** Calculate speed, heading from position history

### ❌ TRACK-004: Track History Storage
- **Duration:** 3 hours
- **Skills:** Go, PostgreSQL, TimescaleDB
- **Dependencies:** ✅ TRACK-001
- **Parallel:** TRACK-002, TRACK-003, TRACK-005
- **Description:** Efficient storage in TimescaleDB

### ❌ TRACK-005: Track ID Persistence Logic
- **Duration:** 2 hours
- **Skills:** Go, algorithms
- **Dependencies:** ✅ TRACK-001, ✅ TRACK-002
- **Parallel:** TRACK-003, TRACK-004
- **Description:** Maintain same ID across dwell/resume

---

## Lower Priority Phases (Summary)

### Phase 5: Dashboard & Visualization (Week 7-10)
- DASH-001 through DASH-012
- **Blocked until:** CORE-003, TRACK-001 complete

### Phase 6: Alert System (Week 9-11)
- ALERT-001 through ALERT-007
- **Blocked until:** TRACK-001, DASH-005, DASH-006 complete

### Phase 7: Replay & History (Week 10-12)
- REPLAY-001 through REPLAY-007
- **Blocked until:** TRACK-004 complete

### Phase 8: Configuration & Admin (Week 11-13)
- ADMIN-001 through ADMIN-008
- **Blocked until:** CORE-004 complete

### Phase 9: Documentation & Deployment (Week 12-14)
- DOC-001 through DOC-004
- DEPLOY-001 through DEPLOY-004
- **Blocked until:** Most features complete

### Phase 10: Testing & Optimization (Week 13-15)
- TEST-001 through TEST-004
- OPT-001 through OPT-004
- **Continuous, final comprehensive testing**

---

## Quick Reference: Available Tasks Right Now

**Currently available for immediate start (Phase 0):**
1. ⬜ FOUND-001 - Project Structure (2h, easy)
2. ⬜ FOUND-002 - Docker Setup (3h, DevOps)
3. ⬜ FOUND-003 - Database Schema (4h, DB expert, has subtasks)
4. ⬜ FOUND-004 - API Contract (3h, API design)
5. ⬜ FOUND-005 - P2VP Research (4h, analysis, has subtasks)

**All 5 tasks can run in parallel - start working!**

---

## Agent Skill Matching

### Backend Developers (Go)
**Phase 0:** None  
**Phase 1:** CORE-001, CORE-005, CORE-006  
**Phase 2:** STREAM-001 through STREAM-007  
**Phase 3:** DETECT-002, DETECT-003, DETECT-005, DETECT-006, DETECT-007, DETECT-008  
**Phase 4:** GEO-001, GEO-002, GEO-004, TRACK-001 through TRACK-005

### Frontend Developers (React/TypeScript)
**Phase 0:** None  
**Phase 1:** CORE-003, CORE-007, CORE-008  
**Phase 2:** STREAM-008  
**Phase 5:** DASH-001 through DASH-012  
**Phase 8:** ADMIN-001, ADMIN-003, ADMIN-004

### ML Engineers (Python)
**Phase 3:** DETECT-001, DETECT-004

### DevOps Engineers
**Phase 0:** FOUND-002  
**Phase 9:** DEPLOY-001 through DEPLOY-004

### Database Engineers
**Phase 0:** FOUND-003  
**Phase 1:** CORE-002, CORE-005

### Full-Stack / Generalists
**Phase 0:** FOUND-001, FOUND-004, FOUND-005  
**Phase 1:** CORE-004  
**Phase 8:** ADMIN-002, ADMIN-005, ADMIN-006, ADMIN-007, ADMIN-008

---

## Notes

- This queue is manually updated - agents should update status when locking/completing
- Use TASK_LOCKS.md for formal lock management
- Check `docs/progress/` for detailed progress on active tasks
- Phase 0 is critical - the faster it completes, the faster we can parallelize
- Subtasks for large tasks will be defined when agent starts work

**Last reviewed:** 2025-11-03

