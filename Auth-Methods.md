## configure

Saves configuration data in memory

!! Required To use the SSSDK framework you must configure its params before calling other methods

```swift
let HOST = "your host url"
let REDIRECT_URI = "your redirect uri"
let CLIENT_ID = "your client's id"
let CLIENT_SECRET = "your client's secret"

SSSDK.shared.configure(host: HOST, redirectUri: REDIRECT_URI, clientId: CLIENT_ID, clientSecret: CLIENT_SECRET)
```

## login
Returns login view with the configured host and redirectUri. Most common use case would be to present this page in sheet.

```swift
@State private var launchLoginView = false

var body: some View {
  VStack {
    Button {
      launchLoginView.toggle()
    } label: {
      Text("Login")
    }
    .sheet(isPresented: $launchLoginView) {
      try? SSSDK.shared.loginView()
    }
  }
}
```

## handleAuthRedirect
This method should be called in your app's handler for the auth redirect URI. It will extract the `access_token`, `refresh_token` and save them to keychain. It also uses Salesforce's introspection endpoint to fetch and store the `expiry` of the `access_token` and saves it to keychain.

```swift
ContentView()
  .onOpenURL(perform: { url in
   do {
      try SSSDK.shared.handleAuthRedirect(urlReceived: url) { error in
        if let error = error {
          print(error)
        }
      }
    } catch {
      print(error.localizedDescription)
    }
  })
```

## logout
Revokes access token from salesforce and erases `access_token`, `refresh_token` and `expiry` data from keychain

```swift
var body: some View {
  Button{
    do {
      try SSSDK.shared.logout { error in
        if let error = error {
          print(error.localizedDescription)
        }
      }
    } catch {
      print(error.localizedDescription)
    }
  } label: {
    Text("Logout")
  }.padding(.all)
}
```

## refreshAccessToken
Refreshes the `access_token`, then updates the keychain.
It also uses Salesforce's introspection endpoint to fetch and store the `expiry` of the `access_token` and saves it to keychain.

```swift
var body: some View {
   do {
      try SSSDK.shared.refershAccessToken { error in
        if let error = error {
          print(error)
        }
      }
    } catch {
      print(error.localizedDescription)
    }
```
## isAuthenticated 
This method returns true if user have the access token and refresh token.

```swift 
  var body: some View {
    if SSSDK.shared.isAuthenticated() {
      HomeView()
    } else {
      LoginView()
    }
  }
```

## Reference
[OAuth 2.0 User-Agent Flow for Desktop or Mobile App Integration](https://help.salesforce.com/s/articleView?id=sf.remoteaccess_oauth_user_agent_flow.htm&type=5)

