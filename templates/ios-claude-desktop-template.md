# WiesbadenAfterDark iOS - Phase-Based Development Guide

> **IMPORTANT:** This supplements CLAUDE.md. All rules in CLAUDE.md remain in effect.

---

## 1. ARCHON-FIRST WORKFLOW (CRITICAL)

**BEFORE any development work:**

1. **Check current tasks:**
   ```
   find_tasks(filter_by="project", filter_value="wiesbaden-after-dark-ios")
   ```

2. **Start task before coding:**
   ```
   manage_task("update", task_id="...", status="doing")
   ```

3. **Research before implementing:**
   ```
   rag_search_knowledge_base(query="SwiftUI [topic]", match_count=5)
   ```

4. **Mark complete when done:**
   ```
   manage_task("update", task_id="...", status="review")
   ```

---

## 2. PROJECT STATUS (~20% Complete)

| Phase | Name | Status | Priority |
|-------|------|--------|----------|
| 0-2 | Discovery/Planning/Setup | 100% | Done |
| 3 | Database Design | 90% | Done |
| 4 | Authentication | 90% | Done |
| 5 | Core UI | 70% | Medium |
| 6-7 | API/State | 60% | **HIGH** |
| 8 | Core Features | 40% | **HIGH** |
| 9 | File Handling | 20% | Medium |
| 10 | Search | 0% | Low |
| 11 | Payments | 0% | Future |
| 13 | Push Notifications | 10% | **HIGH** |
| 18 | Testing | 10% | **HIGH** |
| 19 | Deployment | 30% | Medium |

**Current Focus:** Phases 7, 8, 13, 18

---

## 3. DEVELOPMENT ORDER (Follow This Sequence)

### Sprint 1: State Management (Phase 7)
Migrate existing ViewModels to @Observable pattern per CLAUDE.md rules.

### Sprint 2: Core Features (Phase 8)
Complete in order:
1. Home (venue discovery)
2. Discover (exploration)
3. Events (listings)
4. Profile (user)
5. Wallet (loyalty points)

### Sprint 3: Push Notifications (Phase 13)
1. APNs entitlement setup
2. Device token registration
3. Supabase Realtime subscriptions
4. Local notification handling

### Sprint 4: Testing (Phase 18)
1. Service layer tests (Swift Testing)
2. Mock Supabase client
3. Critical path coverage

---

## 4. MCP TOOLS REFERENCE

### Primary Tools
| Tool | Use For |
|------|---------|
| **XcodeBuildMCP** | Build, test, deploy iOS app |
| **Apple Docs MCP** | SwiftUI/UIKit API reference |
| **Supabase MCP** (supabase-wad) | Database, auth, realtime |
| **GitHub MCP** | PRs, issues |

### XcodeBuildMCP Commands
```
# Build for simulator
build_sim(scheme: "WiesbadenAfterDark", simulatorName: "iPhone 16")

# Run tests
swift_package_test(packagePath: "~/Developer/WiesbadenAfterDark/WiesbadenAfterDarkPackage")

# Launch app
launch_app_sim(bundleId: "com.wiesbaden.afterdark")
```

---

## 5. ARCHON KNOWLEDGE BASE QUERIES

### iOS/SwiftUI Patterns
```
rag_search_knowledge_base(query="SwiftUI Observable state")
rag_search_knowledge_base(query="SwiftUI navigation stack")
rag_search_knowledge_base(query="Swift async await")
```

### Supabase Swift
```
rag_search_knowledge_base(query="Supabase Swift auth")
rag_search_knowledge_base(query="Supabase realtime Swift")
```

### WiesbadenAfterDark Research
```
rag_search_knowledge_base(query="nightlife booking UX")
rag_search_knowledge_base(query="German GDPR compliance")
rag_search_knowledge_base(query="loyalty points gamification")
```

---

## 6. iOS FEATURE TEMPLATE (Phase 8 Pattern)

For each new feature, create in this order:

### Step 1: Model
```swift
// Core/Models/Venue.swift
struct Venue: Codable, Identifiable, Sendable {
    let id: UUID
    let name: String
}
```

### Step 2: Service (actor for thread safety)
```swift
// Core/Services/VenueService.swift
actor VenueService {
    private let client: SupabaseClient

    func fetchVenues() async throws -> [Venue] {
        try await client.from("venues").select().execute().value
    }
}
```

### Step 3: View (NO ViewModel - use @State)
```swift
// Features/Venues/Views/VenueListView.swift
@MainActor
struct VenueListView: View {
    @Environment(VenueService.self) private var venueService
    @State private var venues: [Venue] = []
    @State private var isLoading = true

    var body: some View {
        List(venues) { venue in
            Text(venue.name)
        }
        .task {
            venues = try await venueService.fetchVenues()
            isLoading = false
        }
    }
}
```

### Step 4: Test (Swift Testing)
```swift
// Tests/VenueServiceTests.swift
import Testing
@testable import WiesbadenAfterDarkFeature

@Test func fetchVenuesReturnsData() async throws {
    let service = VenueService(client: MockSupabaseClient())
    let venues = try await service.fetchVenues()
    #expect(!venues.isEmpty)
}
```

---

## 7. PUSH NOTIFICATIONS TEMPLATE (Phase 13)

### Entitlements
```xml
<key>aps-environment</key>
<string>development</string>
```

### Device Token Registration
```swift
@Observable
final class PushService: Sendable {
    func registerToken(_ token: Data) async throws {
        let tokenString = token.map { String(format: "%02x", $0) }.joined()
        try await client.from("device_tokens").upsert([
            "user_id": userId,
            "token": tokenString,
            "platform": "ios"
        ]).execute()
    }
}
```

### Realtime Subscription
```swift
func subscribeToNotifications() async {
    let channel = client.channel("notifications:\(userId)")
    channel.on(.postgresChanges, filter: .init(
        event: .insert,
        schema: "public",
        table: "notifications"
    )) { message in
        // Handle notification
    }
    await channel.subscribe()
}
```

---

## 8. QUALITY GATES (Must Pass)

### Before Every Commit
- [ ] Zero Swift warnings
- [ ] Swift 6.1+ strict concurrency passes
- [ ] All types Sendable where needed
- [ ] No ViewModels (only @Observable services)
- [ ] @MainActor on all UI code
- [ ] .task modifier for async (not Task in onAppear)

### Architecture Rules
- [ ] All code in WiesbadenAfterDarkPackage
- [ ] Models in Core/Models/
- [ ] Services in Core/Services/
- [ ] Views in Features/[Name]/Views/

### Testing Rules
- [ ] Swift Testing framework (not XCTest)
- [ ] Tests pass: `swift_package_test(...)`

---

## 9. EXISTING CLAUDE.md RULES (Summary)

These rules from CLAUDE.md are NON-NEGOTIABLE:

1. **Swift 6.1+** - Modern Swift only
2. **No ViewModels** - Use @Observable + @State + @Environment
3. **Swift Concurrency only** - No GCD, no completion handlers
4. **Swift Testing** - No XCTest
5. **@MainActor for UI** - All view code
6. **Sendable conformance** - Cross-boundary types
7. **Package-first** - All features in WiesbadenAfterDarkPackage
8. **.task modifier** - Never Task {} in onAppear

**See full CLAUDE.md for complete details.**

---

## 10. QUICK START CHECKLIST

When starting a session:

1. [ ] Run `find_tasks()` to see current Archon tasks
2. [ ] Pick highest priority incomplete task
3. [ ] Run `manage_task("update", task_id="...", status="doing")`
4. [ ] Search knowledge base for relevant patterns
5. [ ] Implement following templates above
6. [ ] Run tests: `swift_package_test(...)`
7. [ ] Mark complete: `manage_task("update", ..., status="review")`

---

## File Locations

| What | Path |
|------|------|
| iOS Source | `WiesbadenAfterDarkPackage/Sources/WiesbadenAfterDarkFeature/` |
| Tests | `WiesbadenAfterDarkPackage/Tests/` |
| Models | `Core/Models/` |
| Services | `Core/Services/` |
| Features | `Features/[Name]/Views/` |
| Workspace | `WiesbadenAfterDark.xcworkspace` |
