# GPS Tracking with IMSI Capture

A comprehensive GPS tracking system with IMSI (International Mobile Subscriber Identity) capture capabilities for location-based tracking and monitoring.

## Features

- **GPS Tracking**: Real-time GPS location tracking with high accuracy
- **IMSI Capture**: Cellular network information capture for enhanced location intelligence
- **Data Logging**: Persistent storage of tracking data
- **Analytics**: Location history and movement analysis
- **API Integration**: RESTful APIs for data access and queries

## Project Structure

```
GPS-Tracking/
├── docs/                 # Documentation files
├── src/                  # Source code
│   ├── gps/             # GPS tracking modules
│   ├── imsi/            # IMSI capture modules
│   ├── api/             # API endpoints
│   └── database/        # Database models and utilities
├── tests/               # Test suites
├── config/              # Configuration files
├── requirements.txt     # Python dependencies
└── README.md            # This file
```

## Getting Started

### Prerequisites

- Python 3.8+
- GPS hardware/module
- Mobile network access (for IMSI capture)

### Installation

```bash
# Clone the repository
git clone https://github.com/lprithviraj27-rgb/GPS-Tracking.git
cd GPS-Tracking

# Install dependencies
pip install -r requirements.txt

# Configure settings
cp config/config.example.json config/config.json
# Edit config.json with your settings
```

### Usage

```python
from src.gps import GPSTracker
from src.imsi import IMSICapture

tracker = GPSTracker()
imsi_handler = IMSICapture()

# Start tracking
tracker.start()
imsi_handler.start()
```

## Documentation

- [GPS Module](docs/GPS.md) - GPS tracking implementation
- [IMSI Module](docs/IMSI.md) - IMSI capture implementation
- [API Documentation](docs/API.md) - REST API endpoints
- [Configuration](docs/CONFIGURATION.md) - Setup and configuration guide

## License

MIT License - see LICENSE file for details

## Contributing

Contributions are welcome! Please see CONTRIBUTING.md for guidelines.
