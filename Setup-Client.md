### 1. Setup as a shared Client
It's the most common case.
```swift
Client.config = .init(apiKey: "<#ApiKey#>", appId: "<#AppId#>", token: "<#Token#>")

// Setup a Stream current user with the userId from the Token.
Client.shared.createCurrentUser() { _ in 
    // Do all your requests from here. Reload feeds and etc.
}
```

### 2. Basic setup
```swift
let client = Client(apiKey: "<#ApiKey#>", appId: "<#AppId#>", token: "<#Token#>")
```
You have to store `client` variable somewhere to avoid deallocating of it.

### 3. More parameters
```swift
let client = Client(apiKey: "<#ApiKey#>",
                    appId: "<#AppId#>", 
                    token: "<#Token#>",
                    baseURL: BaseURL(location: .singapore),
                    callbackQueue: .global(),
                    logsEnabled: true)
```

### 4. Setup as a shared Client with keys from the Bundle
Needs to add next keys to the `Info.plist` of your project:

* Stream API Key
* Stream App Id
* Stream Token _(optional)_

```swift
Bundle.main.setupStreamClient()
```

If your app is getting Token from your backend you can set it as a parameter:
```swift
Bundle.main.setupStreamClient(token: "<#Token#>")
```

If you want to setup more parameters with stored keys in the Bundle you can make it with a setup block:

```swift
Bundle.main.setupStreamClient {
    Client.config = .init(apiKey: $0, appId: $1, token: $2, logsEnabled: true)
}
```