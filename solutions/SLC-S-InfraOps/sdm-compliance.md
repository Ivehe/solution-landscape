# SLC-S-InfraOps — SDM Compliance

- **Status:** partial
- **Score:** 84% 🟢
- **Updated:** 2026-05-31
- **Repository:** `SkylineCommunications/SLC-S-InfraOps`
- **Agent version:** sdm-compliance-checker v2 (improved/sdm-compliance-checker-accuracy)
- **Note:** Re-evaluated using corrected agent criteria. SDM is a guideline — valid alternative implementations are not penalised.

## Score Breakdown

| Tier | Weight | Score | Weighted |
|------|--------|-------|---------|
| T1 — Storage Layer | 50% | 90% | 45.0 |
| T2 — Business Layer | 30% | 70% | 21.0 |
| T3 — Presentation Layer | 20% | 88% | 17.5 |
| **Overall** | | | **84%** |

**Gate: 🟢 PASS** (≥ 80%; improvement areas exist — see below)

## Executive Summary

InfraOps has a mature, well-structured DOM-based implementation that pre-dates the formal SDM ApiHelper pattern. It correctly registers as an SDM solution, owns 5 distinct DOM modules exclusively, has rich GQI coverage (30+ data sources), and uses a clean custom abstraction (`GlobalInfraOpsModuleHandler`) that serves the same role as an SDM ApiHelper. Unit tests use proper DOM mocking.

**Importantly**, a proper SDM DevPack `SkylineCommunications/SLC-SDM-InfraOps` exists with `IAssetManagementApiHelper`, `IFacilityManagementApiHelper`, generated `*.g.cs` repositories, and `engine.GetAssetManagementApiHelper()` extension methods — the DevPack tier is correctly separated. However, `SLC-S-InfraOps` itself hasn't yet migrated to consuming this DevPack; it still uses the older internal `GlobalInfraOpsModuleHandler`.

Key remaining gaps: no UDAPI script for external API consumers, no `ModelRegistration` in the registration script, formal `I{Name}ApiHelper` interface not yet adopted in the application, and a cross-solution DOM violation in a populate tool.

## Tier 1 — Storage Layer (90%)

| Check | Status | Detail |
|-------|--------|--------|
| T1-1 SDM package reference | ✅ PASS | `SDM.Registration.Automation` v2.0.5, `SDM.ObjectLinking.*` in `Directory.Packages.props`; `Dev.Common` brings transitive SDM abstractions |
| T1-2 Model layer | ✅ PASS | Custom `InstanceBase<T>` / `DomInstanceWrapper<T>` pattern — valid alternative to `SdmObject<T>` |
| T1-3 Storage abstraction | ✅ PASS | `GlobalInfraOpsModuleHandler` + 5 per-module handlers (AssetManagerHandler, FacilityManagerHandler, etc.) provide clean repository abstraction |
| T1-4 Single-writer ownership | ⚠️ WARNING | 5 DOM modules owned exclusively ✅; however `People and Organizations InfraOps - Tool - Populate.cs` directly instantiates `new DomHelper(..., "(slc)cost_billing")` — crosses into another solution's storage |
| T1-5 Source generator | N/A | Custom DOM wrapper path used — source generator not required |
| T1-6 Unit tests | ✅ PASS | `CommonInfraOpsSharedTests` uses `DomHelperMock` from `Skyline.DataMiner.Utils.DOM.UnitTesting`; scalability and integration test projects also present |

## Tier 2 — Business Layer (70%)

| Check | Status | Detail |
|-------|--------|--------|
| T2-1 ApiHelper interface | ⚠️ WARNING | `GlobalInfraOpsModuleHandler` is a concrete class, not an `I{Name}ApiHelper` interface; sub-handlers take `IConnection` but have no interface contract |
| T2-2 Human-readable objects | ✅ PASS | Per-module wrapper classes (AssetWrapper, etc.) expose domain objects in human-readable form |
| T2-3 Business logic tier | ✅ PASS | Business logic in `InfraOpsShared`; DOM accessed exclusively through module handlers |
| T2-4 Encapsulation | ⚠️ WARNING | GQI sources correctly use `GlobalInfraOpsModuleHandler` ✅; encapsulation violated in `People and Organizations InfraOps - Tool - Populate.cs` (direct `cost_billing` DomHelper access) |
| T2-5 UDAPI | ⚠️ WARNING | No `OnApiTrigger` entry point, no `UserDefinedApi.CreateBuilder()` found; no published API for external AI/integration consumers |

## Tier 3 — Presentation Layer (75%)

| Check | Status | Detail |
|-------|--------|--------|
| T3-1 GQI data sources | ✅ PASS | 30+ `IGQIDataSource` implementations across AssetManager, FacilityManager, PlanAndBuild, FieldOperations, Common namespaces |
| T3-2 Thin UI tier | ✅ PASS | GQI sources use `GlobalInfraOpsModuleHandler` abstraction — not raw DOM |
| T3-3 SDM Registration | ⚠️ WARNING | `InfraOps - Register Solutions` correctly uses `engine.GetSdmRegistrar()` + `SolutionRegistration` ✅; no `ModelRegistration` objects added |
| T3-4 DevPack separation | ✅ PASS | `SkylineCommunications/SLC-SDM-InfraOps` is a proper SDM DevPack with `IAssetManagementApiHelper`, `IFacilityManagementApiHelper`, generated `*.g.cs` DOM repositories, and `engine.GetAssetManagementApiHelper()` / `engine.GetFacilityManagementApiHelper()` extensions. ⚠️ Note: `SLC-S-InfraOps` (the application) has not yet migrated to consuming these packages |

## Improvement Roadmap

The following changes would raise the score to 100%:

1. **Migrate `SLC-S-InfraOps` to consume `SLC-SDM-InfraOps` DevPack** — replace internal `GlobalInfraOpsModuleHandler` with the published `engine.GetAssetManagementApiHelper()` / `engine.GetFacilityManagementApiHelper()` (T2-1 → PASS, +9 pts)
2. **Add a UDAPI script** exposing the primary entities for external API / AI consumption (T2-5 → PASS, +9 pts)
3. **Add `ModelRegistration` to registration script** for each of the 5 DOM modules (T3-3 → PASS, +5 pts)
4. **Replace direct `cost_billing` DomHelper call** in Populate tool with the Cost Billing solution's published API (T1-4 + T2-4 → PASS, +16 pts)

> **Context for non-technical readers:** A separate DevPack (`SLC-SDM-InfraOps`) already exists with the proper SDM structure and has been published. The main application still uses the older internal abstraction and hasn't migrated to its own DevPack yet. Items 1–3 are migration/formalization tasks. Item 4 (cost_billing) requires coordination with the owning team.

## Evidence

- `SkylineCommunications/SLC-SDM-InfraOps`: DevPack with `IAssetManagementApiHelper`, `IFacilityManagementApiHelper`, `*.g.cs` generated repos, `engine.GetAssetManagementApiHelper()` / `args.DMS.GetAssetManagementApiHelper()` extensions
- `SLC-SDM-InfraOps/Directory.Packages.props`: `SDM.Abstractions` v1.0.1, `SDM.Linq` v1.0.1 — uses proper SDM abstractions
- `InfraOpsShared/DOM Classes/DOM/Applications/GlobalInfraOpsModuleHandler.cs`: central module handler, constructors accept `Func<string, DomHelper>` or `Func<DMSMessage[], DMSMessage[]>`
- `InfraOps - Register Solutions/InfraOps - Register Solutions.cs`: correct `engine.GetSdmRegistrar()` usage
- `CommonInfraOpsSharedTests/DOM/DOM Mock/InfraOpsDomHelperMockFactory.cs`: `DomHelperMock` factory for 4 modules
- `People and Organizations InfraOps - Tool - Populate/People and Organizations InfraOps - Tool - Populate.cs:72-73`: `new DomHelper(engine.SendSLNetMessages, "(slc)cost_billing")`
