### 1. Setup as a shared Client
```swift
Client.config = .init(apiKey: "<#ApiKey#>", appId: "<#AppId#>")

// Setup a Stream user, when your user was logged in.
Client.shared.setupUser(token: token) { _ in 
    // Do all your requests from here. Reload feeds and etc.
}
```

### 2. More parameters
```swift
let client = Client(apiKey: "<#ApiKey#>",
                    appId: "<#AppId#>", 
                    baseURL: BaseURL(location: .singapore),
                    callbackQueue: .main,
                    logsEnabled: true)
```

### 3. Setup as a shared Client with keys from the Bundle
You can put your Stream keys to `Info.plist` of your project:

* `Stream API Key`
* `Stream App Id`
* `Stream Token` _(optional)_

Then you can setup Stream Client with that values:
```swift
if let apiKey = Bundle.main.streamAPIKey, let appId = Bundle.main.streamAppId {
    Client.config = .init(apiKey: apiKey, appId: appId)
}
```
