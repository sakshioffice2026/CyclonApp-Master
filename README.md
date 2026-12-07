# CyclonApp

A multi-tenant web application for **designing and evaluating cyclone separators**. Engineers define a project, pick a cyclone family, enter process conditions, and get calculated dimensions, efficiency and pressure drop, ML-assisted velocity/pressure field predictions, CAD drawings (STEP / DXF / PDF) and exportable reports.

- **Stack:** ASP.NET Core 8 MVC (Razor), EF Core 8 + MySQL (Pomelo), cookie authentication
- **Python side-services:** FastAPI prediction service, FreeCAD headless CAD generator, ONNX models
- **Branch:** `master`

---

## Features

| Area | What it does |
|---|---|
| **Projects** | Create, edit, change status and delete projects (role-restricted). |
| **Design** | Create a cyclone design from a cyclone type plus process inputs (flow rate in CFM, inlet line size, particle density, effective turns, etc.). Runs the deterministic calculation engine and stores each result as a **revision**. |
| **Revisions & compare** | Every calculation is saved as a design revision, so revisions can be listed and compared. |
| **Field prediction** | Starts an asynchronous velocity/pressure field job on the Python service and polls for status. An ONNX preview runs in-process in .NET. |
| **Engineering insight** | Generates an insight PDF for a design. |
| **CAD** | Generates STEP, DXF and PDF drawings through FreeCAD, with a history of generated files. |
| **Export** | PDF and Excel export with an export history log. |
| **Dashboard / Engineer views** | Dashboard, plus engineer pages for projects, tasks and profile. |
| **Administration** | User and tenant management. |

### Cyclone types

Configured in `appsettings.json` under `CyclonePredictionService:OnnxModelPathsByType`:
`LAPPLE`, `STAIRMAND`, `STAIRMAND_GP`, `SWIFT_HE`.

### Roles

`SuperAdmin`, `ClientAdmin`, `Engineer`, `Viewer`. Data is scoped per **tenant**.

---

## Repository layout

```
CyclonApp.sln
├── Web/                       ASP.NET Core MVC app (controllers, Razor views, wwwroot, ONNX models)
│   ├── Controllers/           Account, Admin, Cad, Dashboard, Design, Engineer, Export, Home, Project
│   ├── Models/                *.onnx model files copied to the output directory
│   └── Views/Shared/Program.cs   Application startup (see "Known notes")
├── CyclonApp.Business/
│   └── CyclonePredictionService/   Python + .NET prediction code
│       ├── app.py                  FastAPI service (/predict_field/*)
│       ├── cad_generator.py        FreeCAD headless drawing generator
│       ├── field_*.py              Field-solving model, physics, training, rendering
│       ├── train_*.py / export_onnx.py   Training and ONNX export scripts
│       └── *.onnx                  Trained models
├── CyclonApp.Database/        EF Core DbContext, entities, seed data
├── CyclonApp.Model/           Models, DTOs, view models
├── CyclonApp.Repositories/    Repository contracts and implementations
├── CyclonApp.Utilities/       Helpers (encryption)
└── Cyclon.Database/           Additional model project
```

Layering: **Web → Repositories → Business → Database / Model**.

---

## Prerequisites

- .NET 8 SDK
- MySQL 8
- Python 3.10+ (prediction service)
- FreeCAD (only for CAD generation; runs via `freecadcmd`)

---

## Setup

### 1. Database

Create an empty MySQL database (default name `cyclon_appdb`) and set the connection string in `Web/appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=cyclon_appdb;User=<user>;Password=<password>;"
}
```

On startup the app calls `EnsureCreatedAsync()` and then `SeedData.InitializeAsync()`, which creates the tables and seeds a default tenant plus a Super Admin account.

> Use **user-secrets** or environment variables for credentials instead of committing them.

### 2. Prediction service (Python)

```bash
cd CyclonApp.Business/CyclonePredictionService
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

The .NET app reads its address from `CyclonePredictionService:BaseUrl` (default `http://localhost:8000`).

### 3. ONNX models

The app loads per-type models from `Web/Models/`. Paths are set in `CyclonePredictionService:OnnxModelPathsByType`; `OnnxModelPath` (`cyclone_model.onnx`) is the fallback.

### 4. CAD generation (optional)

`cad_generator.py` must run under **FreeCAD's own Python** (`freecadcmd`), not a regular interpreter. Input is passed through the environment variables `CAD_DIMS_JSON` and `CAD_OUTPUT_DIR`.

### 5. Run

```bash
cd Web
dotnet run
```

Open the printed URL and sign in at `/Account/Login`.

---

## Configuration reference

| Key | Purpose |
|---|---|
| `ConnectionStrings:DefaultConnection` | MySQL connection |
| `CyclonePredictionService:BaseUrl` | Python FastAPI service URL (also used for CAD calls) |
| `CyclonePredictionService:OnnxModelPath` | Fallback ONNX model file |
| `CyclonePredictionService:OnnxModelPathsByType` | Map of cyclone type to ONNX file |

---

## Security notes

- The seed code creates a **default Super Admin** with a known password. Change it immediately in any non-local environment, or remove it from the seed.
- The committed `appsettings.json` contains a placeholder `root` MySQL login. Replace it with a dedicated low-privilege user and keep secrets out of source control.
- Cookie sessions last 8 hours; admin and write actions are restricted with `[Authorize(Roles = ...)]`.

---

## Known notes

- **Startup file location:** `Program.cs` lives at `Web/Views/Shared/Program.cs`, which is unusual. Confirm how `Web.csproj` picks it up before moving it.
- **`EnsureCreated` vs migrations:** the code comments say to switch to `Database.Migrate()` once the schema needs to evolve. There is no `Migrations` folder yet.
- **Stale docs:** `CyclonApp.Business/CyclonePredictionService/README.md` describes an older scalar `/predict` service. `app.py` says that endpoint is retired and that only `/predict_field/*` is served, so treat this README as the current reference.
- **Single-worker job store:** the field-prediction job store is an in-process dictionary, so run uvicorn with one worker. Jobs are lost on restart, and concurrent jobs are capped (excess requests get HTTP 429).
