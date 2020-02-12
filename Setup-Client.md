### 1. Setup as a shared Client
```swift
Client.config = .init(apiKey: "<#ApiKey#>", appId: "<#AppId#>")

// Setup a Stream user, when your user was logged in.
Client.shared.setupUser(token: token) { _ in 
    // Do all your requests from here. Reload feeds and etc.
}
```

### 2. More parameters in Client Config
```swift
Client.config = .init(apiKey: "<#ApiKey#>",
                      appId: "<#AppId#>", 
                      baseURL: BaseURL(location: .singapore),
                      callbackQueue: .main,
                      logsEnabled: true)
```