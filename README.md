# Engineering & Creative Systems Portfolio
**Location:** United States - Remote, Central Time | **GitHub:** [github.com/C-qUR](https://github.com/C-qUR)
**Target Roles:** AI Evaluation & Model QA | QA Automation / SDET | Systems & Developer Tooling

## Featured Project
- **[Hopper Gate & Logic Gate Lab](https://github.com/C-qUR/hopper-gate)** — Downstream verification harness, boundary-enforced architecture (H1–H10), and thermal graded-confidence model (T1–T6) with automated CI/CD integrity gates.

## Trajectory & Methodology Map
| Phase | Domain | Direction | Methods & Architecture | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1. Visual Identity & Rig | 3D Modeling | Custom VRM cyber-Aztec skull avatar & SonnyMask | Blender 5.3, 23 morph targets, 41,736 verts, inertia physics | Articulated VRM & GLB assets |
| 2. Speech & Gaze Tuning | Web 3D & Kinematics | Real-time lip-sync & natural gaze across 16:9 | Three.js, OneEuroFilter, 1.55x head gain, coarticulation | Zero-clipping, NaN-free rig |
| 3. Native Migration | C++20 & DirectX 12 | Native high-performance desktop rendering engine | C++20, DirectX 12, cgltf.h, rig_solver.h, SM 6.0 HLSL PBR | Compiled StretchDX12.exe |
| 4. Verification Gates | Defensive QA | Pre-flight gates to block silent regressions | 15 deterministic audit gates, 14.441 mm tolerance checks | 15/15 gates passed (jitter: 0) |
| 5. AI & Repo Governance | AI Eval & CI/CD | Deterministic integrity & boundary checks (`hopper-gate`) | GitHub Actions CI, static/zero-binary gates, least-privilege | All-green CI on `hopper-gate` |