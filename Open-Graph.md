### Scrape Open Graph Metadata from URLs
```swift
Client.shared.og(url: URL(string: "https://www.imdb.com/title/tt0117500/")!) { result in
    // An `OGResponse` object would be in the result.
    print(result)  
}
```