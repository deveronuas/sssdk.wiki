Methods below will try and refresh the access_token if they receive a 401 response from the server. If the refresh fails, we logout.

## fetchData

Fetches raw data and returns JSON data
```swift
let fetchQuery = "SELECT Id FROM Account"

var body: some View {
  Button{
    do {
      try SSSDK.shared.fetchData(by: Constants.fetchQuery(searchTerm: self.searchTerm)) { data, error in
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

## update

Updates salesforce record using sObject.
```swift
 var fieldUpdates: [String: Any] = [:]
      fieldUpdates["Lab_Reference__c"] = self.labReferenceValue
      let objectName = "Sampling_Point__c"
      do {
        try SSSDK.shared.update(objectName: objectName, objectId: point.id, with: fieldUpdates) { error in
          if let error = error {
            print(error)
          }
        }  
       } catch {
         print(error.localizedDescription)
       }
```

