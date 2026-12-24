# Academic Assessment Manager

A static browser-local multi-subject application with separate course and batch workspaces, CA1/CA2/CA3, flexible component maxima and CO mappings, learner classification, CO gap analysis, remedial and advanced learning, evidence references, and native Word/Excel report generation.

## Getting started
- Existing PPS browser workspace (version 1) is migrated into the version 2 workspace library on the same origin. The old saved record is retained.
- Select Course Setup to create subject/batch workspaces. PPS has a verified preconfigured CA pattern; DSA, DBMS, IT Workshop and Custom presets are starting points only. Enter official CO definitions and question mappings before assessment.
- Configure student count (1–1000), consecutive roll numbers or an exact roster (one per line), and learner threshold. Each CA supports 1–40 components, with Group | Label | Max marks | CO number (0 unmapped). CA maximum = sum of component maxima. Structural changes are blocked once assessment records exist.
- In Marks Entry, use the Total import template or Component template. Do not publish student data.
- In Reports & Exports, export native DOCX/XLSX, a selected workspace JSON or all workspaces JSON. Restore old PPS or single-workspace backups as new independent workspaces, or restore a full library after confirmation. PPS ledger retains its original logical column layout when the PPS pattern is unchanged; custom subjects follow configured column order. Original office formatting/macros are not copied.
- No accounts, server database, cloud synchronization or file attachment storage. Browser-local data needs regular backups.
