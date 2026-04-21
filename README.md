# MATLAB, Simulink, and Simscape Modeling Skill

A comprehensive skill guide for AI agents to build, validate, and explain MATLAB, Simulink, Simscape, and Simscape Electrical models programmatically.

## Overview

This skill enables AI agents to perform real engineering work with MATLAB and Simulink, not just generate templates. It covers the complete workflow from model design through validation and includes practical troubleshooting patterns for common issues.

### When to Use This Skill

Use this skill when the task involves:

- Writing or modifying `.m` MATLAB scripts
- Creating or editing Simulink `.slx` models
- Building models programmatically (`new_system`, `add_block`, `add_line`, `set_param`)
- Physical modeling with Simscape and Simscape Electrical
- Explaining equations, control architecture, and block mapping
- **Validating that models actually simulate** (not just generating source files)

### What This Skill Covers

- **MATLAB Scripting**: Batch scripts for reproducible model creation
- **Simulink Block-Diagram Modeling**: Transfer functions, control systems, and closed-loop architectures
- **Simscape Physical Modeling**: Electromechanical systems, conserving ports, domain coupling
- **Simscape Electrical**: Foundation Library components, controlled sources, sensors
- **Closed-Loop Control Examples**: PID controllers, reference tracking, feedback structures
- **Batch Execution & Validation**: Running simulations, logging outputs, verifying results
- **Troubleshooting Patterns**: Common errors in port connectivity, domain mismatches, and library paths

---

## Using This Skill with AI Agents

### GitHub Copilot

**How to Activate:**

1. Open VS Code with this workspace
2. Attach the `SKILL.md` file to your Copilot Chat messages
3. Reference specific sections when asking questions about MATLAB modeling

**Example Prompts:**

```
@copilot I need to build a DC motor speed-control model in Simulink.
Reference: [SKILL.md - Transfer-Function Simulink Modeling section]
Can you create a MATLAB script that:
- Defines motor parameters
- Builds a closed-loop PID controller
- Connects reference tracking and feedback
- Runs the simulation and plots results?
```

```
@copilot I'm getting an AddLinePMConnectionRulesViolation error in my Simscape model.
Reference: [SKILL.md - Troubleshooting Guide section 1]
Can you help me debug this using the port inspection workflow?
```

**Best Practices:**

- **Cite the section directly**: "According to the Transfer-Function Simulink Modeling section..."
- **Request executable validation**: "Build the model and validate it runs with `sim()`"
- **Ask for equation documentation**: "Explain the governing equations and the block mapping"
- **Use the recommended workflow**: Ask Copilot to follow the 10-step Recommended Workflow in the skill

### Claude (or Other LLM Agents)

**How to Activate:**

1. Attach or paste the relevant sections of `SKILL.md` into your message
2. Provide clear task description and any initial parameters
3. Ask the agent to follow the core principles and workflow

**Example Prompts:**

```
I'm building a Simscape DC motor model for speed control. 
Here's the relevant skill section: [paste Simscape Physical Modeling section]
Parameters:
- Armature resistance R = 1 Ω
- Armature inductance L = 0.5 H
- Torque constant Kt = 0.01 N·m/A
- Back-EMF constant Ke = 0.01 V·s/rad
- Rotor inertia J = 0.01 kg·m²
- Viscous damping b = 0.1 N·m·s/rad

Please:
1. Derive the transfer function
2. Create a builder script that constructs the Simscape model
3. Set up PID controller gains
4. Run and validate the simulation
5. Compare reference speed tracking
```

```
Create a transfer-function DC motor speed-control model using this template:
[paste the General MATLAB Script Pattern section]

Requirements:
- Motor speed shall track a 20 rad/s step command
- Use PID control
- Save the model as "dc_motor_speed_tf.slx"
- Log reference, error, and measured speed to the workspace
- Print final tracking error
```

**Best Practices:**

- **Be specific about parameters**: Provide exact values, not "typical" values
- **Request both model and script**: Ask for the `.slx` file AND the builder script
- **Demand validation**: "This is not complete until `sim()` runs successfully"
- **Ask for multiple representations**: Request both transfer-function and Simscape versions if appropriate
- **Emphasize the workflow**: "Follow the Recommended Workflow section step-by-step"

### Other Agents (Custom/Specialized)

**Generic Activation Pattern:**

1. **Reference the skill**: Include a link or copy of `SKILL.md` or relevant sections
2. **State the modeling paradigm**: Specify whether you want transfer-function or Simscape
3. **List parameters and constraints**: Include all numerical values and system requirements
4. **Request end-to-end validation**: Insist on simulation execution and output logging
5. **Define success criteria**: Specify what "working" means (speed tracking, voltage saturation, time response, etc.)

**Example Template:**

```
Task: Build a [transfer-function | Simscape | hybrid] MATLAB/Simulink model for [application]

Skill Reference: [section name from SKILL.md]

System Parameters:
- [Parameter 1]: [value]
- [Parameter 2]: [value]
- ...

Requirements:
1. [Requirement 1]
2. [Requirement 2]
3. Run the model end-to-end and log outputs
4. Validate that [success criterion]

Constraints:
- Use [specific library paths if known]
- Do not [constraint if any]
```

---

## Core Principles (TL;DR)

1. **Prefer executable validation over confident guessing**
   - Always run `sim()` to verify the model works
   - Don't assume a model is complete without simulation output

2. **Generate models programmatically from MATLAB scripts**
   - Reproducibility is non-negotiable
   - Use the General MATLAB Script Pattern as your template

3. **Treat Simulink and Simscape as different paradigms**
   - Transfer-function Simulink = analytical/classical control
   - Simscape = physical/component-level modeling
   - Choose deliberately; don't mix without good reason

4. **For Simscape, never guess port compatibility**
   - Query `PortHandles` and `PortConnectivity` directly
   - Build a probe model if uncertain
   - Test connections empirically

5. **Preserve a clear mapping: Equation → Block → Signal**
   - Every control term should map to a block
   - Every physical component should map to a Simscape block
   - Explain this in documentation

6. **Produce demo-ready outputs**
   - Model file (`.slx`)
   - Simulation run (with output to workspace)
   - Human-readable explanation

---

## Quick Start: General Workflow Pattern

### Transfer-Function Simulink Modeling

**Steps (from the Recommended Workflow section):**

1. **Determine modeling style**: Choose transfer-function Simulink for analytical/classical control systems
2. **Confirm available toolboxes**: Check `ver('simulink')`
3. **Decide on building approach**: Programmatic via MATLAB script for reproducibility
4. **Derive governing equations**: Derive or confirm system transfer function from dynamics
5. **Map equations to blocks**: Reference input → Controller → Transfer function → Feedback
6. **Create the model**: Use `new_system`, `add_block`, `add_line`
7. **Save the model**: Use `save_system`
8. **Run the model**: Use `sim` with programmatic execution
9. **Capture outputs**: Retrieve from `simOut`
10. **Explain the result**: Document equations and block roles

**General Builder Script Template:**

```matlab
clear; clc; close all;
modelName = "my_system_model";

% Define all system parameters
% param1 = value1;
% param2 = value2;
% ...

% Derive transfer function numerator and denominator
% num = [...];
% den = [...];

% Assign parameters to base workspace
% assignin("base", "param1", param1);
% ...

% Create new model
if bdIsLoaded(modelName)
  close_system(modelName, 0);
end
new_system(modelName);
open_system(modelName);

% Load required libraries
load_system("simulink");

% Add blocks
% add_block('simulink/Sources/Step', ...);
% ...

% Connect blocks
% add_line(...);

% Configure simulation
set_param(modelName, "StopTime", "10");

% Save and run
save_system(modelName);
simOut = sim(modelName);

% Log and display results
% logged_output = simOut.get("output_name");
% disp(['Simulation complete. Final value: ' num2str(logged_output.signals.values(end))]);
```

### Simscape Physical Modeling

**Key Characteristics:**

- Use Simscape blocks for physical system representation
- Separate electrical and mechanical domains explicitly
- Include `Solver Configuration` for the physical network
- Use `Simulink-PS Converter` and `PS-Simulink Converter` for control signal integration
- Verify block library paths before building

**General Builder Script Template:**

```matlab
clear; clc; close all;
modelName = "my_physical_system_model";

% Define all physical parameters
% param1 = value1;
% param2 = value2;
% ...

% Assign parameters to base workspace for block parameter references
% assignin("base", "param1", param1);
% ...

% Create new model
if bdIsLoaded(modelName)
  close_system(modelName, 0);
end
new_system(modelName);
open_system(modelName);

% Load required libraries
load_system("simulink");
load_system("ee_lib");      % For electromechanical components
load_system("fl_lib");      % For foundation library
load_system("nesl_utility"); % For converters and solver

% Create blocks for:
% - Simulink control side (Step, Sum, PID, Saturation, Simulink-PS Converter)
% - Simscape physical side (physical components, references, solver)
% - Feedback conversion (PS-Simulink Converter)
% add_block('...');
% ...

% Connect blocks respecting domain boundaries
% add_line(...);

% Configure simulation
set_param(modelName, "StopTime", "10");

% Save and run
save_system(modelName);
simOut = sim(modelName);

% Log and display results
% logged_output = simOut.get("output_name");
% disp(['Simulation complete. Final value: ' num2str(logged_output.signals.values(end))]);
```

---

## Critical Concepts

### Transfer-Function System Modeling

**Generic Block Structure:**
```
Reference Input (Step, Ramp, etc.)
  ↓
Comparison (Sum block, compute error) ← feedback loop
  ↓
Controller (PID, Lead-Lag, State-Feedback, etc.)
  ↓
Plant Transfer Function (system dynamics)
  ↓
Logging & Visualization (Scope, To Workspace)
  ↓
Feedback Path ← measured output
```

### Simscape Physical System Modeling

**Key Characteristics:**
- **Physical domains**: Electrical, mechanical, thermal, and other domains are explicitly modeled
- **Conserving ports**: Domain-specific connections use conserving ports (not regular signal connections)
- **Control signal integration**: Simulink signals must be converted to physical signals via `Simulink-PS Converter`
- **Feedback integration**: Physical signals must be converted back via `PS-Simulink Converter`
- **Domain reference**: Each physical domain needs an appropriate reference (ground, mechanical reference, etc.)
- **Solver**: A `Solver Configuration` block must be present in each connected physical network

**Generic Block Structure:**
```
Simulink Control Side:
  Reference Input
    ↓
  Error Computation + Controller + Saturation
    ↓
  Simulink-PS Converter (physical signal)
    ↓
Simscape Physical Side:
  Physical Actuators/Sources
    ↓ (conserving ports)
  Primary Physical Components ← system dynamics
    ↓ (conserving ports)
  Supporting Components (references, inertias, dampers, etc.)
    ↓
  Physical Sensors
    ↓
  PS-Simulink Converter (Simulink signal)
    ↓
Back to Simulink Control Side (closed-loop feedback)
```

### Port Compatibility Rules

**Always Valid:**
- Simulink signal port ↔ Simulink signal port
- Physical signal port ↔ Physical signal port  
- Electrical conserving port ↔ Electrical conserving port
- Mechanical conserving port ↔ Mechanical conserving port

**Never Valid:**
- Simulink signal ↔ Simscape conserving port (must use converters)
- Electrical conserving port ↔ Mechanical conserving port (different domains)

---

## Troubleshooting Quick Reference

| Error | Cause | Solution |
|-------|-------|----------|
| `AddLinePMConnectionRulesViolation` | Wrong port types or domain mismatch | Query `PortHandles` and `PortConnectivity`; test in probe model |
| Converter connection errors | Using wrong side of converter | For Simulink-PS: Inport (Simulink), RConn (physical); for PS-Simulink: LConn (physical), Outport (Simulink) |
| Model saves but won't simulate | Missing solver, reference, or topology | Check for `Solver Configuration`, electrical/mechanical references, disconnected outputs |
| No logged data | To Workspace blocks missing or misnamed | Verify `VariableName` matches retrieval code in `simOut.get(...)` |
| Unexpected output format | SaveFormat assumption error | Inspect `simOut.get(...).signals.values` structure |
| Controller fails to reach target speed | Actuator limits (voltage saturation) | Estimate required voltage using steady-state equations; increase saturation limit if physically reasonable |

---

## Block Libraries Confirmed

These block paths were validated in the project environment:

| Block | Path |
|-------|------|
| DC Motor | `ee_lib/Electromechanical/Brushed Motors/DC Motor` |
| Controlled Voltage Source | `fl_lib/Electrical/Electrical Sources/Controlled Voltage Source` |
| Electrical Reference | `fl_lib/Electrical/Electrical Elements/Electrical Reference` |
| Inertia | `fl_lib/Mechanical/Rotational Elements/Inertia` |
| Mechanical Rotational Reference | `fl_lib/Mechanical/Rotational Elements/Mechanical Rotational Reference` |
| Ideal Rotational Motion Sensor | `fl_lib/Mechanical/Mechanical Sensors/Ideal Rotational Motion Sensor` |
| Solver Configuration | `nesl_utility/Solver Configuration` |
| Simulink-PS Converter | `nesl_utility/Simulink-PS Converter` |
| PS-Simulink Converter | `nesl_utility/PS-Simulink Converter` |

**Important**: Always verify library presence on your installation using:
```powershell
matlab -batch "find_system('ee_lib','LookUnderMasks','all','FollowLinks','on','RegExp','on','Name','.*DC.*Motor.*')"
```

---

## Example Workflow: General Task Structure

When tasked with building a model, follow this general pattern:

### 1. Analysis Phase
- **Determine modeling style**: Will you use transfer-function Simulink or Simscape physical modeling?
- **Confirm toolboxes**: Check what Simulink libraries and toolboxes are available
- **Build approach**: Programmatic script or manual construction?
- **System equations**: Derive or confirm governing equations and parameters
- **Block inventory**: List all required blocks and their library paths

### 2. Implementation Phase
- Create a builder script (`build_system_model.m`)
- Assign all parameters to the MATLAB base workspace
- Build model structure using `new_system`, `add_block`, `add_line`
- Configure simulation parameters (`StopTime`, solver settings, etc.)
- Save the model file

### 3. Validation Phase
- Run the model using `sim(modelName)`
- Retrieve logged outputs from `simOut`
- Verify outputs match expected behavior (steady-state values, transient response, etc.)
- Inspect timing, accuracy, and any constraint violations
- Generate plots and summary statistics

### 4. Documentation Phase
- Explain governing equations and what each parameter represents
- Map each block to its role (reference, controller, plant, feedback, logging)
- Distinguish controller blocks from plant/system blocks
- Note assumptions, limitations, and validation results

### 5. Deliverables
- Model file (`.slx`)
- Builder script (`build_system_model.m`)
- Simulation results and plots
- Documented explanation with equations and block mapping

---

## Best Practices Summary

✅ **DO:**
- Start every builder script with `clear; clc; close all;`
- Assign all parameters to base workspace before building blocks
- Use `load_system()` to load required libraries before adding blocks from them
- Run simulations programmatically with `sim()` and capture outputs
- Query port handles and connectivity when unsure about connections
- Document the equation-to-block mapping for users
- Verify block paths exist before using them
- Validate that models simulate to completion before declaring success

❌ **DON'T:**
- Hard-code uncertain block library paths
- Assume transfer-function and Simscape models will have identical responses without parameter alignment
- Leave models with missing or disconnected outputs
- Trust manual model construction without simulation validation
- Mix Simulink signals with Simscape conserving ports without converters
- Forget the `Solver Configuration` block in Simscape models
- Compare control performance between models with different reference commands or simulation times

---

## File Structure

```
matlab-simulink-modeling-skill/
├── SKILL.md              # Complete skill reference (this file's source)
├── README.md             # This file
└── [Example models]      # (Add your models here)
    ├── build_example1.m
    ├── example_model1.slx
    ├── build_example2.m
    └── example_model2.slx
```

---

## How to Contribute

If you develop new models, troubleshooting patterns, or validated block paths:

1. Update `SKILL.md` with the new workflow or guidance
2. Include an example builder script (`build_*.m`)
3. Include the resulting model file (`*.slx`)
4. Document the equations, parameters, and block mapping
5. Validate end-to-end with simulation output

---

## References

- **Official MATLAB Documentation**: `doc simulink`, `doc simscape`
- **This Skill**: See `SKILL.md` for complete reference
- **Validation Strategy**: Executable tests (simulations) are authoritative; static analysis is secondary

---

## License & Usage

This skill guide is provided as-is for use with AI agents in MATLAB/Simulink modeling tasks. Follow your local MATLAB license terms and Simulink toolbox requirements.

---

**Last Updated**: April 2026  
**Skill Version**: 1.0  
**Maintained for**: MATLAB R2024a+, Simulink R2024a+, Simscape R2024a+
