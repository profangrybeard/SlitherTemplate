# Migration: Unity 6.5 · URP · Input System

Companion doc for bringing this template in line with PeggleTemplate. **Slither's migration
is now done** — what follows is the corrected playbook, carrying what Peggle taught plus
what Slither cost, ready to copy into the next template.

Corrections made after running it here, each marked in place below: URP is **not** installed
by the 6.5 upgrade (step 3), the `Temp/UnityLockfile` check does not work (step 1), the
orphan check produced false positives (step 4), and pattern-anchored YAML inserts are unsafe
(step 5).

Full playbook (both templates, side by side):
https://claude.ai/code/artifact/3480539e-c224-4a43-a2ff-c683f936ab6b

> **Status (8 Oct 2026): done, on Unity 6000.6.0f1.** Input is New-only with
> `steerAction` / `restartAction`, TMP `Examples & Extras` and the empty `SampleScene` are
> removed, Build Settings points at `SlitherTemplate_Base.unity`, and the project opens
> with zero console warnings. Stayed on Built-In rendering. The notes below are the
> original plan, kept for reference.
>
> **Update, 30 Dec 2026:** upgraded to Unity 6000.7.1f1 (Unity 6.7 LTS). The URP settings
> from August are removed, since the URP package is not installed here. The project uses
> Built-In rendering. The URP steps below still apply to a template that installs URP.

---

## Where this project stood (before the migration)

**This migration is complete.** Done 25–26 Aug 2026, merged to `main`, play-tested in the
editor. The table below is the before/after; the steps that follow are kept as the playbook
for the next template.

| | Before | After |
|---|---|---|
| Unity | `6000.0.63f1` | `6000.5.9f1` |
| Active Input Handling | `2` (Both) | `1` (New only) |
| Render pipeline | Built-In | URP 17.5.0, **2D renderer** |
| Input System package | `1.16.0` | `1.20.0` |
| URP package | not installed | `17.5.0` — installed by hand, see step 3 |
| TMP `Examples & Extras` | 284 files, 45 legacy `Input.` calls in 4 scripts | removed |
| EventSystem | already `InputSystemUIInputModule` | unchanged ✅ |
| Legacy input call sites | 2 | 0 |
| Build Settings scene | **wrong — `SampleScene.unity`** | `SlitherTemplate_Base.unity` |

Two things were broken independent of the migration: the build scene, and the TMP sample
folder that would block New-only input.

The build scene was worse than a packaging annoyance. `GameManager.RestartGame` calls
`SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex)`, and a scene missing from
the build list reports `buildIndex` **-1**, so restart threw instead of reloading. Check this
early on the next template — it is one line to fix and it silently breaks gameplay.

---

## Legacy input in this project

| File · line | Call | Became |
|---|---|---|
| `Assets/Scripts/Managers/GameManager.cs:182` | `Input.GetKeyDown(KeyCode.R)` | `restartAction.WasPressedThisFrame()` |
| `Assets/Scripts/Player/PlayerSnakeController.cs:48` | `Input.mousePosition` | `steerAction.ReadValue<Vector2>()` |

The snake steers by reading the pointer every frame, so `steerAction` is a **Value** action
bound to `<Mouse>/position`. Restart is a **Button** bound to `<Keyboard>/r`.

Peggle had no restart action — this is the one pattern that is new here.

---

## The migration, in order

**The order matters.** Step 4 must finish before step 5, or the project stops compiling and
you cannot open the editor to fix it.

### 1. Close Unity first

Scenes, prefabs and `ProjectSettings/*.asset` are YAML. Editing them while the editor holds
them open means the editor wins on next save. Script and Markdown edits are safe with Unity
running — it just recompiles.

```bash
tasklist //FI "IMAGENAME eq Unity.exe" | grep Unity.exe
```

Empty output means it is safe. Commit before starting, so every step below is revertible.

> **Do not trust `ls Temp/UnityLockfile`.** On the Slither migration it reported no lockfile
> while five `Unity.exe` processes were live — the editor had the project open the whole
> time. `tasklist` is the check that actually works; the lockfile check will tell you the
> coast is clear when it is not.

Re-check this before **every** batch of YAML edits, not just once at the start. It is normal
to hand the project back for a play-test mid-migration, and it comes back with the editor
running. Anything the editor writes while open — and it does write on open, on play, and on
close — lands on top of your edits.

### 2. Upgrade to Unity 6000.5.9f1

Open in 6.5 and let it convert. All of this is expected in `git status`:

- Package version bumps — on Slither, Input System `1.16.0` → `1.20.0`, ugui `2.0.0` → `2.5.0`
- `com.unity.modules.physicscore2d`, `.adaptiveperformance`, `.vectorgraphics` added
- `com.unity.modules.vr` removed
- New files: `PhysicsCoreProjectSettings2D.asset`, `ProjectAuditorSettings.asset`

The conversion runs headless, which is worth using — it is scriptable and its log is
greppable:

```bash
"/c/Program Files/Unity/Hub/Editor/6000.5.9f1/Editor/Unity.exe" -projectPath "$(pwd -W)" -batchmode -quit -logFile upgrade.log
```

> **URP does NOT arrive on its own.** An earlier draft of this doc claimed the 2D feature set
> pulls in `com.unity.render-pipelines.universal`. It does not. On Unity 6.5,
> `com.unity.feature.2d` resolves to **2.0.2**, whose dependency list is nine 2D packages with
> no URP anywhere. `DefaultVolumeProfile.asset` and
> `UniversalRenderPipelineGlobalSettings.asset` do not appear either — those are created when
> URP is installed, which is step 3, not step 2.

Check what is actually active after the upgrade:

```bash
grep -n "m_CustomRenderPipeline" ProjectSettings/GraphicsSettings.asset
```

`{fileID: 0}` means Built-In. A real guid means URP is live.

### 3. Decide on URP deliberately

Because step 2 does not install URP, this is an **install-or-not** decision, not an
activate-or-not one. Staying on Built-In is a legitimate answer. Only take URP if you want
2D lights — and if you do, use the 2D renderer.

First, check the two traps. Both hit Peggle; neither applied to Slither:

- **Unity's default URP asset is the 3D renderer** (`UniversalRendererData`). A 2D project
  wants `Renderer2DData`, or there is no 2D lighting path at all.
- **Built-In particle materials go magenta.** `Default-Particle` is fileID `10301`.
  `Sprites-Default` (fileID `10754`) still resolves fine under URP.

```bash
grep -rn "fileID: 10301" Assets --include="*.prefab" --include="*.unity"
```

```bash
grep -rn "fileID: 10754" Assets --include="*.prefab" --include="*.unity"
```

The first finds particle materials that will break. The second finds sprites, which are
fine.

#### Installing it

Do not guess the version. The editor ships its own recommendation:

```bash
grep -A3 '"com.unity.render-pipelines.universal"' "/c/Program Files/Unity/Hub/Editor/6000.5.9f1/Editor/Data/Resources/PackageManager/Editor/manifest.json"
```

For `6000.5.9f1` that is **17.5.0**. Add it to `Packages/manifest.json` and let the editor
resolve, then create the assets. Both types are public, so a throwaway editor script beats
clicking through menus — and `Renderer2DData` is the whole point:

```csharp
var rendererData = ScriptableObject.CreateInstance<Renderer2DData>();
AssetDatabase.CreateAsset(rendererData, "Assets/Settings/Renderer2D.asset");

var pipeline = UniversalRenderPipelineAsset.Create(rendererData);
AssetDatabase.CreateAsset(pipeline, "Assets/Settings/UniversalRP.asset");

GraphicsSettings.defaultRenderPipeline = pipeline;
EditorUtility.SetDirty(GraphicsSettings.GetGraphicsSettings());
AssetDatabase.SaveAssets();
```

Run it with `-executeMethod`, then delete the script. Unity drops
`DefaultVolumeProfile.asset` and `UniversalRenderPipelineGlobalSettings.asset` loose in the
`Assets` root; `AssetDatabase.MoveAsset` tidies them into `Assets/Settings/` while preserving
guids, so references survive.

Verify by following the guid chain rather than trusting the log — `GraphicsSettings`
→ `UniversalRP.asset` → `m_RendererDataList[0]` → `Renderer2D.asset` → URP's
`Runtime/2D/Renderer2DData.cs`.

#### URP is installed, not finished

Assigning the pipeline does **not** light anything. Sprites using the built-in
`Sprites/Default` shader keep rendering exactly as before — unlit. Actually using 2D lights
means switching materials to `Sprite-Lit-Default` **and** adding a `Light2D`.

> Do those two together. Lit materials in a scene with no lights render **black**. This is
> also why you should not blindly run Unity's Render Pipeline Converter on a template that
> has no lights yet.

### 4. Delete TextMesh Pro's sample content — BLOCKER

`Assets/TextMesh Pro/Examples & Extras/` is a 284-file folder containing **45 legacy
`Input.` calls, concentrated in 4 scripts** — `CameraController`, `TMP_TextEventHandler`,
`TMP_TextSelector_A`, `TMP_TextSelector_B`. Set Active Input Handling to New-only before
removing it and the whole project stops compiling, including the editor scripts you would
need to change it back.

Confirm nothing real depends on it first:

```bash
find "Assets/TextMesh Pro/Examples & Extras" -name "*.meta" -exec grep -h "^guid:" {} \; | sed "s/guid: //" | sort -u > ex_guids.txt
```

```bash
find Assets -name "*.unity" -o -name "*.prefab" -o -name "*.mat" -o -name "*.asset" | grep -v "Examples & Extras" > outside.txt
```

```bash
while read -r g; do grep -qsF "$g" $(cat outside.txt | tr '\n' ' ') && echo "REFERENCED: $g"; done < ex_guids.txt
```

> Search only files **outside** the folder. Grepping all of `Assets/` — as an earlier draft
> of this doc did — counts the folder's own prefab→material references as hits, so it reports
> false positives on a folder that is genuinely orphaned.

Silence from the last command means nothing references the folder. On Slither that was 0 hits
across 148 guids and 19 outside files. Also confirm no project script names one of its
classes, then remove it:

```bash
rm -rf "Assets/TextMesh Pro/Examples & Extras" "Assets/TextMesh Pro/Examples & Extras.meta"
```

TMP core is untouched — `Fonts`, `Resources`, `Shaders`, `Sprites` all remain, including
`LiberationSans SDF`, which the scene text uses. Confirm that specifically: the font the
scene references must resolve to TMP **core**, not to a copy inside `Examples & Extras`.

This also removes 45 worked examples of the dying API from the folder a curious student
would browse.

### 5. Rewrite the input code

The pattern Peggle settled on: one serialized `InputAction` field per verb. Teaches actions
and bindings, stays readable, needs no `.inputactions` asset or `PlayerInput` component.

```csharp
using UnityEngine.InputSystem;

[SerializeField] private InputAction steerAction;    // Value  · Vector2
[SerializeField] private InputAction restartAction;  // Button

private void OnEnable()  { steerAction.Enable();  restartAction.Enable(); }
private void OnDisable() { steerAction.Disable(); restartAction.Disable(); }

Vector2 pointer = steerAction.ReadValue<Vector2>();
bool restarted  = restartAction.WasPressedThisFrame();
```

> **An action that is never enabled fails silently.** No exception, no console warning —
> input just does nothing. Forgetting `OnEnable()` is the most common way this migration
> looks broken.

Use `OnEnable`/`OnDisable`, not `Start`. `Start` runs once ever; an object disabled and
re-enabled would come back deaf.

Bindings live in the prefab or scene YAML. If hand-authoring rather than clicking through
the Inspector, the shape is:

```yaml
  restartAction:
    m_Name: Restart
    m_Type: 1
    m_ExpectedControlType:
    m_Id: <guid>
    m_Processors:
    m_Interactions:
    m_SingletonActionBindings:
    - m_Name:
      m_Id: <guid>
      m_Path: <Keyboard>/r
      m_Interactions:
      m_Processors:
      m_Groups:
      m_Action: Restart
      m_Flags: 0
    m_Flags: 0
    m_Priority: 0
```

`m_Type` is `0` for Value, `1` for Button, `2` for PassThrough. Add another `- m_Name:`
block under `m_SingletonActionBindings` for a second device — one action with two bindings
is what lets a single line of code serve both mouse and keyboard.

`m_Id` must be a **dashed** guid (`d043d12b-1e5e-4747-89e3-974399177140`). The Input System
writes these with `Guid.NewGuid().ToString()`, which is the `D` format; plain 32-char hex is
not what it expects.

> **Anchor on line numbers, not patterns.** Inserting these blocks after a matched field is
> the obvious approach and it is wrong. On Slither, `spawnAreaMax: {x: 20, y: 15}` appeared
> **twice** — once on `GameManager`, once on `FoodSpawner` — so a pattern-anchored insert
> would have authored the binding into the wrong component. Count matches first, abort if not
> exactly 1, and when inserting at several places work in **descending** line order so
> earlier inserts do not shift later targets.

Verify by loading the scene and reflecting over the deserialized actions, not by re-reading
the file. Compiling proves nothing about whether the YAML parsed into a working action:

```csharp
var f = comp.GetType().GetField("steerAction", BindingFlags.NonPublic | BindingFlags.Instance);
var a = f.GetValue(comp) as InputAction;
Debug.Log(a.name + " " + a.type + " " + a.expectedControlType + " " + a.bindings.Count);
```

On Slither that printed `Steer Value Vector2 1` and `Restart Button Button 1`. Note this
still does not prove input *drives* anything — batchmode cannot press keys, so finish with a
play-test in the editor.

### 6. Switch Active Input Handling to New

Verify nothing legacy survives **first**:

```bash
grep -rn "Input\.\|KeyCode\." Assets --include="*.cs" | grep -v "InputSystem\|InputAction"
```

That must return nothing. Then:

```bash
sed -i "s/^  activeInputHandler: 2\r*$/  activeInputHandler: 1\r/" ProjectSettings/ProjectSettings.asset
```

The values are `0` Old, `1` New only, `2` Both. Unity writes these files with **CRLF**
endings, so match and re-emit the `\r` or the file ends up with one stray LF line.

New-only is the point: pasting `Input.GetKeyDown` from a tutorial now fails to compile
instead of quietly working.

> **Do not name the legacy calls verbatim in comments.** Writing "replaces
> `Input.GetKeyDown`" in a teaching comment is tempting, and it permanently breaks the guard
> grep above — it will report hits forever, so it stops being able to tell you about a real
> regression. Say "the legacy `GetKeyDown`" instead: same pedagogy, guard still works.

### 7. EventSystem — already done here

`SlitherTemplate_Base.unity` already uses `InputSystemUIInputModule`. Nothing to do, but
verify after the upgrade:

```bash
grep -c "4f231c4fb786f3946a6b90b886c48677" Assets/Scenes/SlitherTemplate_Base.unity
```

```bash
grep -c "01614664b831546d2ae94a42149d80ac" Assets/Scenes/SlitherTemplate_Base.unity
```

The first is the old `StandaloneInputModule` and should be `0`. The second is
`InputSystemUIInputModule` and should be `1`.

---

## Audit checklist

Independent of the migration. Every item below was actually wrong in Peggle, and the first
three were confirmed wrong in Slither too — expect them on the next template.

- [x] **Build Settings points at the wrong scene — WAS BROKEN, FIXED.**
      The list named `Assets/Scenes/SampleScene.unity`, an untouched Unity default holding a
      single Main Camera. Also broke restart via `buildIndex` -1, see above.
      Check with `grep "path:" ProjectSettings/EditorBuildSettings.asset`
- [ ] **Debug values left in the scene — CONFIRMED, NOT FIXED.** Scene overrides beat script
      defaults silently. `PlayerSnakeController` ships `moveSpeed = 5f` and
      `rotationSpeed = 200f`; the scene overrides them to `3` and `100`. Students read the
      `.cs` and see numbers the game never uses. Read the serialized values in the scene, not
      the field initialisers.
- [ ] **Orphaned property overrides from deleted script fields — CONFIRMED, NOT FIXED.**
      Slither's scene sets `collisionDistance: 0.4` on `PlayerSnakeController`, which has no
      such field. Peggle's scene carried 50 such overrides — that is how its win condition
      became unreachable. Diff the scene's serialized keys against the script's fields.
- [ ] **Components on the instance instead of the prefab.** Peggle's bucket collider lived
      in the scene, so the prefab was non-functional on its own. Look for non-empty
      `m_AddedComponents:` in scene YAML. *Not checked on Slither.*
- [ ] **Public methods nothing calls.** `grep` each public method name across `Assets/`.
      One hit means only the definition exists, and nothing ever calls it. *Not checked on
      Slither.*
- [ ] **Docs describing files that do not exist.** Four root docs — `README`,
      `SETUP_INSTRUCTIONS`, `QUICKSTART_CHECKLIST`, `IMPLEMENTATION_SUMMARY` — all still call
      `SampleScene` the main game scene, which the build-settings fix made newly wrong.
- [ ] **Deprecation warnings after the upgrade.** 6.5 deprecates
      `FindObjectsByType<T>(FindObjectsSortMode)`; Slither still warns `CS0618` at
      `FoodSpawner.cs:97`. Grep the upgrade log for `warning CS`.
- [ ] **Meta files committed**, new Markdown files included.
- [ ] **Git LFS installed before cloning**, not after.

---

## Reusable from PeggleTemplate

Still outstanding on Slither — none of these have been copied over yet.

| File | Reuse |
|---|---|
| `Assets/Scripts/INPUT_SYSTEM.md` | Copy as-is; swap the action names |
| `README.md` troubleshooting | Two entries: legacy `Input` not compiling, and silent dead input |
| `STUDENT_GUIDE.md` Week 1 | Input moved to Week 1; the rebind experiment works anywhere |
| `CLAUDE.md` tech stack | Record New-only **and why**, so nobody sets it back to Both |

---

## Status

Both the Peggle and Slither migrations these steps describe were **tested in the editor** —
they compiled, ran, and played, hand-authored YAML included. This is a path that has been
walked end to end, twice.

Slither's commits, for reference:

```
75a535d  Migrate to the Input System and switch to New-only input
1b54020  Settings written by the editor on first 6.5 + URP open
ee3aedc  Install URP 17.5.0 and activate the 2D renderer
bb8e295  Upgrade project to Unity 6000.5.9f1
336cd81  Point Build Settings at SlitherTemplate_Base, not SampleScene
```

One commit per step is worth keeping. The Unity upgrade and the URP install each rewrite
project-wide YAML, and separating them is what makes either revertible on its own.

Nothing about either project's actual gameplay has been reviewed — only versions, packages,
render pipeline, input call sites, scenes and build settings. The audit checklist above is
the closest this doc gets, and three of its items are still open on Slither.
