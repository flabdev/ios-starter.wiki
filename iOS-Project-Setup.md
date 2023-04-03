To build the iOS project we will be using the MVVM design pattern.

Model — View — ViewModel (MVVM) is the industry-recognized software architecture pattern that overcomes all drawbacks of MVP and MVC design patterns. MVVM suggests separating the data presentation logic(Views or UI) from the core business logic part of the application.

The separate code layers of MVVM are:

Model: This layer is responsible for the abstraction of the data sources. Model and ViewModel work together to get and save the data. View: The purpose of this layer is to inform the ViewModel about the user’s action. This layer observes the ViewModel and does not contain any kind of application logic. **ViewModel: **It exposes those data streams which are relevant to the View. Moreover, it serves as a link between the Model and the View.

Open Xcode and click on create a new Xcode project -> Select platform as iOS, application as App, and hit the next button.
<img width="731" alt="Screenshot 2023-03-14 at 9 11 09 PM" src="https://user-images.githubusercontent.com/1469520/225055657-1aebe591-f58a-4c48-941a-b75f5f8b7ec8.png">

Give the product name which is nothing but the project name. Hit next your project is created.

In this current project, we are using the mock API (https://mocki.io/v1/e93144a0-0c50-4cb4-b13b-f031613fe61e?) which will return a list of card details.

Below is the folder structure

<img width="301" alt="Screenshot 2023-03-15 at 1 56 20 PM" src="https://user-images.githubusercontent.com/1469520/225251178-87c50af5-3c4d-49ed-a4e2-f8140c395a86.png">


**APIServices** 
Consists of API services, APIManager, URLEndpoints

API services

<img width="1203" alt="Screenshot 2023-03-15 at 2 04 51 PM" src="https://user-images.githubusercontent.com/1469520/225252441-f88df9ad-8233-4ac1-86b6-98d1f34cf861.png">

It's a generic API service call for POST and GET 


APIManager

<img width="887" alt="Screenshot 2023-03-15 at 2 08 18 PM" src="https://user-images.githubusercontent.com/1469520/225253345-5cfe5542-2238-4d8e-afdf-0af0cfd3f4a4.png">

Created a sample get method to fetch the card details, where we have used the **UtilitiesManager** method **loadDecoderObject** to decode the response data and parse it in the model object.

URLEndpoints

<img width="793" alt="Screenshot 2023-03-15 at 2 12 01 PM" src="https://user-images.githubusercontent.com/1469520/225254316-a83f3b79-c7e1-4919-9c3c-3cc2e1f60287.png">


We have an Endpoint struct, which has a path and query items. With endpoint extension, we are generating the URL for the app which is a scheme, host, path, and query item. Check the **getCards** variable and how we have constructed the URL in the same way we need to create the other endpoints. If you have parameters or queries param to the URL then you can do like this 

`static func cardSummary(withSymbol symbol: String) -> Self {
       Endpoint(path: "cards/v2/get-summary",queryItems: [URLQueryItem(name: "symbol", value: symbol),
                                                           URLQueryItem(name: "region", value: "US")])`

Extension
All the project-related extensions should be created in this folder. Currently, this folder contains TimeZone, Encodable and DateFormatter extensions created. 

Logger: 

 `// lowest priority - log generally unimportant`
    `func verbose(_ message: @autoclosure () -> String, module: String = "") {`
        `log(level: .verbose, message: message(), module: module)`
    `}`
    
    `// lowest priority - log which help during debugging`
    `func debug(_ message: @autoclosure () -> String, module: String = "") {`
        `log(level: .debug, message: message(), module: module)`
    `}`
    
    `// normal priority - log which you are really interested however they are not an issue or error`
    `func info(_ message: @autoclosure () -> String, module: String = "") {`
        `log(level: .info, message: message(), module: module)`
    `}`
    
    `// high priority - log which may cause big trouble soon`
    `func warning(_ message: @autoclosure () -> String, module: String = "") {`
        `log(level: .warning, message: message(), module: module)`
    `}`
    
    `// highest priority - log which will keep you awake at night`
    `func error(_ message: @autoclosure () -> String, module: String = "") {`
        `log(level: .error, message: message(), module: module)`
    `}`
    
Utilities: All the project-related Utilities should be kept in this folder.

CardsViewModel: All the business login will be perform in ViewModel
<img width="507" alt="Screenshot 2023-04-03 at 12 56 31 PM" src="https://user-images.githubusercontent.com/1469520/229440266-8a8220d0-c0eb-4aa4-9461-bed8ff5e91fb.png">

We have declared the protocol methods to update the ViewController 
`protocol CardsViewModelDelegate {
    func failStatus()
    func refreshData()
}`


var bindViewModelToController : (() -> Void) = {} -> it's a bind view that will update the UI once the data is assigned to 
`private(set) var cardModel: CardModel? {
        didSet {
            self.bindViewModelToController()
        }
    }
    `


