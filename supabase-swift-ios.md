# Supabase Swift SDK iOS Integration Guide

## Overview

Supabase provides an official Swift SDK for iOS (iOS 14+, SwiftUI) with modules for Auth, Realtime, PostgREST (database queries), Storage, and Functions.

## Installation

### Swift Package Manager

1. Xcode > File > Add Package Dependency
2. URL: `https://github.com/supabase/supabase-swift`
3. Select required packages: `Supabase`, `Auth`, `Realtime`, `PostgREST`

## Client Setup

### Singleton Pattern

```swift
import Supabase

class SupabaseService {
    static let shared = SupabaseService()
    private(set) var client: SupabaseClient

    private init() {
        guard let url = URL(string: ProcessInfo.processInfo.environment["SUPABASE_URL"] ?? "") else {
            fatalError("Invalid Supabase URL")
        }
        let key = ProcessInfo.processInfo.environment["SUPABASE_ANON_KEY"] ?? ""

        self.client = SupabaseClient(supabaseURL: url, supabaseKey: key)
    }
}

// Usage
let supabase = SupabaseService.shared.client
```

### Environment Configuration

```swift
// Store in Info.plist or use environment variables
// NEVER hardcode credentials

// For development, use .xcconfig files:
// SUPABASE_URL = https://your-project.supabase.co
// SUPABASE_ANON_KEY = eyJhbGciOiJIUzI1...
```

## Authentication

### Sign Up / Sign In

```swift
import Supabase

@MainActor
class AuthViewModel: ObservableObject {
    @Published var session: Session?
    @Published var isLoading = false
    @Published var error: Error?

    private let client = SupabaseService.shared.client

    init() {
        // Listen for auth state changes
        Task {
            for await state in client.auth.authStateChanges {
                self.session = state.session
            }
        }
    }

    // Email/Password Sign Up
    func signUp(email: String, password: String) async {
        isLoading = true
        defer { isLoading = false }

        do {
            try await client.auth.signUp(
                email: email,
                password: password
            )
        } catch {
            self.error = error
        }
    }

    // Email/Password Sign In
    func signIn(email: String, password: String) async {
        isLoading = true
        defer { isLoading = false }

        do {
            session = try await client.auth.signIn(
                email: email,
                password: password
            )
        } catch {
            self.error = error
        }
    }

    // Magic Link
    func signInWithMagicLink(email: String) async {
        do {
            try await client.auth.signInWithOTP(email: email)
        } catch {
            self.error = error
        }
    }

    // Sign Out
    func signOut() async {
        do {
            try await client.auth.signOut()
            session = nil
        } catch {
            self.error = error
        }
    }

    // Current User
    var currentUser: User? {
        session?.user
    }
}
```

### OAuth (Apple Sign In)

```swift
import AuthenticationServices

func signInWithApple(credential: ASAuthorizationAppleIDCredential) async {
    guard let identityToken = credential.identityToken,
          let tokenString = String(data: identityToken, encoding: .utf8) else {
        return
    }

    do {
        session = try await client.auth.signInWithIdToken(
            credentials: .init(
                provider: .apple,
                idToken: tokenString
            )
        )
    } catch {
        self.error = error
    }
}
```

## Database Queries (PostgREST)

### Model Definition

```swift
struct Instrument: Codable, Identifiable, Equatable {
    let id: Int
    var name: String
    var category: String
    let userId: UUID
    let createdAt: Date

    enum CodingKeys: String, CodingKey {
        case id, name, category
        case userId = "user_id"
        case createdAt = "created_at"
    }
}
```

### CRUD Operations

```swift
@MainActor
class InstrumentViewModel: ObservableObject {
    @Published var instruments: [Instrument] = []
    @Published var isLoading = false

    private let client = SupabaseService.shared.client

    // Fetch all
    func fetchInstruments() async {
        isLoading = true
        defer { isLoading = false }

        do {
            instruments = try await client
                .from("instruments")
                .select()
                .execute()
                .value
        } catch {
            print("Fetch error: \(error)")
        }
    }

    // Fetch with filters
    func fetchUserInstruments(userId: UUID) async throws -> [Instrument] {
        return try await client
            .from("instruments")
            .select()
            .eq("user_id", value: userId.uuidString)
            .order("created_at", ascending: false)
            .execute()
            .value
    }

    // Insert
    func createInstrument(name: String, category: String, userId: UUID) async {
        let newInstrument = Instrument(
            id: 0, // Will be assigned by DB
            name: name,
            category: category,
            userId: userId,
            createdAt: Date()
        )

        do {
            let created: Instrument = try await client
                .from("instruments")
                .insert(newInstrument)
                .select()
                .single()
                .execute()
                .value

            instruments.append(created)
        } catch {
            print("Insert error: \(error)")
        }
    }

    // Update
    func updateInstrument(_ instrument: Instrument) async {
        do {
            try await client
                .from("instruments")
                .update(instrument)
                .eq("id", value: instrument.id)
                .execute()

            if let index = instruments.firstIndex(where: { $0.id == instrument.id }) {
                instruments[index] = instrument
            }
        } catch {
            print("Update error: \(error)")
        }
    }

    // Delete
    func deleteInstrument(id: Int) async {
        do {
            try await client
                .from("instruments")
                .delete()
                .eq("id", value: id)
                .execute()

            instruments.removeAll { $0.id == id }
        } catch {
            print("Delete error: \(error)")
        }
    }
}
```

## Realtime Subscriptions

### Setup

```swift
@MainActor
class RealtimeViewModel: ObservableObject {
    @Published var messages: [Message] = []
    private var channel: RealtimeChannel?
    private let client = SupabaseService.shared.client

    func subscribeToMessages(roomId: String) {
        channel = client.channel("room-\(roomId)")

        channel?.on(
            .postgresChanges,
            filter: .init(
                event: .all,
                schema: "public",
                table: "messages",
                filter: "room_id=eq.\(roomId)"
            )
        ) { [weak self] message in
            guard let self = self else { return }

            switch message.eventType {
            case .insert:
                if let newMessage: Message = try? message.decodeRecord() {
                    Task { @MainActor in
                        self.messages.append(newMessage)
                    }
                }
            case .update:
                if let updated: Message = try? message.decodeRecord() {
                    Task { @MainActor in
                        if let index = self.messages.firstIndex(where: { $0.id == updated.id }) {
                            self.messages[index] = updated
                        }
                    }
                }
            case .delete:
                if let oldRecord = message.oldRecord,
                   let id = oldRecord["id"]?.intValue {
                    Task { @MainActor in
                        self.messages.removeAll { $0.id == id }
                    }
                }
            }
        }

        Task {
            await channel?.subscribe()
        }
    }

    func unsubscribe() {
        Task {
            await channel?.unsubscribe()
        }
    }

    deinit {
        unsubscribe()
    }
}
```

## Row Level Security (RLS)

### SQL Policies

```sql
-- Enable RLS
ALTER TABLE instruments ENABLE ROW LEVEL SECURITY;

-- Users can read their own instruments
CREATE POLICY "Users can read own instruments"
ON instruments FOR SELECT
USING (auth.uid() = user_id);

-- Users can insert their own instruments
CREATE POLICY "Users can insert own instruments"
ON instruments FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- Users can update their own instruments
CREATE POLICY "Users can update own instruments"
ON instruments FOR UPDATE
USING (auth.uid() = user_id);

-- Users can delete their own instruments
CREATE POLICY "Users can delete own instruments"
ON instruments FOR DELETE
USING (auth.uid() = user_id);
```

## Offline Support Patterns

### Local Caching with SwiftData

```swift
import SwiftData

@Model
class CachedInstrument {
    @Attribute(.unique) var id: Int
    var name: String
    var category: String
    var userId: UUID
    var createdAt: Date
    var isSynced: Bool = true

    init(from instrument: Instrument) {
        self.id = instrument.id
        self.name = instrument.name
        self.category = instrument.category
        self.userId = instrument.userId
        self.createdAt = instrument.createdAt
    }

    func toInstrument() -> Instrument {
        Instrument(
            id: id,
            name: name,
            category: category,
            userId: userId,
            createdAt: createdAt
        )
    }
}
```

### Network Monitor

```swift
import Network

class NetworkMonitor: ObservableObject {
    static let shared = NetworkMonitor()

    private let monitor = NWPathMonitor()
    private let queue = DispatchQueue(label: "NetworkMonitor")

    @Published var isConnected = true

    private init() {
        monitor.pathUpdateHandler = { [weak self] path in
            DispatchQueue.main.async {
                self?.isConnected = path.status == .satisfied
            }
        }
        monitor.start(queue: queue)
    }
}
```

### Sync Manager

```swift
@MainActor
class SyncManager: ObservableObject {
    @Published var pendingChanges: Int = 0

    private let networkMonitor = NetworkMonitor.shared

    func syncWhenOnline() {
        Task {
            for await isConnected in networkMonitor.$isConnected.values {
                if isConnected && pendingChanges > 0 {
                    await performSync()
                }
            }
        }
    }

    private func performSync() async {
        // Fetch unsynced items from local storage
        // Push to Supabase
        // Mark as synced
    }
}
```

## SwiftUI Integration

### Complete Example

```swift
struct InstrumentListView: View {
    @StateObject private var viewModel = InstrumentViewModel()
    @EnvironmentObject var auth: AuthViewModel

    var body: some View {
        NavigationStack {
            Group {
                if viewModel.isLoading {
                    ProgressView()
                } else if viewModel.instruments.isEmpty {
                    ContentUnavailableView(
                        "No Instruments",
                        systemImage: "music.note",
                        description: Text("Add your first instrument")
                    )
                } else {
                    List {
                        ForEach(viewModel.instruments) { instrument in
                            InstrumentRow(instrument: instrument)
                        }
                        .onDelete { indexSet in
                            Task {
                                for index in indexSet {
                                    await viewModel.deleteInstrument(
                                        id: viewModel.instruments[index].id
                                    )
                                }
                            }
                        }
                    }
                }
            }
            .navigationTitle("Instruments")
            .toolbar {
                Button("Add") {
                    // Show add sheet
                }
            }
            .task {
                await viewModel.fetchInstruments()
            }
            .refreshable {
                await viewModel.fetchInstruments()
            }
        }
    }
}
```

## Resources

- [Supabase Swift SDK](https://github.com/supabase/supabase-swift)
- [Official iOS Quickstart](https://supabase.com/docs/guides/getting-started/quickstarts/ios-swiftui)
- [Auth Documentation](https://supabase.com/docs/guides/auth)
- [Realtime Documentation](https://supabase.com/docs/guides/realtime)
