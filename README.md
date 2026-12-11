# Console Parking System (TypeScript)

A TypeScript console application for managing parking vehicle data (create, read, update, delete, and search), including fee calculation, payment, and transaction history. Built as the Final Project (UAS) of Pemrograman Dasar, Teknologi Informasi, Fakultas Vokasi, Universitas Brawijaya.

## How to Install & Run

1. Clone the repository and navigate to the project directory:
   git clone https://github.com/amandaP-93/parkir-console-ts.git
   cd parkir-console-ts
2. Install dependencies:
   npm install
3. Run the application:
   npx ts-node src/index.ts

## Documentation

- Final Report (Google Docs): https://docs.google.com/document/d/1wSHKGDEJYnNXg5Ikf69y9Pd8RuAz1SeRxB2qtiZxmwk/edit?tab=t.0
- Final report (`UAS_T1A_Kelompok-03.docx`) and proposal drafts are stored in the `docs/` folder.

## Team Members

| Name | NIM | GitHub Account |
|---|---|---|
| Amanda Patricia | 263140700111013 | @amandaP-93 |
| M. Fadhol Latiful Mutaqin | 263140700111024 | @Latif6261 |

## Task Division

| Member | Features / Code Sections | Main Pull Request |
|---|---|---|
| Amanda Patricia | Repository setup & README; BAGIAN 4 (display & lookup helper functions); BAGIAN 6: Read (all data + detail by ID), Delete (Y/N confirmation), Transaction History; Main Menu Flowchart (Chapter II); Report Cover & Screenshots; Final Code Freeze & Documentation | [PR #1](https://github.com/amandaP-93/parkir-console-ts/pull/1)<br>[PR #2](https://github.com/amandaP-93/parkir-console-ts/pull/2)<br>[PR #3](https://github.com/amandaP-93/parkir-console-ts/pull/3)<br>[PR #4](https://github.com/amandaP-93/parkir-console-ts/pull/4)<br>[PR #5](https://github.com/amandaP-93/parkir-console-ts/pull/5)<br>[PR #6](https://github.com/amandaP-93/parkir-console-ts/pull/6) |
| M. Fadhol Latiful Mutaqin | Proposal; BAGIAN 1-3 (imports, constants, data types, seed data, input & validation functions); BAGIAN 5 (duration, fee calculation, payment); BAGIAN 6: Create, Update, Search, Vehicle Exit & Payment; BAGIAN 7 (main menu loop); Computational Thinking (Chapter I) | [PR #1](https://github.com/amandaP-93/parkir-console-ts/pull/1) |

## Features

| Feature | Status |
|---|---|
| Main menu (loop until exit, invalid input handled) | Done (Progress 2) |
| Create + input validation (empty, invalid number, duplicate plate) | Done (Progress 3) |
| Read (display all data neatly & single record detail by ID) | Done (Progress 4) |
| Update (edit existing vehicle data) | Done (Progress 5) |
| Delete (remove record with Y/N confirmation) | Done (Progress 5) |
| Search & Vehicle Exit / Payment | Done (Progress 6) |
| Code Freeze, Final Report & Documentation | Done (Progress 7) |
