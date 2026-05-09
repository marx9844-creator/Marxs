# Development Guide - VR Paramedic Simulation

## Environment Setup

### Requirements
- **Unity**: 2022 LTS or later
- **XR Plugin Management**: Latest version
- **OpenXR Plugin**: Latest version
- **XR Interaction Toolkit**: v2.0 or later
- **C# 9.0+**: For language features

### Installation Steps

1. **Create Unity Project**
   ```bash
   # Use Unity Hub to create new project
   # Select 3D URP (Universal Render Pipeline) template
   ```

2. **Install XR Packages**
   ```
   Window > XR Plugin Management > Install XR Plugin Management
   Window > TextMesh Pro > Import TMP Essential Resources
   Package Manager > Add package from git URL:
   - com.unity.xr.openxr@latest
   - com.unity.xr.interaction.toolkit@2.2.0
   ```

3. **Configure OpenXR**
   ```
   Edit > Project Settings > XR Plugin Management
   Enable OpenXR under both PC and Android
   Add interaction profiles for your target devices
   ```

## Code Structure

### Folder Organization

```
Assets/Scripts/
├── Patient/
│   ├── PatientManager.cs
│   ├── PatientState.cs
│   └── PatientAnimator.cs
├── VitalSigns/
│   ├── VitalsMonitor.cs
│   ├── VitalSigns.cs
│   └── VitalSignsUI.cs
├── Interventions/
│   ├── InterventionBase.cs
│   ├── CPRIntervention.cs
│   ├── AirwayManagement.cs
│   └── IVAdministration.cs
├── Medicine/
│   ├── MedicineSystem.cs
│   ├── Medicine.cs
│   └── MedicineDatabase.cs
├── UI/
│   ├── VitalsDisplayUI.cs
│   ├── InterventionUI.cs
│   └── ScenarioUI.cs
├── Manager/
│   ├── GameManager.cs
│   ├── ScenarioManager.cs
│   └── FeedbackSystem.cs
└── Utilities/
    ├── Constants.cs
    └── Helpers.cs
```

## Naming Conventions

### Classes
```csharp
public class PatientManager { }  // PascalCase
public interface IIntervention { } // I prefix for interfaces
public enum PatientState { }    // PascalCase
```

### Methods & Properties
```csharp
public void UpdateVitals() { }        // PascalCase
public float GetHeartRate() { }       // Get prefix for getters
public void SetHeartRate(float rate){ } // Set prefix for setters
private void InitializePatient() { }  // Private methods also PascalCase
```

### Variables
```csharp
private float _baseHeartRate;  // Private with underscore prefix
public float PatientAge { get; set; } // Properties PascalCase
```

## Git Workflow

### Branch Naming
```
feature/patient-vitals
feature/cpr-mechanics
feature/ui-redesign
bugfix/vital-calculation-error
docs/setup-guide
```

### Commit Messages
```
feat: Add patient vital signs tracking system
fix: Correct heart rate calculation bug
docs: Update development guide
refactor: Simplify intervention system
test: Add unit tests for vital signs
```

### Pull Request Process
1. Create feature branch from `main`
2. Implement feature with tests
3. Ensure code follows conventions
4. Submit PR with description
5. Request review
6. Merge after approval

## Testing

### Unit Tests
```csharp
[Test]
public void TestHeartRateIncrease()
{
    var vitals = new VitalSigns();
    vitals.HeartRate = 60;
    vitals.ApplyCPR(1.0f);
    Assert.Greater(vitals.HeartRate, 60);
}
```

### Integration Tests
- Test patient state transitions
- Test intervention effects on vitals
- Test medicine timing

## Performance Optimization

### Key Areas
1. **Physics**: Disable unnecessary physics on patient model
2. **Animations**: Use state machines, avoid blend trees if not needed
3. **UI Updates**: Cache frequently accessed UI elements
4. **Vital Calculations**: Use optimized algorithms, avoid per-frame updates
5. **Memory**: Object pooling for interventions/effects

### Profiling
- Use Unity Profiler to identify bottlenecks
- Target 90 FPS on target VR device
- Monitor CPU and GPU time

## Debugging Tips

### VR-Specific
- Use Unity's XR Plug-in Management Debugger
- Test with XR Device Simulator in Editor
- Check controller input logs
- Monitor hand tracking accuracy

### Console Debugging
```csharp
Debug.Log($"Heart Rate: {vitals.HeartRate}");
Debug.LogWarning("Patient critical condition");
Debug.LogError("Intervention failed");
```

## Useful Resources

- [Unity XR Documentation](https://docs.unity3d.com/Manual/XR.html)
- [OpenXR Specification](https://www.khronos.org/openxr/)
- [XR Interaction Toolkit Samples](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples)
- [Paramedic Training Standards](https://www.naemt.org/)

---

**Last Updated**: 2026-05-09
