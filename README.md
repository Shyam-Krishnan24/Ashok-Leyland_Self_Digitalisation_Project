# Ashok Leyland – Engine Quality Inspection & Workforce Management System

## Run Locally

Requirements: Node.js 18 or newer.

From PowerShell, run:

```powershell
cd .\ashok-leyland-engine
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The local server uses `data/engines.json` for storage when MongoDB is not available, so no database is required for a basic local run.

To stop the server, press `Ctrl+C` in the terminal. Use `npm start` as an alternative to `npm run dev`.

## 📌 Project Overview

The **Ashok Leyland Engine Quality Inspection & Workforce Management System** is a web-based application designed to digitize and streamline engine assembly-line inspection, quality verification, worker assignment, and supervisory operations.

The system replaces manual inspection and workforce-tracking processes with a centralized digital platform where operators can perform assigned test cases, submit inspection results, and automatically pass completed engines through the production sequence.

The application is designed around the actual workflow of an engine manufacturing and quality-inspection environment, with support for:

- Operator-based station assignment
- Sequential engine testing
- Queue-based test-case progression
- Master Card inspection procedures
- Supervisor overall access
- Daily worker assignment
- Temporary workforce management
- Periodic quality inspection
- Pass / Fail / Prosed inspection decisions
- Inspection history and remarks
- Responsive operation across laptops, tablets, and mobile devices

---

# 🎯 Project Objectives

The primary objectives of the system are:

1. Digitize the engine inspection process.
2. Reduce manual paperwork during engine testing.
3. Ensure every engine follows the correct inspection sequence.
4. Assign individual test stations to appropriate operators.
5. Prevent an operator from working on an engine before the previous required station is completed.
6. Provide supervisors with centralized control over the workforce and stations.
7. Support temporary/contract workers without modifying permanent worker accounts.
8. Allow supervisors to reassign workers according to daily production requirements.
9. Introduce periodic inspection checkpoints after a defined number of completed test cases.
10. Maintain inspection results, remarks, and operational status digitally.
11. Provide a scalable foundation for future backend and database integration.

---

# 🏭 System Workflow

The basic production workflow is:

```text
Engine
   ↓
Operator / Test Station
   ↓
Perform Test Case
   ↓
Pass / Fail / Prosed
   ↓
Submit Result
   ↓
Queue Management
   ↓
Next Eligible Operator
   ↓
Next Test Station
   ↓
Periodic Inspection Checkpoint
   ↓
Inspection Passed
   ↓
Continue Production