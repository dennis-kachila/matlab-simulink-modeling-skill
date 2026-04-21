---
name: matlab-simulink-modeling
description: Use this skill when the task involves building, editing, validating, or explaining MATLAB, Simulink, Simscape, or Simscape Electrical models, especially when an agent must generate models programmatically from MATLAB scripts, derive equations, map equations to blocks, run simulations, troubleshoot block-library paths and port connectivity, or produce demonstration-ready control-system examples such as transfer-function and physical DC motor speed-control models.
---

# MATLAB, Simulink, and Simscape Modeling Skill

Use this skill when an agent must work end to end in MATLAB-family tooling:

- Write or modify `.m` scripts
- Create or edit Simulink `.slx` models
- Build models programmatically with `new_system`, `add_block`, `add_line`, `set_param`, and `sim`
- Build physical models with Simscape and Simscape Electrical
- Explain equations, control architecture, and block mapping
- Validate that a model actually simulates instead of only generating source files

This skill is designed for agents that must do real engineering work, not only produce a rough template.

## Scope

This skill covers practical work across:

- MATLAB scripting
- Simulink block-diagram modeling
- Simscape physical modeling
- Simscape Electrical and Foundation Library usage
- Closed-loop control examples
- Batch execution and validation
- Common troubleshooting patterns for block paths, port types, and physical-domain connection rules

This skill does not attempt to include the full official reference for every MATLAB and Simulink feature. For exhaustive syntax or toolbox-specific behavior, the agent should inspect local installation behavior directly by querying MATLAB from the terminal.

## Core Principles

1. Prefer executable validation over confident guessing.
2. When possible, generate models programmatically from MATLAB scripts so the workflow is reproducible.
3. Treat Simulink and Simscape as different modeling paradigms.
4. For Simscape, never guess port compatibility if the model can be probed directly.
5. Preserve a clear mapping from equation, to subsystem, to block, to signal.
6. Produce demo-ready outputs: model file, simulation run, and human-readable explanation.

## Recommended Workflow

Follow this sequence unless the user explicitly wants a different one.

1. Determine the modeling style.
2. Confirm available toolboxes and libraries.
3. Decide whether the model should be built manually or programmatically.
4. Derive or confirm the governing equations.
5. Map each equation term to a block or physical component.
6. Create the model.
7. Save the model.
8. Run the model.
9. Capture outputs to the workspace or a scope.
10. Explain what was built in equation-level and block-level terms.

## Modeling Style Decision

Choose the modeling approach deliberately:

- Use plain Simulink blocks when the user wants:
  - transfer functions
  - state-space models
  - control-system demonstrations
  - quick closed-loop prototypes
  - equation-to-block transparency

- Use Simscape blocks when the user wants:
  - physical realism
  - electromechanical domain coupling
  - component-level modeling
  - physical units and conserving ports
  - a demonstrably physical implementation rather than a lumped transfer function

If a user asks for both, build both in separate folders and keep the distinction explicit.

## Environment Discovery

Before building anything substantial, inspect the environment.

### Check whether MATLAB is installed

Use PowerShell:

```powershell
Get-Command matlab
```

### Check toolbox availability

Use MATLAB batch mode:

```powershell
matlab -batch "ver('simulink'); ver('simscape'); ver('simscapeelectrical')"
```

### Inspect library presence

Use targeted library checks instead of assuming names:

```powershell
matlab -batch "load_system('ee_lib'); load_system('fl_lib'); load_system('nesl_utility');"
```

### Discover exact block paths

Use `find_system`:

```matlab
find_system('ee_lib','LookUnderMasks','all','FollowLinks','on','RegExp','on','Name','.*DC.*Motor.*')
```

Do this especially for:

- `DC Motor`
- `Controlled Voltage Source`
- `Electrical Reference`
- `Mechanical Rotational Reference`
- `Ideal Rotational Motion Sensor`
- `Solver Configuration`
- `Simulink-PS Converter`
- `PS-Simulink Converter`

Never hard-code uncertain block names without verifying them on the installed release.

## General MATLAB Script Pattern

For reproducible model creation, prefer a single MATLAB builder script with this structure:

1. Clear workspace and figures.
2. Define `modelName`.
3. Close loaded models if needed.
4. Delete an old `.slx` if the intent is to regenerate from scratch.
5. Create a new model with `new_system`.
6. Load required libraries.
7. Define parameters and assign base-workspace variables if blocks reference symbolic names.
8. Add blocks.
9. Wire blocks.
10. Set simulation parameters.
11. Save the model.
12. Run `sim`.
13. Plot outputs.
14. Print concise success messages.

Use this skeleton:

```matlab
clear;
clc;
close all;

modelName = "example_model";

if bdIsLoaded(modelName)
    close_system(modelName, 0);
end

if exist(modelName + ".slx", "file")
    delete(modelName + ".slx");
end

new_system(modelName);
open_system(modelName);

load_system("simulink");

% parameters
assignin("base", "Kp", 1);

% blocks
add_block(...);

% connections
add_line(...);

set_param(modelName, "StopTime", "5");
save_system(modelName);

simOut = sim(modelName);
```

## Transfer-Function Simulink Modeling

Use this when the dynamics are known analytically and the user wants a classic control demonstration.

### Example: Armature-Controlled DC Motor Speed Model

Model the standard transfer function:

\[
\frac{\omega(s)}{V(s)} = \frac{K_t}{(Js+b)(Ls+R)+K_tK_e}
\]

Expanded:

\[
\frac{\omega(s)}{V(s)} = \frac{K_t}{JLs^2 + (JR + bL)s + (bR + K_tK_e)}
\]

Where:

- `V(s)` is armature voltage
- `omega(s)` is angular speed
- `J` is rotor inertia
- `b` is viscous damping
- `L` is armature inductance
- `R` is armature resistance
- `K_t` is torque constant
- `K_e` is back-EMF constant

### Equation-to-Block Mapping for Transfer-Function Model

Use this control structure:

`reference -> error computation -> PID -> motor transfer function -> measured speed -> feedback`

Map each piece as follows:

- `Step` block:
  - represents the reference speed command
  - not part of the plant equation itself
  - outputs `omega_ref(t)`

- `Sum` block with `"+-"`:
  - computes tracking error
  - equation: `e(t) = omega_ref(t) - omega(t)`

- `PID Controller` block:
  - computes the commanded motor voltage
  - equation form: `V(t) = Kp*e(t) + Ki*integral(e) + Kd*de/dt`
  - this is the controller, not the motor plant

- `Transfer Fcn` block:
  - contains the motor dynamics
  - numerator: `[Kt]`
  - denominator: `[J*L, J*R + b*L, b*R + Kt*Ke]`
  - implements `omega(s)/V(s)`

- Feedback line:
  - sends actual speed back into the negative input of the sum block
  - closes the loop

- `Scope`:
  - visualization only

- `To Workspace` blocks:
  - logging only
  - use them to save measured speed and reference for plotting

### Practical Implementation Pattern

For a transfer-function plant, define:

```matlab
num = [Kt];
den = [J * L, J * R + b * L, b * R + Kt * Ke];
```

Then point the `Transfer Fcn` block at `"num"` and `"den"`.

### Validation Requirements

A transfer-function Simulink model is not complete until all of the following happen:

- the `.slx` file is created
- `sim(modelName)` runs successfully
- the logged output is retrieved from `simOut`
- a plot is generated or at minimum data is printed or inspected

### Reference Consistency Requirement

When comparing a transfer-function Simulink model to a Simscape model, the reference command must be identical in both models.

Check explicitly:

- step time
- initial value
- final value
- simulation stop time

Do not compare responses if one model tracks `100 rad/s` and the other tracks `20 rad/s`. That is a comparison setup error, not a modeling result.

## Simscape Physical Modeling

Use Simscape when the user wants the physical system represented as connected electrical and mechanical components rather than a single transfer-function block.

### Simscape Mindset

In Simscape:

- electrical and mechanical connections are conserving ports
- control signals are not conserving ports
- physical signals use Simscape signal ports
- Simulink signals and Simscape physical signals require converters

Do not treat all ports as interchangeable. This is the most common source of failure.

## Example: Simscape DC Motor Speed Control Model

This skill supports a physical DC motor speed-control model with:

- speed reference
- PID controller
- voltage saturation
- Simulink-PS conversion
- controlled voltage source
- DC motor physical block
- load inertia
- rotational motion sensor
- PS-Simulink conversion
- closed-loop feedback

### Control-Side Equations

On the Simulink side:

- reference speed: `omega_ref(t)`
- measured speed: `omega(t)`
- error: `e(t) = omega_ref(t) - omega(t)`
- control voltage: `u(t) = PID(e(t))`
- saturation: `V_cmd(t) = sat(u(t), -Vmax, Vmax)`

### Physical Interpretation

The controlled voltage source applies the commanded armature voltage.
The DC motor block internally models electromechanical conversion, including:

- armature electrical dynamics
- back EMF
- torque generation
- shaft dynamics interface

The load inertia represents the rotational inertial load.
The motion sensor measures shaft speed for feedback.

### Plant-Matching Requirement

If the Simscape model is intended to reproduce a previously built transfer-function model, match the physical parameters deliberately.

For the DC motor example, align:

- armature resistance
- armature inductance
- torque constant
- back-EMF constant
- inertia
- viscous damping

Do not leave the Simscape motor block at its default internal parameters and then compare it to a transfer-function plant with custom values. That compares two different motors.

In the validated project workflow, the Simscape plant was aligned to the transfer-function model by setting:

- motor armature resistance from `R`
- motor armature inductance from `L`
- motor torque constant from `Kt`
- motor back-EMF constant from `Ke` after converting to the block's expected units
- motor internal inertia to `0`
- external load inertia block to `J`
- motor viscous damping coefficient to `b`

### Equation-to-Block Mapping for Simscape Model

- `Step` block:
  - outputs desired speed

- `Sum` block:
  - computes speed error

- `PID Controller` block:
  - computes desired drive voltage from error

- `Saturation` block:
  - limits voltage to a realistic source range
  - recommended when driving a physical voltage source
  - must be checked against the voltage actually required by the plant

- `Simulink-PS Converter`:
  - converts a Simulink numeric signal into a Simscape physical signal
  - use unit `"V"` when commanding voltage

- `Controlled Voltage Source`:
  - converts the physical control signal into an electrical potential applied to the motor
  - has one physical-signal control port and two electrical conserving ports

- `Electrical Reference`:
  - required electrical ground/reference

- `DC Motor` block:
  - physical electromechanical motor model
  - contains the motor equations internally
  - one pair of ports is electrical
  - one pair of ports is rotational mechanical

- `Load Inertia`:
  - represents the inertial load connected to the motor shaft
  - corresponds to the `J` term physically

- `Mechanical Rotational Reference`:
  - mechanical ground/reference

- `Ideal Rotational Motion Sensor`:
  - measures angular velocity and position in the mechanical domain

- `PS-Simulink Converter`:
  - converts measured physical speed into a Simulink signal
  - use unit `"rad/s"` when feeding speed back to a controller

- `Scope` and `To Workspace`:
  - visualization and logging only

- `Solver Configuration`:
  - mandatory for each connected Simscape physical network

### Voltage-Headroom Check

Before concluding that a Simscape controller is poorly tuned, verify that the actuator voltage limit is physically sufficient to reach the requested speed.

For the DC motor example, estimate the steady-state voltage requirement using:

\[
T = K_t i
\]

\[
b \omega = K_t i
\]

\[
i = \frac{b \omega}{K_t}
\]

\[
V = Ri + K_e \omega
\]

So for:

- `b = 0.1`
- `omega = 20 rad/s`
- `K_t = 0.01`
- `R = 1`
- `K_e = 0.01`

the required steady-state voltage is:

\[
i = \frac{0.1 \cdot 20}{0.01} = 200 A
\]

\[
V = 1 \cdot 200 + 0.01 \cdot 20 = 200.2 V
\]

That means a `+-24 V` saturation block cannot possibly drive the plant to `20 rad/s`. In that situation, low achieved speed is expected physical behavior, not necessarily a controller bug.

Whenever a Simscape model misses target speed badly, inspect actuator limits before retuning PID gains.

## Exact Port-Handling Guidance

For Simscape scripting, do not rely only on visual assumptions. Query port handles directly.

### Retrieve handles

```matlab
ports = get_param(modelName + "/Block Name", "PortHandles");
```

Typical fields include:

- `Inport`
- `Outport`
- `LConn`
- `RConn`

### Retrieve port connectivity

```matlab
pc = get_param(modelName + "/Block Name", "PortConnectivity");
```

Use this when you need to determine:

- which side is a conserving port
- which port is a physical-signal port
- whether a given port is electrical or mechanical

### Probe compatibility empirically when needed

If the library path is correct but the connection rules fail, create a temporary probe model and test candidate connections with `add_line`.

This is often faster and more reliable than reading block icons or relying on memory.

### Connection Rules

Only connect:

- Simulink signal to Simulink signal
- physical signal to physical signal
- electrical conserving port to electrical conserving port
- rotational mechanical conserving port to rotational mechanical conserving port

Never connect a Simulink signal directly to a Simscape conserving port.
Never connect an electrical conserving port to a mechanical conserving port.

## Block Libraries Confirmed in This Workflow

The following block paths were confirmed in the environment used for this project and are good starting points for similar agents:

- `ee_lib/Electromechanical/Brushed Motors/DC Motor`
- `fl_lib/Electrical/Electrical Sources/Controlled Voltage Source`
- `fl_lib/Electrical/Electrical Elements/Electrical Reference`
- `fl_lib/Mechanical/Rotational Elements/Inertia`
- `fl_lib/Mechanical/Rotational Elements/Mechanical Rotational Reference`
- `fl_lib/Mechanical/Mechanical Sensors/Ideal Rotational Motion Sensor`
- `nesl_utility/Solver Configuration`
- `nesl_utility/Simulink-PS Converter`
- `nesl_utility/PS-Simulink Converter`

Even so, the agent should still verify library presence on the current installation.

## Batch Execution and Validation

After creating or editing a model, run it from the shell using MATLAB batch mode.

### Example

```powershell
matlab -batch "cd('D:/path/to/project'); build_example_model"
```

### Success Criteria

Require all of the following:

- MATLAB exits with code `0`
- the script prints a success message
- the `.slx` file exists
- simulation output variables are available
- final reference and measured values are inspected when the task is a tracking-control problem

### If MATLAB Batch Fails

Common categories:

- startup/environment issue
- missing toolbox or library
- invalid block path
- invalid connection rule
- missing solver configuration
- unit mismatch
- unresolved parameter names

Do not tell the user the model is complete until the script has actually run.

### Workspace-Variable Dependency Rule

If a model stores symbolic expressions such as:

- PID gains like `Kp`, `Ki`, `Kd`
- block parameters like `R`, `L`, `J`
- step values like `targetSpeed`
- transfer-function vectors like `num`, `den`

then the model depends on those variables existing in the MATLAB base workspace at simulation time.

This has two consequences:

1. The builder script must assign those variables before calling `sim`.
2. A later standalone `load_system(...); sim(...)` call will fail unless the same variables are recreated in the base workspace first.

Do not misdiagnose missing base-workspace variables as a model-structure bug.

If the use case requires portable standalone simulation without a setup script, replace symbolic parameter expressions with numeric literals or use a model workspace strategy.

## Troubleshooting Guide

### 1. `AddLinePMConnectionRulesViolation`

Meaning:

- the ports belong to incompatible physical domains
- or the wrong port on a block was targeted

Action:

1. inspect `PortHandles`
2. inspect `PortConnectivity`
3. create a minimal probe model
4. test candidate connections until the correct mapping is confirmed

### 2. Converter Connection Errors

Meaning:

- the wrong converter side was used

Action:

- for `Simulink-PS Converter`, the Simulink side is `Inport`, the physical-signal side is typically a conserving-style signal connector such as `RConn`
- for `PS-Simulink Converter`, the physical-signal side is typically `LConn`, and the Simulink side is `Outport`

Verify this on the current installation before finalizing.

### 3. Model Saves but Does Not Simulate

Meaning:

- topology may be incomplete
- solver config may be missing
- mechanical or electrical reference may be missing
- outputs may be disconnected

Action:

- check for references in each physical domain
- ensure `Solver Configuration` is attached to the physical network
- inspect MATLAB error text, then patch the script instead of manually editing the model unless the user requested manual editing

### 4. No Logged Data Returned

Meaning:

- `To Workspace` blocks may be missing or misnamed
- the simulation output variable name may not match the retrieval code

Action:

- ensure `VariableName` values in the blocks match the names retrieved from `simOut.get(...)`

### 5. Logged Output Shape Is Not What You Assumed

Meaning:

- the `To Workspace` output is being returned in a struct format different from what you expected

Action:

- inspect the returned object with:

```matlab
logged = simOut.get("speed_output");
class(logged)
fieldnames(logged)
fieldnames(logged.signals)
```

In the validated workflow for this project, `To Workspace` with `SaveFormat` set to `Structure With Time` produced:

- `logged.time`
- `logged.signals.values`
- `logged.signals.dimensions`
- `logged.signals.label`

Therefore final values were read as:

```matlab
finalMeasuredSpeed = logged.signals.values(end);
```

Do not assume the result has a `.Data` field unless you have verified that format.

## Documentation Pattern for Users

When explaining a built model, always provide both:

- the governing equation
- the block mapping

Use this structure:

1. State the equation.
2. Define each parameter.
3. Explain the overall loop.
4. Map each block to its role in the equation or physics.
5. Distinguish controller blocks from plant blocks.
6. Distinguish physical components from logging or visualization blocks.
7. If two model variants were compared, explicitly mention any corrections made to ensure a fair comparison.

## Presentation-Ready Explanation Template

Use wording like this:

"The model uses a closed-loop speed-control architecture. The reference speed is generated by a step input. The sum block computes the error between desired speed and measured speed. The PID controller converts that error into a drive voltage. In the transfer-function version, the DC motor dynamics are represented directly by the transfer function `omega(s)/V(s)`. In the Simscape version, the same motor behavior is represented physically using a controlled voltage source, a DC motor block, a shaft inertia, and a rotational motion sensor."

## File and Folder Strategy

If building multiple versions of the same concept:

- keep each major model in its own folder when the user wants separation
- use distinct script names
- use distinct model names
- write a small local `README.md` only if the user asked for usage guidance or the workspace benefits from it

Recommended naming:

- `build_dc_motor_speed_control.m`
- `build_simscape_dc_motor_speed_control.m`
- `dc_motor_speed_control_codex.slx`
- `simscape_dc_motor_speed_control_codex.slx`

## Quality Bar

The work is not complete unless it is:

- mathematically coherent
- structurally reproducible
- executable from MATLAB
- validated by simulation
- explainable to a user in engineering language

## Minimal Deliverables Checklist

For a serious MATLAB/Simulink task, aim to leave behind:

- one builder script
- one generated `.slx` model
- one successful simulation run
- one output plot or logged result
- one concise explanation of the equation and block mapping

## Exact Practices Used in This Project

The following practices were used successfully and should be reused:

- create the model programmatically from MATLAB
- assign block parameters from workspace variables
- use `To Workspace` blocks with `SaveFormat` set to `Structure With Time`
- retrieve outputs from `simOut.get(...)`
- generate the response plot at the end of the script
- for Simscape, verify library paths and port roles empirically
- keep transfer-function and Simscape implementations in separate folders
- ensure both models use the same reference signal before comparing responses
- compute whether actuator saturation is physically sufficient for the requested operating point
- match Simscape motor parameters to the transfer-function plant before judging response differences
- print final measured speed, final reference speed, and steady-state error after simulation

## Existing Simulink Model Reverse Engineering

Use this workflow when the user provides an existing `.slx` model and asks what it does, how signals flow, whether a controller is wired correctly, or why a validation result behaves a certain way.

Do not assume the model intent from block names alone. Simulink models often contain misleading legacy labels. Trace actual ports, lines, logged variables, masks, Stateflow/MATLAB Function code, and workspace setup scripts.

### Recommended Reverse-Engineering Sequence

1. Identify the top-level `.slx` file and setup scripts.
2. Run or inspect any initialization callbacks before judging missing parameters.
3. Unpack the `.slx` into a temporary or clearly named folder.
4. Inspect root-system XML for high-level subsystem layout.
5. Inspect subsystem XML files for inports, outports, block names, and line connectivity.
6. Inspect Stateflow XML for MATLAB Function or chart code.
7. Trace important signals from source to final consumer.
8. Map logged variables such as `xlog`, `ulog`, and `ylog` to their exact signal order.
9. Verify findings with a short MATLAB smoke simulation.
10. Only then edit, validate, and explain.

### Unpack an `.slx` for Inspection

An `.slx` file is a ZIP-based package. It can be unpacked with PowerShell when MATLAB APIs are not the fastest way to inspect structure.

Use a dedicated unpack folder so the source model remains clear:

```powershell
$model = "D:\path\to\model.slx"
$unpack = "D:\path\to\_slx_unpack"
if (Test-Path -LiteralPath $unpack) {
    Remove-Item -LiteralPath $unpack -Recurse -Force
}
New-Item -ItemType Directory -Path $unpack | Out-Null
Copy-Item -LiteralPath $model -Destination "$unpack\model.zip"
Expand-Archive -LiteralPath "$unpack\model.zip" -DestinationPath $unpack
Remove-Item -LiteralPath "$unpack\model.zip"
```

On Windows, before any recursive delete, verify the absolute target path is exactly the intended unpack folder. Never run recursive deletion against a computed path that has not been checked.

### Key Files Inside an Unpacked Simulink Model

Common locations:

- `simulink/blockdiagram.xml`: model-level callbacks, configuration, and metadata.
- `simulink/systems/system_root.xml`: top-level blocks, lines, root inports/outports, and high-level wiring.
- `simulink/systems/system_*.xml`: subsystem contents.
- `simulink/stateflow/chart_*.xml`: Stateflow charts and MATLAB Function block source.
- `simulink/configSet*.xml`: solver and configuration-set details.

Do not assume `system_1219.xml` or `chart_15.xml` names are stable across models. Find the relevant subsystem or chart by searching for block names, function names, signal names, or SIDs.

### Useful Search Commands

Use `rg` first because it is faster than recursive text search alternatives:

```powershell
rg -n "koopman_mpc|Vpv_ref|Vbat_ref|Velz_ref|Peturb|xlog|ulog|ylog" "D:\path\to\_slx_unpack"
```

Find all system XML files that mention a subsystem or signal:

```powershell
rg -n "Duty multiplier|UnitDelay|To Workspace|Goto|From" "D:\path\to\_slx_unpack\simulink\systems"
```

Find MATLAB Function block code:

```powershell
rg -n "function .*koopman|quadprog|persistent|A_K|B_K" "D:\path\to\_slx_unpack\simulink\stateflow"
```

### Trace a Signal Through XML

When tracing a Simulink signal, follow this pattern:

1. Search for the visible signal or port name.
2. Note the block SID, port number, and line source/destination.
3. Follow `Src` and `Dst` entries in `system_*.xml`.
4. If a line enters a subsystem, open that subsystem XML and continue from its inport.
5. If a line exits a subsystem, return to the parent XML and continue from the corresponding outport.
6. Continue until the signal reaches a physical plant inport, logging block, scope, or converter block.

Names are helpful but not authoritative. A signal named `Vbat_ref` might be used as a duty multiplier later. The final consumer determines the actual semantics.

### Example: Controller Output to Duty Path

In this project, the outputs named `Vpv_ref`, `Vbat_ref`, and `Velz_ref` were traced as:

```text
koopman_mpc outputs
-> one-sample UnitDelay wrapper
-> perturbation adder subsystem
-> conditioning/saturation blocks
-> physical source subsystem inport named "Duty multiplier"
```

This showed that the signals were ultimately used as duty-like commands even though the names looked like voltage references.

### Interpret Workspace Flags Such as `Peturb`

Do not infer a workspace variable's meaning from its name alone. Trace where it is multiplied or assigned.

In this project, `Peturb` was a scalar perturbation enable/gain:

- `Peturb = 0`: disable injected excitation.
- `Peturb = 1`: add programmed sinusoidal perturbations from the perturbation script.

It was not a duty cycle, plant state, or controller output. It multiplied the injected excitation before that excitation was summed into the controller command.

### Map Logged State, Input, and Output Vectors

For validation workflows, always document vector order explicitly.

Use the root muxes, `To Workspace` blocks, Goto/From tags, and line wiring to map:

- state logs such as `xlog`
- input logs such as `ulog`
- output logs such as `ylog`

Then hard-code those names in the validation script for transparency:

```matlab
state_names = {
    'X1_GridBatCurr'
    'X2_BatCurr'
    'X3_BatCapVol'
    'X4_GridElectroCurr'
    'X5_GridPVCurr'
    'X6_GridVol'
    'X7_ElectroCurr'
    'X8_ElectroCapVol'
    'X9_ElectroCapVol'
    'X10_PVCurr'
    'X11_PVCapVol'
};

input_names = {
    'U4_ElectroDuty'
    'U1_BatDuty'
    'U5_Solar'
};
```

This prevents accidental comparisons between models that use different state or input orderings.

## Editing and Repacking Existing `.slx` Models

Prefer MATLAB APIs for normal model creation. For some legacy or complex models, targeted XML edits may be practical, especially for MATLAB Function block code and port metadata. Use this only when the change can be validated by reopening and simulating the model.

### Safety Rules for XML-Based `.slx` Edits

1. Make a backup or ensure version control can show the diff.
2. Edit only the minimum required XML files.
3. Preserve XML escaping for MATLAB code embedded inside Stateflow XML.
4. Repack to `.slx` only after the unpacked XML is internally consistent.
5. Reopen the model in MATLAB after repacking.
6. Run a short smoke simulation.
7. Confirm expected logged variables and dimensions.

### Editing MATLAB Function Block Code

Embedded MATLAB code is often stored inside `simulink/stateflow/chart_*.xml`.

When modifying a MATLAB Function block:

- update the function signature if ports are removed or added
- update corresponding subsystem ports in `simulink/systems/system_*.xml`
- update root wiring if a top-level connected signal is removed
- preserve generated metadata unless you understand the effect
- validate by loading and simulating the `.slx`

Example cleanup from this project:

```matlab
function [Vpv_ref, Vbat_ref, Velz_ref] = koopman_mpc( ...
    Vgrid, Ibat, Ielz, Ipv, soc, Vgrid_ref)
```

The unused `solar_V` input was removed because the controller state was:

```matlab
x = [Vgrid; Ibat; Ielz; Ipv; soc];
```

The port list was then made consistent with the actual controller state definition.

### Repack an Unpacked Model

To rebuild an `.slx`, zip the contents of the unpack folder, not the folder itself. The internal files must be at the root of the archive.

```powershell
$unpack = "D:\path\to\_slx_unpack"
$target = "D:\path\to\model.slx"
$zip = "D:\path\to\model_repacked.zip"

if (Test-Path -LiteralPath $zip) {
    Remove-Item -LiteralPath $zip -Force
}

Push-Location $unpack
Compress-Archive -Path * -DestinationPath $zip -Force
Pop-Location

Copy-Item -LiteralPath $zip -Destination $target -Force
Remove-Item -LiteralPath $zip -Force
```

After repacking, run MATLAB validation immediately.

### MATLAB Smoke Test After Repacking

Use a short simulation before running a long validation script:

```powershell
matlab -batch "cd('D:/path/to/project'); clear classes; bdclose('all'); load_system('model_name'); out = sim('model_name','StopTime','0.02'); disp(size(out.xlog)); disp(size(out.ulog)); disp(size(out.ylog)); bdclose('all');"
```

Success criteria:

- MATLAB exits with code `0`
- the model loads without corruption errors
- the short simulation completes
- expected logs exist
- log dimensions match the documented signal maps

## MATLAB Validation Script Design for Model-Comparison Studies

When the goal is to prove an identified model tracks a Simulink or linearized model, the validation script must make the comparison basis explicit.

### Recommended Script Sections

1. Define model name, sample time, state names, input names, and output names.
2. Load setup scripts and parameter files.
3. Run no-perturbation equilibrium simulation.
4. Estimate `Xstar`, `Ustar`, and `Ystar` from a fixed final-time window.
5. Save or cache the final operating-point state.
6. Run perturbed training simulation from the operating-point final state.
7. Center data consistently around `Xstar`, `Ustar`, and `Ystar`.
8. Identify the data-driven model.
9. Linearize Simulink at the same operating point and input/output definition.
10. Compare one-step prediction, segmented local rollout, poles/eigenvalues, and Bode response.
11. Print metrics and create plots.
12. Document what is proven and what is not proven.

### Operating-Point Reuse

For stiff Simscape models, avoid repeatedly perturbing from raw startup when the study is local around an operating point.

Use a two-stage workflow:

```matlab
out_eq = run_logged_simulation(model, top, 0, []);
equilibrium_final_state = out_eq.final_state;
out_train = run_logged_simulation(model, top + training_stop, 1, equilibrium_final_state);
```

The helper should explicitly support initial-state loading:

```matlab
in = Simulink.SimulationInput(model);
in = in.setModelParameter('StopTime', num2str(stop_time), ...
    'SaveFinalState', 'on', ...
    'FinalStateName', 'final_state');

if ~isempty(initial_state)
    in = in.setVariable('initial_state', initial_state);
    in = in.setModelParameter('LoadInitialState', 'on', ...
        'InitialState', 'initial_state');
end
```

This keeps the validation local and can greatly reduce runtime.

### Cache Long Simulations Carefully

For expensive models, cache stages such as:

- equilibrium run
- perturbed training run
- linearization
- identified model

Invalidate the cache when any dependency changes:

- `.slx`
- validation script
- perturbation script
- saved Koopman model
- setup scripts

Do not reuse a cache after changing controller code, perturbation amplitudes, sample time, operating point, or logged signal definitions.

### One-Step, Segmented Rollout, and Free-Run Rollout

Report these as different tests:

- one-step prediction: best test of local identified dynamics
- segmented local rollout: realistic for local predictors and MPC because state feedback periodically corrects the model
- pure free-run rollout: harsh test of accumulated model error and global drift

Do not claim perfect global tracking from good one-step or segmented local results.

Segmented rollout pattern:

```matlab
if k == 1 || mod(k-1, reset_steps) == 0
    X_roll(:, k) = X_measured(:, k);
end

if k < N
    X_roll(:, k+1) = A * X_roll(:, k) + B * U(:, k) + c;
end
```

### Stability Checks

For a continuous linearized model:

```matlab
poles = pole(sys_lin);
is_stable = all(real(poles) < 0);
```

For a discrete identified model:

```matlab
lambda = eig(A_koop);
is_stable = all(abs(lambda) < 1);
```

When mapping discrete eigenvalues to continuous poles:

```matlab
continuous_poles = log(lambda) / Ts;
```

If unstable identified eigenvalues are clipped, state that stability is partly numerically enforced. Do not present clipped stability as purely discovered from data.

### Frequency-Domain Comparison

Use Bode comparison to evaluate gain and phase by input channel. Interpret regions separately:

- low frequency: DC gain and slow modes
- roll-off/cutoff region: bandwidth and dominant dynamics
- high frequency: fast modes, delays, and phase lag

If DC gain matches but roll-off does not, fit or calibrate over a weighted frequency band instead of only matching DC gain.

Example band-weighted input calibration:

```matlab
omega_fit = logspace(0, 4, 150);
weights = ones(size(omega_fit));
weights(omega_fit <= 10) = 5;
weights(omega_fit > 10 & omega_fit <= 3000) = 2;
W = diag(weights);
```

Explain remaining high-frequency phase mismatch honestly. It can be caused by weak excitation, missing observables, delays, reduction/truncation, or unmodeled fast converter dynamics.

## Koopman/MPC Validation Guidance

When a project contains both an embedded Koopman MPC controller and an offline Koopman validation model, do not assume they are the same artifact.

Check:

- dimensions of `A_K` and `B_K`
- state definition used by the controller
- logged state vector used by validation
- input units and ordering
- whether data is centered around an operating point
- whether the controller outputs are voltage references, duty commands, or normalized multipliers

### Inspect Saved Koopman Models

Use MATLAB batch mode:

```powershell
matlab -batch "cd('D:/path/to/project'); S=load('koopman_model.mat'); whos('-file','koopman_model.mat'); disp(size(S.A_K)); disp(size(S.B_K));"
```

If the embedded model is `9x9` and the validation model is `11` states, treat them as separate artifacts unless they are explicitly reconciled.

### Avoid Mixed Control Coordinates

A controller is inconsistent if it:

- optimizes voltage-like values such as `470..490`
- divides by a constant such as `580`
- clamps the result as a duty cycle
- then feeds a plant port named `Duty multiplier`

This may simulate, but it is difficult to defend. The clean fix is to use one coordinate consistently:

- direct duty-cycle MPC from identification to plant actuation
- or explicit voltage-reference MPC with downstream voltage-reference tracking

Do not change only the controller code. Retrain or rebuild the Koopman model so `B_K`, optimizer variables, logged inputs, and plant-applied commands all mean the same physical quantity.

### Controller Port Cleanup

Remove unused inputs only after proving they are unused in the controller state and observables.

Example:

```matlab
x = [Vgrid; Ibat; Ielz; Ipv; soc];
```

If `solar_V` is not in `x`, not in the lifting map, and not used elsewhere in the function, then it is a dead controller input. After removing it from the function signature, update the Simulink block ports and root wiring, then run a smoke simulation.

### MPC Signal Path Explanation

For each controller output, document:

- controller variable name
- units or normalized range
- delay blocks
- perturbation injection
- saturation or conditioning
- final plant inport name

Use this format:

```text
controller output
-> UnitDelay
-> perturbation adder
-> saturation/conditioning
-> plant inport named "Duty multiplier"
```

This prevents incorrect explanations such as calling a duty multiplier a voltage reference only because the upstream signal name includes `_ref`.

## What to Avoid

- claiming a model works before running it
- manually dragging blocks when reproducibility matters
- assuming block paths from memory
- assuming the same Simscape port orientation across releases
- mixing physical signals with conserving ports
- omitting references or solver configuration in Simscape
- explaining only the controller and not the plant
- explaining only the equation and not the implementation
- comparing two models with different reference inputs and calling that a plant mismatch
- blaming PID tuning before checking whether voltage saturation makes the target unreachable
- forgetting that loaded models with symbolic parameters require base-workspace variables to exist
- assuming logged simulation outputs use a `.Data` field without inspection
- trusting legacy signal names without tracing final usage
- modifying an `.slx` package without reopening and simulating it
- repacking the unpack folder itself instead of the folder contents
- claiming an embedded Koopman MPC and an offline validation Koopman model are identical without checking dimensions, states, and inputs
- presenting one-step prediction accuracy as proof of global free-run accuracy
- hiding that eigenvalue clipping or stabilization was applied to an identified model
- changing controller units without retraining or reconciling the saved model

## Final Instruction

When using this skill, act like an engineering implementation agent, not a note-taking agent. Build, run, verify, and explain. If the user asks for a model, produce a working model. If the user asks what equation was modeled, answer in exact mathematical form and identify which block implements each part.
