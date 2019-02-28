```swift
let client = Client(apiKey: "<#ApiKey#>", appId: "<#AppId#>", token: "<#Token#>")
let user = User(id: "john-doe")

client.create(user: user) { result in
    if let createdUser = try? result.get() {
        client.currentUser = createdUser
    }
}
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
