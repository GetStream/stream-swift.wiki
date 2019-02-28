```swift
let user = User(id: "john-doe")

Client.shared.create(user: user) { result in
    if let createdUser = try? result.get() {
        client.currentUser = createdUser
    }
}
```

A common case to get and create the current user with `userId` from `Token`:
```swift
Client.shared.getCurrentUser { result in
    if let error = result.error {
        // Dispatch the error.
    } else {
        // Client.shared.currentUser was updated and not `nil` now.
        // Continue with other requests.
    }
}

// With custom `User` type:
Client.shared.getCurrentUser(typeOf: User.self) { result in /* ... */ }
```

### Adding users
```swift
// create a new user, if the user already exist an error is returned
client.create(user: User(id: "john-doe"), getOrCreate: false) { result in /* ... */ }

// get or create a new user, if the user already exist the user is returned
client.create(user: User(id: "john-doe"), getOrCreate: true) { result in /* ... */ }
```

### Retrieving users
```swift
client.get(userId: "123") { result in /* ... */ }
```

### Removing users
```swift
client.delete(userId: "123") { result in /* ... */ }
```

### Updating users
```swift
client.update(user: User(id: "john-doe")) { result in /* ... */ }
```