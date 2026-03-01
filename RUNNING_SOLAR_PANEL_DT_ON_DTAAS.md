# Running Solar Panel Digital Twin on DTaaS

This guide provides step-by-step instructions to run the Solar Panel Digital Twin on the DTaaS (Digital Twin as a Service) platform.

## Overview

The Solar Panel Digital Twin has been integrated into DTaaS and is located at:
- **Digital Twin**: `DTaaS/files/user1/digital_twins/solar_panel_dt/`
- **Functions**: `DTaaS/files/user1/functions/solar_panel_dt/`
- **Models**: `DTaaS/files/user1/models/solar_panel_dt/`
- **Tools**: `DTaaS/files/user1/tools/solar_panel_dt/`

## Prerequisites

### System Requirements
- 16GB RAM (minimum)
- 8 vCPUs
- 50GB Hard Disk space
- Docker Desktop / Docker CLI with compose plugin
- Node.js 18+ (for frontend development)
- Python 3.9+ (for backend)

### Account Requirements
- GitLab account at <https://gitlab.com> (for DTaaS authentication)

## Installation Steps

### Step 1: Clone DTaaS Repository (if not already done)

```bash
cd /home/tanaysheth/Desktop/solar-dt
# Repository already cloned at DTaaS/
```

### Step 2: Configure DTaaS Environment

1. Navigate to the deploy directory:
```bash
cd DTaaS/deploy/docker
```

2. Edit the `.env.local` file with your settings:
```bash
nano .env.local
```

Update the following values:
```env
DTAAS_DIR='/home/tanaysheth/Desktop/solar-dt/DTaaS'
username1='user1'
```

Replace `/home/tanaysheth/Desktop/solar-dt/DTaaS` with the actual full path to your DTaaS directory.

### Step 3: Create User Workspace (if using a different username)

If you want to use a different GitLab username, copy the user1 directory:

```bash
cd /home/tanaysheth/Desktop/solar-dt/DTaaS
cp -R files/user1 files/<your-gitlab-username>
```

And update `username1` in `.env.local` accordingly.

### Step 4: Start DTaaS Platform

```bash
cd /home/tanaysheth/Desktop/solar-dt/DTaaS/deploy/docker
docker compose -f compose.local.yml --env-file .env.local up -d
```

Wait for all containers to start (this may take a few minutes on first run).

### Step 5: Access DTaaS

1. Open your web browser and navigate to: <http://localhost>
2. Sign in using your GitLab account
3. You should see the DTaaS dashboard

## Running the Solar Panel Digital Twin

Once DTaaS is running and you've logged in:

### Step 1: Access Your Workspace

1. In the DTaaS web interface, navigate to your user workspace
2. The workspace is available at: <http://localhost/user1>
3. Open the integrated terminal (ml-workspace provides a terminal)

### Step 2: Navigate to the Digital Twin Directory

In the workspace terminal:

```bash
cd /workspace/digital_twins/solar_panel_dt
```

### Step 3: Set Execute Permissions (First Time Only)

```bash
chmod +x lifecycle/create
chmod +x lifecycle/execute
chmod +x lifecycle/clean
```

### Step 4: Create the Digital Twin Environment

```bash
./lifecycle/create
```

This will:
- Create a Python virtual environment
- Install Python dependencies (Flask, NumPy, Pandas, ML libraries)
- Install Node.js frontend dependencies (Next.js, React, Recharts)

**Note**: This step may take 5-10 minutes depending on your internet connection.

### Step 5: Execute the Digital Twin

```bash
./lifecycle/execute
```

This will:
- Start the Flask backend server on port 5000
- Start the Next.js frontend on port 3000
- Create log files in the `logs/` directory

### Step 6: Access the Digital Twin Interface

- **Frontend Dashboard**: <http://localhost:3000>
- **Backend API**: <http://localhost:5000>
- **Health Check**: <http://localhost:5000/health>

## Using the Solar Panel Digital Twin

### Dashboard Features

The digital twin provides:
- **Real-time Solar Power Predictions**: View predicted power output for MessA and MessC installations
- **Weather Simulation**: Live weather data visualization
- **Simulation Controls**: Pause/resume and adjust simulation speed
- **Power Charts**: Historical power generation charts

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/weather/current` | GET | Current weather conditions |
| `/api/weather/history?hours=24` | GET | Historical weather data |
| `/api/prediction/current?installation=MessA` | GET | Current power prediction |
| `/api/prediction/history?installation=MessA&hours=24` | GET | Historical predictions |
| `/api/prediction/compare` | GET | Compare all installations |
| `/api/simulation/control` | POST | Control simulation (pause/resume/speed) |
| `/api/dashboard/data` | GET | Complete dashboard data |
| `/health` | GET | System health check |

## Stopping the Digital Twin

### Stop the Digital Twin

```bash
cd /workspace/digital_twins/solar_panel_dt
./lifecycle/clean
```

This will:
- Stop the Flask backend server
- Stop the Next.js frontend server
- Remove the Python virtual environment
- Clean up logs and build artifacts

### Stop DTaaS Platform

```bash
cd /home/tanaysheth/Desktop/solar-dt/DTaaS/deploy/docker
docker compose -f compose.local.yml --env-file .env.local down
```

## Troubleshooting

### Common Issues

#### 1. Port Already in Use
If ports 3000 or 5000 are already in use:
```bash
# Find and kill processes using the ports
lsof -ti:3000 | xargs kill -9
lsof -ti:5000 | xargs kill -9
```

#### 2. Model Files Not Found
Ensure the model files exist in `/workspace/models/solar_panel_dt/`:
- `catboost_messA.pkl`
- `catboost_messC.pkl`
- `goa_solar_weather_hourly_final.csv`

#### 3. Permission Denied
Make sure lifecycle scripts are executable:
```bash
chmod +x lifecycle/*
```

#### 4. Python Dependencies Issues
If virtual environment has issues:
```bash
rm -rf .venv
./lifecycle/create
```

#### 5. Frontend Not Starting
Check the frontend logs:
```bash
cat logs/frontend.log
```

Ensure Node.js is installed:
```bash
node --version
npm --version
```

#### 6. Backend Not Starting
Check the backend logs:
```bash
cat logs/backend.log
```

### Viewing Logs

- Backend logs: `/workspace/digital_twins/solar_panel_dt/logs/backend.log`
- Frontend logs: `/workspace/digital_twins/solar_panel_dt/logs/frontend.log`

## Architecture

```
/workspace/
├── digital_twins/
│   └── solar_panel_dt/         # Main digital twin
│       ├── app.py              # Flask application
│       ├── run.py              # Entry point
│       ├── config.json         # Configuration
│       ├── requirements.txt    # Python dependencies
│       ├── lifecycle/          # Lifecycle scripts
│       │   ├── create          # Setup environment
│       │   ├── execute         # Start services
│       │   └── clean           # Cleanup
│       └── static/             # Static assets
├── functions/
│   └── solar_panel_dt/         # Python modules
│       ├── weather_handler.py  # Weather simulation
│       ├── model_handler.py    # ML model management
│       ├── routes.py           # API endpoints
│       └── setup.py            # Dependency setup
├── models/
│   └── solar_panel_dt/         # ML models & data
│       ├── catboost_messA.pkl  # Trained model (4.1MB)
│       ├── catboost_messC.pkl  # Trained model (4.0MB)
│       └── goa_solar_weather_hourly_final.csv  # Weather data
└── tools/
    └── solar_panel_dt/
        ├── frontend/           # Next.js React frontend
        └── chart_generator.py  # Visualization utilities
```

## Quick Reference Commands

| Action | Command |
|--------|---------|
| Start DTaaS | `cd DTaaS/deploy/docker && docker compose -f compose.local.yml --env-file .env.local up -d` |
| Stop DTaaS | `cd DTaaS/deploy/docker && docker compose -f compose.local.yml --env-file .env.local down` |
| Create DT Environment | `cd /workspace/digital_twins/solar_panel_dt && ./lifecycle/create` |
| Run Digital Twin | `./lifecycle/execute` |
| Stop Digital Twin | `./lifecycle/clean` |
| View Backend Logs | `cat logs/backend.log` |
| View Frontend Logs | `cat logs/frontend.log` |

## Additional Resources

- [DTaaS Documentation](https://into-cps-association.github.io/DTaaS/)
- [DTaaS GitHub Repository](https://github.com/INTO-CPS-Association/DTaaS)
- [Solar Panel Digital Twin README](DTaaS/files/user1/digital_twins/solar_panel_dt/README.md)
