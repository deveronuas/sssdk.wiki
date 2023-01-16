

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
func update() {
      var fieldUpdates: [String: Any] = [:]
      fieldUpdates["sample_data"] = "value"
      let objectName = "your object name"
      let id = "your object id"
      do {
        try SSSDK.shared.update(objectName: objectName, objectId: id, with: fieldUpdates) { error in
          if let error = error {
            print(error)
          }
        }  
       } catch {
         print(error.localizedDescription)
       }
}
```
## insert

Insert record using sObject.
```swift
func insert() {
      var fieldUpdates: [String: Any] = [:]
      fieldUpdates["sample_data"] = "value"
      let objectName = "your object name"
      do {
        try SSSDK.shared.insert(objectName: objectName, with: fieldUpdates) { error in
          if let error = error {
            print(error)
          }
        }  
       } catch {
         print(error.localizedDescription)
       }
}
```
## upsert

Upsert record using sObject.
```swift
func insert() {
      var fieldUpdates: [String: Any] = [:]
      fieldUpdates["sample_data"] = "value"
      let objectName = "your object name"
      let externalIdFieldName = "Account_Number_c"
      let externalIdFieldValue = 123456
      do {
        try SSSDK.shared.upsert(objectName: objectName,
                                with: fieldUpdates,
                                externalIdFieldName: externalIdFieldName,
                                externalIdFieldValue: externalIdFieldValue) { error in
          if let error = error {
            print(error)
          }
        }  
       } catch {
         print(error.localizedDescription)
       }
}
```
## References 
 [Execute a SOQL Query](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/dome_query.htm)

 [Example working with record](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/dome_sobject_create.htm)

 [Insert or Update (Upsert) a Record Using an External ID](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/dome_upsert.htm)