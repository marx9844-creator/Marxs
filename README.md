# VR Paramedic Simulation

## Overview

**VR-Paramedic-Sim** is an immersive virtual reality training simulation where players assume the role of a paramedic and manage patient conditions in real-time using VR devices. Players must perform interventions and administer medicine while observing dynamic changes in patient vital signs and conditions.

## Features

### Core Gameplay
- **Patient Vital Signs Monitoring** — Real-time tracking of heart rate, blood pressure, oxygen saturation, respiration rate
- **Interactive Interventions** — CPR, airway management, wound treatment, and emergency procedures
- **Medicine Administration** — Realistic drug effects with time-based outcomes
- **Dynamic Patient Response** — Patient condition changes based on player actions
- **VR Interaction** — Intuitive hand-tracking and gesture-based controls
- **Educational Feedback** — Learn correct paramedic procedures with guided instructions

## Tech Stack

- **Engine**: Unity (2022 LTS or later)
- **VR Platform**: OpenXR (supports Meta Quest, HTC Vive, Valve Index, etc.)
- **Language**: C#
- **XR Packages**: XR Interaction Toolkit, XR Plugin Management

## Project Structure

```
VR-Paramedic-Sim/
├── Assets/
│   ├── Scripts/
│   │   ├── Patient/
│   │   ├── VitalSigns/
│   │   ├── Interventions/
│   │   ├── UI/
│   │   └── Manager/
│   ├── Scenes/
│   ├── Models/
│   ├── Prefabs/
│   └── Resources/
├── Docs/
├── ProjectSettings/
└── README.md
```

## Development Roadmap

### Phase 1: Foundation (Weeks 1-2)
- [ ] Set up Unity project with XR packages
- [ ] Create patient data model and vital signs system
- [ ] Implement basic UI for vital signs display
- [ ] Create placeholder patient model

### Phase 2: Core Mechanics (Weeks 3-4)
- [ ] Implement intervention system (CPR, procedures)
- [ ] Add medicine administration system
- [ ] Create patient response algorithm
- [ ] Build interaction feedback system

### Phase 3: VR Integration (Weeks 5-6)
- [ ] Set up VR hand controls and grabbing
- [ ] Create 3D patient model with rigging
- [ ] Implement gesture-based interventions
- [ ] Add haptic feedback

### Phase 4: Polish & Deployment (Weeks 7-8)
- [ ] Optimize performance
- [ ] Add visual/audio effects
- [ ] Create training scenarios
- [ ] Test on multiple VR devices

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/marx9844-creator/Marxs.git
   cd Marxs
   ```

2. **Open in Unity**
   - Unity 2022 LTS or later
   - Create new project or open existing

3. **Install XR Packages**
   - Window > TextMesh Pro > Import TMP Essential Resources
   - Window > XR Plugin Management
   - Install OpenXR Plugin
   - Install XR Interaction Toolkit

4. **Start Development**
   - Begin with Phase 1 tasks
   - Check `/Docs` for detailed architecture

## Contributing

Contributions are welcome! Please:
1. Create a feature branch
2. Commit changes with clear messages
3. Submit a pull request

## License

MIT License - See LICENSE file for details

## Contact

**Project Lead**: [marx9844-creator](https://github.com/marx9844-creator)

---

**Last Updated**: 2026-05-09
