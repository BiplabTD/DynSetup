# Maya Dynamic IK Spline Rigging Tool


A Python UI tool for **Autodesk Maya** that automates setting up real-time **nHair dynamic physics** on joint chains or existing IK Spline setups. Designed for Technical Artists and Riggers to quickly add secondary motion to tails, ears, hair strands, ropes, tentacles, and cloth accessories.

---

## ✨ Key Features

* **Two Flexible Workflows:**
  * **Auto IK Spline (From Joints):** Select a Root and End joint to automatically duplicate the joint chain, generate an exact-fit IK Spline, and drive the original skeleton via Parent Constraints (keeping your bind joints non-destructive).
  * **Existing IK Curve Mode:** Toggle on to attach nHair dynamics directly to an already-rigged IK Spline curve via a BlendShape without breaking your existing rig hierarchy.
* **Zero Joint Popping (Edit-Point Interpolation):** Generates curves using Edit Points (`ep`) rather than Control Vertices (`p`), guaranteeing the IK curve passes through the exact world-space center of every joint—even on sharp or zigzag chains.
* **Automated Outliner Organization:**
  * Creates a hidden `DO_NOT_TOUCH` master group with a centralized `dynamics` folder for `nucleus` and `hairSystem` nodes.
  * Sorts generated curves, IK handles, and driver joints into clean, prefixed sub-groups.
  * Automatically cleans up empty default Maya `hairSystemFollicles` and `hairSystemOutputCurves` groups.
* **Bulletproof & Version-Safe:**
  * Scrubs intermediate `Orig` history shapes from duplicated curves before simulation.
  * Renames both the Follicle transform and shape node cleanly.
* **Multi-Chain Control Wiring:** Adds animator-friendly attributes directly to your chosen control (`enableDynamics`, `startCurveAttract`, `drag`, `turbulence`). Multiple dynamic chains (e.g., Left Ear and Right Ear) can safely be wired to a single control.

---

## 📥 Installation

1. Download **`maya_dynamic_ik_setup.py`** from this repository.
2. Copy the file into your Maya scripts directory:
   * **Windows:** `Documents/maya/<version>/prefs/scripts/`
   * **macOS:** `~/Library/Preferences/Autodesk/maya/<version>/prefs/scripts/`
   * **Linux:** `~/maya/<version>/prefs/scripts/`
3. Launch Maya, open the **Script Editor** (Python tab), and run:
   ```python
   import maya_dynamic_ik_setup
   maya_dynamic_ik_setup.DynamicRigUI()
   ```

---

## 🛠️ How to Use

### Method A: From a Joint Chain (Auto-IK Setup)
1. Ensure **"Use Existing IK Spline Curve"** is **unchecked**.
2. Select the **Root Joint** of your chain (e.g., `tail_01_jnt`) and click **Load Selected**.
3. Select the **End Joint** of your chain (e.g., `tail_06_jnt`) and click **Load Selected**.
4. Select your **Control Curve** (the controller that moves with the character, like a hip or head control) and click **Load Selected**.
5. Click **Create Dynamic Simulation**.

### Method B: From an Existing IK Spline Curve
1. Check **"Use Existing IK Spline Curve"** (the joint fields will automatically disable).
2. Select your existing **IK Spline Curve** and click **Load Selected**.
3. Select your **Control Curve** and click **Load Selected**.
4. Click **Create Dynamic Simulation**.

> **Note:** Remember to set your Maya timeline playback speed to **Play Every Frame** (or use Interactive Playback in the FX menu) so the Nucleus solver evaluates properly!

---

## 🎛️ Generated Control Attributes

The following attributes are automatically added to your selected **Control**:

| Attribute | Type | Range | Description |
| :--- | :--- | :--- | :--- |
| **`Dynamic_Settings`** | Enum | Locked | Visual divider in the Channel Box. |
| **`enableDynamics`** | Int | `0` – `1` | Master toggle (`0` = Off, `1` = Dynamic). Wired via a `multiplyDivide` node to the HairSystem's `simulationMethod`. |
| **`startCurveAttract`** | Float | `0.0` – `1.0` | Controls how strongly the simulated chain tries to hold its original/posed shape (`0` = completely floppy, `1` = rigid). |
| **`drag`** | Float | `0.0` – `1.0` | Adds air resistance to dampen fast whipping/oscillations. |
| **`turbulence`** | Float | `0.0` – `5.0` | Adds subtle procedural wind/noise motion to the simulation. |

---

## ⚙️ Technical Architecture

Under the hood, the tool executes the following rigging pipeline:
1. **Joint Isolation & Constraint:** Duplicates only the target joint chain (`parentOnly=True`) and applies `maintainOffset` Parent Constraints from the duplicate chain back to the original bind joints.
2. **Exact Curve Fitting:** Uses `cmds.curve(ep=...)` to trigger Maya's global curve interpolation solver, ensuring zero joint offset when the `ikSplineSolver` is applied.
3. **nHair Physics & Base Locking:** Duplicates and scrubs the curve, converts it to an nHair dynamic curve (`makeCurvesDynamic`), and locks the follicle's `pointLock` to `Base` so the root follows the rig while the tip swings freely.
4. **BlendShape Driving:** Connects the simulated output curve to the IK Spline curve via a `frontOfChain` BlendShape at weight `1.0`.

---
