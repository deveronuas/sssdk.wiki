Methods below will try and refresh the access_token if they receive a 401 response from the server. If the refresh fails, we logout.

## fetchData

Fetches raw data and returns JSON data
```swift
let fetchQuery = "SELECT Id FROM Account"

var body: some View {
  Button{
    do {
      try SSSDK.shared.fetchData(by: fetchQuery) { data in
        guard let data = data else { return }
        print(String(decoding: data, as: UTF8.self))
      }
    } catch {
      print(error.localizedDescription)
    }
  } label: {
    Text("Fetch Accounts")
  }.padding(.all)
}
```