# Campus CNC Workbench

[简体中文](README.zh-CN.md)

Campus CNC Workbench is a web application for a university machining center. It brings drawing review, CNC quotation, machine availability, and job tracking into one workflow for requesting instructors, workshop administrators, and machinists.

![The running quotation workbench with an uploaded sample plate](media/02-quotation.png)

## What the application does

| Stage | What the user can do |
| --- | --- |
| Prepare a job | Upload 3D models and 2D engineering drawings, group related files by part, and review material, quantity, finish, and tolerance. |
| Estimate the work | View material, setup, and machine-time estimates. The administrator reviews drawings and issues the final itemized quote. |
| Inspect geometry | Rotate and dimension a STEP model, switch to its 2D drawing, or compare design and result meshes to see extra and missing material. |
| Track production | Follow quotation, assignment, machining, completion, and inspection. An unread item jumps to the latest associated message or event. |
| Export records | Administrators export the order summary, part-level details, and activity history to an Excel workbook. |

## Running application

These screenshots come from the running Docker build using demo accounts and synthetic parts. The application interface is in Chinese. [Watch the short 3D inspection walkthrough](media/07-preview-walkthrough.webm?raw=1).

**Machining options** · The form shows the active drawing preview and recalculates the draft estimate as parameters change.

![The machining parameters dialog and draft estimate](media/03-machining-options.png)

**Geometry comparison** · The two panes show the design and result models. Colored regions mark extra or missing material and display their mesh-derived volumes.

![Design and result STEP models shown side by side](media/04-model-comparison.png)

**Administrator workbench** · The order view connects submitted parts, the selected production drawing, and the final itemized quote.

![The administrator workbench and an itemized sample order](media/05-order-desk.png)

Additional views · [Sign-in](media/01-sign-in.png) · [Instructor work order and itemized quote](media/06-teacher-work-order.png)

## Implementation

- **Frontend** · Vue 3 and Vite, with Three.js for interactive 3D inspection and Open CASCADE-based STEP parsing.
- **Backend** · FastAPI and SQLAlchemy. The Docker demo uses SQLite and local storage for uploaded drawings.
- **Delivery** · Docker packages the frontend, API, and CAD dependencies into a reproducible local build.

The machining estimate uses configured rates, stock and model geometry, setup count, and recognized or declared features. A workshop administrator reviews it before issuing the final quotation. Geometry comparison measures differences between meshes.

## Source availability

The application is closed source. This public showcase includes documentation, screenshots from an isolated demonstration, and a [small excerpt from the Excel export code](examples/report_cell_formatting.py). The full application is distributed separately to approved testers.

Application and excerpt © huozhiyizhi67. All rights reserved.
