# SwiftUI Architecture: MVVM vs TCA

## Overview

SwiftUI MVVM is simpler and faster for most iOS apps, leveraging native property wrappers, while TCA (The Composable Architecture) excels in complex, state-heavy apps with superior predictability and testability.

## Comparison Table

| Aspect | MVVM | TCA |
|--------|------|-----|
| **Learning Curve** | ~5 minutes | ~2 hours |
| **Boilerplate** | Low | Very High |
| **Scalability** | Medium | Very High |
| **Testing** | Medium | Excellent |
| **Best For** | Small-medium apps | Large-scale apps |

## MVVM Pattern

### Basic Structure

```swift
// Model
struct User: Identifiable, Codable {
    let id: UUID
    var name: String
    var email: String
}

// ViewModel
@MainActor
class UserViewModel: ObservableObject {
    @Published var user: User?
    @Published var isLoading = false
    @Published var error: Error?

    private let userService: UserServiceProtocol

    init(userService: UserServiceProtocol = UserService()) {
        self.userService = userService
    }

    func fetchUser(id: UUID) async {
        isLoading = true
        defer { isLoading = false }

        do {
            user = try await userService.getUser(id: id)
        } catch {
            self.error = error
        }
    }

    func updateName(_ name: String) async {
        guard var currentUser = user else { return }
        currentUser.name = name

        do {
            user = try await userService.updateUser(currentUser)
        } catch {
            self.error = error
        }
    }
}

// View
struct UserProfileView: View {
    @StateObject private var viewModel = UserViewModel()
    let userId: UUID

    var body: some View {
        Group {
            if viewModel.isLoading {
                ProgressView()
            } else if let user = viewModel.user {
                VStack {
                    Text(user.name)
                    Text(user.email)
                }
            } else if let error = viewModel.error {
                Text("Error: \(error.localizedDescription)")
            }
        }
        .task {
            await viewModel.fetchUser(id: userId)
        }
    }
}
```

### MVVM with Dependency Injection

```swift
// Protocol for testing
protocol UserServiceProtocol {
    func getUser(id: UUID) async throws -> User
    func updateUser(_ user: User) async throws -> User
}

// Mock for testing
class MockUserService: UserServiceProtocol {
    var mockUser: User?
    var shouldFail = false

    func getUser(id: UUID) async throws -> User {
        if shouldFail { throw URLError(.badServerResponse) }
        return mockUser ?? User(id: id, name: "Test", email: "test@example.com")
    }

    func updateUser(_ user: User) async throws -> User {
        if shouldFail { throw URLError(.badServerResponse) }
        return user
    }
}
```

## TCA (The Composable Architecture)

### Basic Structure

```swift
import ComposableArchitecture

// Feature definition
@Reducer
struct UserFeature {
    @ObservableState
    struct State: Equatable {
        var user: User?
        var isLoading = false
        var error: String?
    }

    enum Action {
        case fetchUser(UUID)
        case userResponse(Result<User, Error>)
        case updateName(String)
        case updateResponse(Result<User, Error>)
    }

    @Dependency(\.userClient) var userClient

    var body: some ReducerOf<Self> {
        Reduce { state, action in
            switch action {
            case .fetchUser(let id):
                state.isLoading = true
                state.error = nil
                return .run { send in
                    await send(.userResponse(
                        Result { try await userClient.getUser(id) }
                    ))
                }

            case .userResponse(.success(let user)):
                state.isLoading = false
                state.user = user
                return .none

            case .userResponse(.failure(let error)):
                state.isLoading = false
                state.error = error.localizedDescription
                return .none

            case .updateName(let name):
                guard var user = state.user else { return .none }
                user.name = name
                return .run { send in
                    await send(.updateResponse(
                        Result { try await userClient.updateUser(user) }
                    ))
                }

            case .updateResponse(.success(let user)):
                state.user = user
                return .none

            case .updateResponse(.failure(let error)):
                state.error = error.localizedDescription
                return .none
            }
        }
    }
}

// View with TCA
struct UserProfileView: View {
    let store: StoreOf<UserFeature>
    let userId: UUID

    var body: some View {
        WithViewStore(store, observe: { $0 }) { viewStore in
            Group {
                if viewStore.isLoading {
                    ProgressView()
                } else if let user = viewStore.user {
                    VStack {
                        Text(user.name)
                        Text(user.email)
                    }
                } else if let error = viewStore.error {
                    Text("Error: \(error)")
                }
            }
            .onAppear {
                viewStore.send(.fetchUser(userId))
            }
        }
    }
}
```

### TCA Dependencies

```swift
// Dependency client
struct UserClient {
    var getUser: @Sendable (UUID) async throws -> User
    var updateUser: @Sendable (User) async throws -> User
}

extension UserClient: DependencyKey {
    static let liveValue = UserClient(
        getUser: { id in
            // Real API call
            try await APIClient.shared.get("/users/\(id)")
        },
        updateUser: { user in
            try await APIClient.shared.put("/users/\(user.id)", body: user)
        }
    )

    static let testValue = UserClient(
        getUser: { _ in User(id: UUID(), name: "Test", email: "test@test.com") },
        updateUser: { $0 }
    )
}

extension DependencyValues {
    var userClient: UserClient {
        get { self[UserClient.self] }
        set { self[UserClient.self] = newValue }
    }
}
```

### TCA Testing

```swift
import XCTest
@testable import MyApp
import ComposableArchitecture

@MainActor
final class UserFeatureTests: XCTestCase {
    func testFetchUserSuccess() async {
        let testUser = User(id: UUID(), name: "John", email: "john@test.com")

        let store = TestStore(initialState: UserFeature.State()) {
            UserFeature()
        } withDependencies: {
            $0.userClient.getUser = { _ in testUser }
        }

        await store.send(.fetchUser(testUser.id)) {
            $0.isLoading = true
        }

        await store.receive(.userResponse(.success(testUser))) {
            $0.isLoading = false
            $0.user = testUser
        }
    }

    func testFetchUserFailure() async {
        let store = TestStore(initialState: UserFeature.State()) {
            UserFeature()
        } withDependencies: {
            $0.userClient.getUser = { _ in throw URLError(.badServerResponse) }
        }

        await store.send(.fetchUser(UUID())) {
            $0.isLoading = true
        }

        await store.receive(.userResponse(.failure)) {
            $0.isLoading = false
            $0.error = "The operation couldn't be completed."
        }
    }
}
```

## When to Choose Each

### Choose MVVM When:
- Building prototypes or MVPs
- Small to medium complexity apps
- Team is new to SwiftUI
- Quick development timeline
- Standard CRUD operations

### Choose TCA When:
- Large-scale enterprise apps
- Complex state management needs
- Multiple developers on same features
- Need exhaustive testing
- Time-travel debugging required
- Heavy side effects coordination

## Hybrid Approach

Consider "NiceArchitecture" - MVVM with better testability:

```swift
@MainActor
class UserViewModel: ObservableObject {
    @Published private(set) var state: ViewState

    enum ViewState: Equatable {
        case idle
        case loading
        case loaded(User)
        case error(String)
    }

    private let dependencies: Dependencies

    struct Dependencies {
        let userService: UserServiceProtocol
        let analytics: AnalyticsProtocol
    }

    init(dependencies: Dependencies) {
        self.dependencies = dependencies
        self.state = .idle
    }

    func fetchUser(id: UUID) async {
        state = .loading
        do {
            let user = try await dependencies.userService.getUser(id: id)
            state = .loaded(user)
            dependencies.analytics.track("user_loaded")
        } catch {
            state = .error(error.localizedDescription)
        }
    }
}
```

## Resources

- [Point-Free TCA](https://github.com/pointfreeco/swift-composable-architecture)
- [SwiftUI MVVM Best Practices](https://developer.apple.com/documentation/swiftui)
- [NiceArchitecture](https://steamclock.com/blog/2024/04/nice-architecture)
