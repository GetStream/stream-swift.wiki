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

## Custom User
You can add custom properties to the `User` with own custom class:

```swift
final class User: GetStream.User {
    private enum CodingKeys: String, CodingKey {
        case name
    }
    
    var name: String
    
    init(id: String, name: String) {
        self.name = name
        super.init(id: id)
    }
    
    required init(from decoder: Decoder) throws {
        let dataContainer = try decoder.container(keyedBy: DataCodingKeys.self)
        let container = try dataContainer.nestedContainer(keyedBy: CodingKeys.self, forKey: .data)
        name = try container.decode(String.self, forKey: .name)
        try super.init(from: decoder)
    }
    
    override func encode(to encoder: Encoder) throws {
        var dataContainer = encoder.container(keyedBy: DataCodingKeys.self)
        var container = dataContainer.nestedContainer(keyedBy: CodingKeys.self, forKey: .data)
        try container.encode(name, forKey: .name)
        try super.encode(to: encoder)
    }
}
```

Here is an example how to use a custom User type:
```swift
let user = User(id: "alice123", name: "Alice")
client.create(user: user) { result in
    // Update the current user in the client.
    Client.shared.currentUser = try? result.get()
    
    // Let's try retrieve details of the created user and use custom properties.
    client.get(typeOf: User.self, userId: "alice123") { result in
        let user = try? result.get() // here the user is a custom User type.
        print(user?.name) // it will print "Alice".
    }
}
```