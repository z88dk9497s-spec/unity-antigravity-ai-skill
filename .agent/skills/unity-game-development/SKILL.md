---
name: unity-game-development
description: Build, modify, debug, test, and optimize Unity games. Use when working with Unity projects, C# gameplay code, scenes, prefabs, UI Toolkit, UGUI, physics, animation, Addressables, input, multiplayer, editor tools, or Unity performance.
---

# Unity Game Development

Use this skill for Unity game engineering. Preserve existing project conventions and minimize changes outside the requested scope.

## 1. Establish the project

Before editing:

1. Inspect `Assets/`, `Packages/manifest.json`, `ProjectSettings/ProjectVersion.txt`, and the relevant scene/prefab.
2. Detect the Unity version and active render pipeline.
3. Find the root namespace, assembly definitions, package dependencies, input system, and test structure.
4. Identify existing script, prefab, ScriptableObject, and folder naming conventions.
5. Read only files needed for the request.

Prefer existing patterns over introducing a framework or package.

## 2. Implement safely

- Use one responsibility per MonoBehaviour.
- Cache components once and null-check external references.
- Do not use `Find`, `FindObjectOfType`, or string-based asset paths in runtime hot paths.
- Use serialized fields instead of public mutable fields unless a public API is intentional.
- Keep inspectors usable with `[Header]`, `[Tooltip]`, and validation attributes.
- Use `TryGetComponent` and `RequireComponent` when appropriate.
- Keep frame-independent logic in `FixedUpdate` for physics and `Update` for input.
- Scale scene values through serialized fields and avoid magic constants.
- Prefer data-driven `ScriptableObject` definitions for reusable configuration.
- Keep save data plain and versioned.
- Preserve event and lifecycle correctness; unsubscribe listeners in `OnDisable` or `OnDestroy`.
- Avoid creating assets or large serialized changes from runtime code without a deliberate reason.
- Use `UnityEngine.Random.state` only for saveable deterministic random sequences.
- Never silently swallow Unity exceptions.

## 3. Input

- Determine whether the project uses the legacy Input Manager or the Input System package.
- If the project already uses Input System, inspect generated assets or actions and use existing action maps.
- Add reader logic to a central input service for a shared, testable API.
- Normalize movement vectors and use `ReadValue<T>()` with the appropriate type.
- Separate input polling from gameplay effects where practical.
- Add empty, escape, pointer, and rebinding states to UI flows.

## 4. Physics

- Use `Rigidbody` for physics-driven movement, not direct `transform.position` changes.
- Use interpolation for rendered smoothness and realistic fixed-timestep settings.
- Prefer `Rigidbody.MovePosition`/`MoveRotation` for kinematic movement.
- Use `Physics.Raycast`, `SphereCast`, or shape casts instead of repeated overlap checks when appropriate.
- Layer masks and `QueryTriggerInteraction` must be explicit for gameplay casts.
- Do not use `Time.deltaTime` for `FixedUpdate` physics calculations.
- Use `Time.fixedDeltaTime` and verify a cached `Rigidbody`/`Collider` setup.

## 5. UI

- Detect UGUI versus UI Toolkit.
- For UGUI, keep layout, event, and data update responsibilities separate.
- For UI Toolkit, use USS and a structured UXML hierarchy; avoid runtime-generated styles for normal UI.
- Use the existing localization, input navigation, and accessibility patterns.
- Update UI on model changes or in a low-frequency loop rather than every frame.
- Pool or virtualize large scroll/list content.
- Remove debug UI and editor-only behavior from release builds.

## 6. Scene, prefab, and asset work

- Add serialized references rather than relying on scene hierarchy names.
- Prefab variants inherit and isolate intended overrides.
- Keep scenes small and use Addressables or additive scenes for large content.
- Preserve prefab/source ownership when replacing components or assets.
- Use address/label-based loading for Addressables, with release-by-handle lifecycle.
- Never leave instantiation or async loading without cancellation and null checks.

## 7. Testing

Inspect and use existing test assemblies.

- Add Edit Mode tests for pure logic and serialization.
- Add Play Mode tests for lifecycle, physics, input, scene loading, and UI behavior.
- Use NUnit and Unity Test Framework conventions already in the project.
- Keep tests deterministic and avoid real-time sleeps.
- Test one behavior per test.
- Where possible, isolate engine-facing code behind interfaces or injected services.

Run the smallest applicable Unity test selector first, then broaden it if needed.

## 8. Performance

Before optimizing:

1. Establish a measurable baseline.
2. Profile CPU, rendering, memory, and GC allocations.
3. Optimize the measured bottleneck, not every subsystem.

Watch for:

- Per-frame allocations and LINQ in hot paths
- Repeated `GetComponent` calls
- Allocating coroutines or animation updates
- Physics casts without masks or with excessive frequency
- Instantiating or destroying large numbers of objects
- Unreleased Addressables, textures, audio, particles, and event subscriptions
- Excessive `Update` callbacks
- Missing pooling for projectiles, particles, VFX, and UI items
- Unbounded collection growth

Prefer `ObjectPool<T>` or a project pool, `NativeArray`/jobs for proven CPU work, and batching where the pipeline supports it.

## 9. Debugging

Reproduce, isolate, and verify:

1. Record version, platform, scene, reproduction steps, and relevant logs.
2. Check logs and the current frame's call stack.
3. Reproduce on the smallest test scene or in Play Mode.
4. Make one root-cause change and verify the behavior.
5. Run assembly compilation and relevant tests.

Use conditional logs or Unity's context-rich logging rather than output flood.

## 10. Completion checklist

Before finishing:

- [ ] Explain behavior and files changed.
- [ ] Verify assembly errors or test failures are reported accurately.
- [ ] Run the smallest relevant test suite or compile check.
- [ ] Check serialized fields and scene/prefab references.
- [ ] Check input, physics, UI, lifecycle, and platform implications.
- [ ] Remove temporary debug code and avoid unrelated changes.
- [ ] Do not claim Unity Runtime validation unless Unity was available and ran it.
