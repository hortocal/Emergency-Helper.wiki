# Overview

<img width="462" alt="Screenshot 2023-04-20 at 11 22 22 PM" src="https://user-images.githubusercontent.com/77586586/233533382-7810a6d6-d3ff-419f-b9d9-7333086f9b0e.png">

The Emergency Helper application gives users quick access to some of their most-needed resources should they suffer a health emergency while they are outdoors. There are three main features of the Emergency Helper application.

<img width="465" alt="Screenshot 2023-04-20 at 11 22 41 PM" src="https://user-images.githubusercontent.com/77586586/233533426-46020840-c3ca-4005-b830-fd5604f0b5cc.png">

The first feature is the First Aid Booklet which contains information on a variety of first-aid topics that are common on the hiking trail, such as cuts and scrapes, eating something containing poison, or breaking a bone. 

<img width="463" alt="Screenshot 2023-04-20 at 11 26 07 PM" src="https://user-images.githubusercontent.com/77586586/233533831-d445e2b0-a030-49f8-90bc-e5e78a8d277d.png">

As an example of how the First Aid Booklet works, the above picture shows off the cuts/scrapes information. Steps to tend to the wound are laid out in a page format, where the user can simply slide left or right to get to their desired step. This allows all steps to be present within the booklet without overloading the Apple Watch's small screen with information.

<img width="491" alt="Screenshot 2023-04-20 at 11 30 32 PM" src="https://user-images.githubusercontent.com/77586586/233534399-57862b41-3e8b-404e-a4c0-a28b04166481.png">

Next is the Emergency Contacts view. This screen allows users to peruse through their Apple Watch's Contact Store to find which contacts they would like to store as Saved Contacts. When the contact is saved, they are then put into the Saved Contacts list and, when a Saved Contact is tapped, the Watch will confirm that the user wants to place a call and then start the call.

The Saved Contacts list is saved as a simple text file in the device's writeable Documents directory and is loaded upon the Emergency Contacts screen being loaded.

<img width="504" alt="Screenshot 2023-04-20 at 11 37 35 PM" src="https://user-images.githubusercontent.com/77586586/233535177-7b30f6b9-99a2-4115-9c00-5bccc913154e.png">

The actions of saving and calling contacts are both presented to the user as SwiftUI alerts, which allow for quick and easy interaction with the user. 

<img width="464" alt="Screenshot 2023-04-20 at 11 39 54 PM" src="https://user-images.githubusercontent.com/77586586/233535449-49699e07-2d59-4db8-8305-7030e60811f9.png">

Finally, the Nearest Landmarks Screen utilizes the Apple Watch's GPS and Apple's MapKit API to show the user their current location on a map. Originally, this was intended to automatically search for and display directions to and the phone number for the nearest hospital. However, some of Apple's documentation surrounding how WatchKit and MapKit interoperate is sparse, and it was found out toward the end of the project that watchOS is unable to perform actions on Maps. Thus, this screen allows the user to find their current location (in order to describe where they may be if they call emergency services), as well as find nearby landmarks that may prove useful in emergencies.

# Getting Started

<img width="642" alt="Screenshot 2023-04-20 at 11 44 59 PM" src="https://user-images.githubusercontent.com/77586586/233536039-c707dbf2-69ea-493c-beeb-f86c2c8544c4.png">

You will firstly need access to a Mac. Assuming that you do, you will need to make sure that you have installed Xcode. You can find the [latest version at Apple's website](https://developer.apple.com/xcode/), or by searching the Mac App Store for "Xcode". We built Emergency Helper using Xcode version 14.3, though updates to Xcode come with the newest versions of iOS, and so whatever is the newest version should work just fine.

You will want to prepare ahead of time for this coding tutorial: if you do already not have Xcode installed on your Mac, plan for at least 3 hours before it will be done installing. It's a large download, but it also installs many command line tools and typically takes a very long time.

Once you have Xcode installed, be sure to open it up and, on the screen that pops up for you, check the box for watchOS so you can develop for the Apple Watch.

<img width="1512" alt="Screenshot 2023-04-21 at 1 18 01 PM" src="https://user-images.githubusercontent.com/77586586/233696838-633a7d35-4b8f-4b92-8060-fcce3c7fc908.png">

You will then want to create a new project. Xcode will either prompt you to create a new project, or you can go to File>New>Project... and then you will be taken to the above screen. 

<img width="1468" alt="Screenshot 2023-04-21 at 1 25 49 PM" src="https://user-images.githubusercontent.com/77586586/233698081-3b5e22ab-e3b1-4ab0-a3b7-494fe4e21e57.png">

From there, you will be prompted to enter a Product Name and to choose some options. Emergency Helper runs as a Watch-only App, so select that option, click Next, and then Xcode will prompt you to choose the directory in which you want to store your project files. Once you click create, the project will be created, and you will be brought to Xcode's code-editing view, which looks like the screen below. 

<img width="1860" alt="Screenshot 2023-04-21 at 1 27 37 PM" src="https://user-images.githubusercontent.com/77586586/233698415-7bd07ccd-c806-4375-969c-91329284c99a.png">

You will also want to download the [SF Symbols](https://developer.apple.com/sf-symbols/) application, which gives you access to Apple's system icons.

# Coding Instructions

## Necessary Imports
```swift
import SwiftUI
import MapKit
import CoreLocation
import Contacts
```

To start coding the Emergency Helper application, you will need to import the four packages above. These are directly included with Swift and Xcode, so you don't have to worry about downloading any additional packages -- just be sure to import them at the top of your ContentView.swift file.

## Explanation of SwiftUI View Structs

```swift
struct ContentView: View {
    var body: some View {
        NavigationView {
            List {
                NavigationLink(destination: BookView()) {
                    FirstAidCellView()
                }
                NavigationLink(destination: EmergencyContactsView()) {
                    EmergencyContactsCellView()
                }
                NavigationLink(destination: NearestHospitalView()) {
                    NearestHospitalCellView()
                }
            }
        }
        .padding(EdgeInsets(top: 0, leading: 0, bottom: 0, trailing: 0))
    }
}
```

Each of the Views in the Emergency Helper application are SwiftUI Views, which means that they are Structs of type View. The only requirement for each of these Views to conform to View is the 

```swift
var body : some View
```
variable. As you can see, the ContentView holds all of our Navigation Links, which comprise the main screen of the Emergency Helper application. A Navigation Link draws a button-like structure on the screen and takes a `destination` parameter (of type View), as well as an optional design for the Navigation Link as well. We will explain these things below.

**All of the code in this coding tutorial is contained within the ContentView.swift file.**

## Navigation Cell Link View

```swift
struct FirstAidCellView: View {
    var body: some View {
        VStack(alignment: .leading, spacing: 15) {
            HStack(alignment: .center) {
                Image(systemName: "text.book.closed").resizable().aspectRatio(contentMode: .fit).foregroundColor(.red)
                Spacer()
                Text("Open First Aid Booklet")
                Spacer()
                Image(systemName: "arrow.right")
            }
        }
    }
}
```
To keep the design of our Navigation Links uniform, we created a CellView for each of the buttons. Much like the other Views that we have worked with so far, we just need to define what `Body` is. For each of our cells, this contains a `VStack` and an `HStack` that contains two Image Views, Text, and Spacers in between them all. Image Views can take the name of an SF Symbol from the application we downloaded earlier, and you can set whether or not it needs to be resizable (in addition to many other parameters).

## Cuts & Scrapes View

The Cuts & Scrapes View will help explain how each of the First Aid Booklet's steps pages work.

```swift
struct CutsView: View {
    var body: some View {
            TabView {
                Text("Step 1: Wash your hands.").fontWeight(Font.Weight.bold)
                Text("Step 2: Stop the bleeding.").fontWeight(Font.Weight.bold)
                Text("Step 3: Clean the cut/scrape.").fontWeight(Font.Weight.bold)
                Text("Step 4: Put antibiotic cream or petroleum jelly on (if available).").fontWeight(Font.Weight.bold)
                Text("Step 5: Cover the cut/scrape with something clean, if necessary.").fontWeight(Font.Weight.bold)
                Text("Step 6: If covered, change the covering daily.").fontWeight(Font.Weight.bold)
                Text("Step 7: If the cut seems infected, seek medical attention as soon as possible.").fontWeight(Font.Weight.bold)
                // https://www.mayoclinic.org/first-aid/first-aid-cuts/basics/art-20056711
                Text("All information found from the Mayo Clinic. Thank you!")
            }
            .tabViewStyle(PageTabViewStyle())
        }
}
```
The Cuts View's body variable includes a TabView, which allows us to automatically separate the various Views we put inside of it. As you can see from the code snippet above, each of the pages in the Cuts & Scrapes View is a Text View that contains one step. We want the users to be able to swipe back and forth between steps, and so we attach a modifier to the end of the TabView block that defines the style as a PageTabViewStyle() -- this draws the pages automatically for us, and then the booklet is done. The other Views in the First Aid Booklet -- Poisoning View and Broken Bones View -- follow the same pattern that is shown in the code snippet above.

## Map View

```swift
struct NearestHospitalView: View {
    // originates to GVSU's Allendale Campus
    @State private var region = MKCoordinateRegion(center: CLLocationCoordinate2D(latitude: 42.96467, longitude: -85.88889), span: MKCoordinateSpan(latitudeDelta: 0.05, longitudeDelta: 0.05))

    
    var body: some View {
        Map(coordinateRegion: $region, showsUserLocation: true, userTrackingMode: .constant(.follow))
            .frame(width: 400, height: 300)
    }
}
```
Swift includes a MapKit API that allows us to utilize an Apple device's GPS in coordination with Apple Maps. Because the Apple Watch is unable to fetch results through this API, our original plan of finding the nearest hospital and navigating the user to it was not possible. However, this screen can still be useful for someone who finds themselves in an emergency situation -- they can describe their location to emergency services in an effort to expedite their rescue.

The `@State` variable `region` allows us to originate the map at a particular region -- in this case, we chose GVSU's Allendale Campus. This `region` variable is necessary to pass along to the `Map` constructor in the `body` variable, but since we are tracking the user's location, this will get overwritten for wherever the user currently is. The `.frame` modifier at the end of the `Map` constructor allows us to define how large the map should be, and so this MapView will sit nicely within the Apple Watch's limited screen size.

## Emergency Contacts View

The Emergency Contacts View is the most complicated of all the Views in the Emergency Helper application, so we will cover it last. Keep in mind that all code snippets shown in this section will be written within a SwiftUI struct, so start by adding this to the ContentView.swift file:

```swift
struct EmergencyContactsView: View {

}
```

There will be some errors, but we will continue adding things to this View step-by-step and they will eventually go away.

### Grabbing the writeable Documents Directory URL

```swift
func getDocumentsDirectory() -> URL {
        do {
            return try FileManager.default.url(for: .documentDirectory, in: .userDomainMask, appropriateFor: nil, create: true)
        } catch {
            print(error.localizedDescription)
        }
        return URL.init(string: "")!
    }
```

Unlike other programming languages, Swift does not allow the programmer to write to files within the project directory (this is known as a Bundle, and files within it are read-only). As such, we must first grab the URL for the writeable Documents Directory so that we are able to write to a file and keep Saved Contacts persistent through app launches. The above code snippet simply returns the URL given to us by the FileManager object, which searches for the user's documents. We will use this later.

### Grabbing all of a user's contacts

```swift
func getContacts() -> [CNContact] {
        let contacts = CNContactStore()
        var allContacts: [CNContact] = []
        let keysToFetch = [CNContactGivenNameKey, CNContactFamilyNameKey, CNContactPhoneNumbersKey] as! [any CNKeyDescriptor]
        do {
            try allContacts = contacts.unifiedContacts(matching: NSPredicate(value: true), keysToFetch: keysToFetch)
        } catch {
            print("error")
        }
        return allContacts
    }
```
The `getContacts()` function returns an array of all of the user's contacts. In Swift, contacts are stored as CNContacts and allows us to extract all of a contact's information. We initialize a CNContactStore() object and an empty array of type CNContact, and then make a `keysToFetch` variable to let the CNContactStore object know which pieces of information we're interested in -- in this case, being the first and last names and the contact's phone number. The function closes by returning either an empty array if the user has no contacts (sad) or an array that contains all contacts.

### Variables

```swift
var allContacts : [CNContact] {
        return getContacts()
    }
    
    @State var showsSaveAlert = false
    @State var showsCallAlert = false
    @State var saveContactLabel:String = ""
    @State var saveContactToWrite:String = ""
    @State var callContactLabel:String = ""
    @State var callContactNumber:String = ""
    
    var path : URL {
        if !FileManager.default.fileExists(atPath: getDocumentsDirectory().appendingPathComponent("contacts").appendingPathExtension("txt").path) {
            do {
                try "empty".write(to: getDocumentsDirectory().appendingPathComponent("contacts").appendingPathExtension("txt"), atomically: true, encoding: .utf8)
            } catch {
                print(error.localizedDescription)
            }
        }
        return getDocumentsDirectory().appendingPathComponent("contacts").appendingPathExtension("txt")
    }
    
    var savedContacts : [String] {
        var array : [String] = []
        do {
            try array = String(contentsOf: path).components(separatedBy: .newlines)
            if array.count == 1 && array[0] == "empty" {
                array = []
            }
        } catch {
            print(error.localizedDescription)
        }
        return array
    }
```

SwiftUI structs do not allow referencing of non-computed variables throughout the struct. Because of this, variables must either have a computed value assigned to them, or we must wrap them with some kind of wrapper, commonly `@State` or `@Binding`. 

The above code snippet shows how we can define all of the variables we will need to use throughout the Emergency Contacts View.  `allContacts` is assigned the value that is returned by the `getContacts()` method. We then have 6 `@State` variables, which get updated inside the `body` variable later on. `@State` variables need an initial value, so we set the Booleans to false and the Strings to empty.

`path` is a computed variable that holds the URL to the documents directory, and a new file called `contacts.txt` where we can write new Saved Contacts to so we have access between app restarts. We first check with the FileManager object to see if the file exists; if not, we write a new one with "empty" and set `path` to that URL, or simply to the URL for the `contacts.txt` file that already exists.

`savedContacts` then parses through the `contacts.txt` file to find which contacts have already been saved by creating an array of all lines in the file that are separated by newlines. We read that in and then check to see what is included in the file. If it only contains "empty", we set `savedContacts` to empty -- this prevents the EmergencyContactsView from rendering empty cells in the Saved Contacts list. Otherwise, we set `savedContacts` to the array that splitting the file by newline returns to us.

### EmergencyContactsView body 

```swift
var body: some View {
        List {
            Section("Saved Contacts") {
                ForEach(savedContacts.indices, id: \.self) {
                    if !(savedContacts[$0] == "empty" || savedContacts[$0] == ""){
                        let callContactArray = savedContacts[$0].components(separatedBy: " ")
                        Text(savedContacts[$0]).onTapGesture {
                            self.showsCallAlert = true
                            self.callContactLabel = callContactArray[0] + " " + callContactArray[1]
                            self.callContactNumber = callContactArray[2]
                        }
                    }
                }
            }.alert("Call \(callContactLabel) at \(callContactNumber)? [Not production ready for purposes of demonstration.]", isPresented: $showsCallAlert) {
                Button("Call!", role: .none) {
                    print("Calling...")
                }
            }
            
            Section("Other Contacts") {
                ForEach(allContacts.indices, id: \.self) {
                    let int = $0
                    Text("\(allContacts[$0].givenName) \(allContacts[$0].familyName)").onTapGesture {
                        self.showsSaveAlert = true
                        self.saveContactLabel = "\(allContacts[int].givenName) \(allContacts[int].familyName)"
                        self.saveContactToWrite = "\(allContacts[int].givenName) \(allContacts[int].familyName) \(allContacts[int].phoneNumbers[0].value.stringValue)\n"
                    }
                }
            }.alert("Add \(saveContactLabel) to Saved Contacts?", isPresented: $showsSaveAlert) {
                Button("Save", role: .none) {
                    do {
                        var writeArray = savedContacts
                        writeArray.append(saveContactToWrite)
                        let writeData = writeArray.joined(separator: "\n")
                        try writeData.write(toFile: path.path, atomically: true, encoding: .utf8)
                    } catch {
                        print(error.localizedDescription)
                    }
                }
            }
        }
    }
```

Finally, we come to the meat of the EmregencyContactsView: the `body` variable. We make a `List` view, and within the list we make two `Section`s, one for Saved Contacts and one for Other Contacts. We use the `ForEach`loop in the Saved Contacts section to iterate through the indices of the `savedContacts` array, and populate a new Text View for each one. Each also has an `onTapGesture` listener that allows the user to bring up the information of the tapped contact through SwiftUI's `.alert` system, found at the bottom of the `Section` code block. The alert has a message where we bring in the information from the tapped contact, and also allow the button to "call" the contact.

The Other Contacts `Section` works largely in the same way -- we still use a `ForEach` loop, only this time we iterate through the `allContacts` array. The `onTapGesture` here saves all of the selected contact's information, which we then use in the `alert` at the bottom of the Other contacts `Section` to try writing to the `contacts.txt` file that we found earlier. This `alert` creates a copy of the savedContacts array (instance variables at the struct level are immutable) and then we append the new saved contact to it, and write the entire array back to the file so that we can use it to automatically redraw the Saved Contacts list, as well as reload saved contacts for later app launches. 

# Discussion & Conclusion

The Emergency Helper application was a lot of fun to write through this semester, and gave us a great opportunity to learn more about some other Swift features. This project utilized WatchKit, MapKit, CoreLocation, Contacts, and SwiftUI to come up with a clever solution to problems that may face those who spend time outdoors -- and away from their phones. 

If we were to do it again in the future, we would utilize a ViewModel structure to keep the Views relatively self-contained. We aren't retrieving any asynchronous information, so it is not too complicated to keep all the logic in the view -- but it would certainly keep the code looking nicer, and it would be easier to add features in the future with this architecture of programming.

We would also refrain from using MapKit with the Apple Watch and WatchKit. As stated in the tutorial, WatchKit/watchOS and MapKit are not fully interoperable in the way that iOS and MapKit are, and because of this, we were unable to make any automatic searches for and start navigating to the user's nearest hospital. There are third-party APIs that we could use in the future -- notably Google Maps -- that could give us this functionality. 

## GitHub Repository

All of the code that we have written for the Emergency Helper application is available [here](https://github.com/hortocal/Emergency-Helper).

## Suggestions

If you would like to work on making your own version of Emergency Helper, we would suggest looking at the [Helpful References](#Helpful-References) section. This section includes various Stack Overflow and Apple Developer Forums threads, as well as various tutorials for some of the features used in this application.

# Helpful References

* Writing to file in Swift to save Contacts - [[1](https://developer.apple.com/forums/thread/88592), [2](https://stackoverflow.com/questions/24181699/how-to-check-if-a-file-exists-in-the-documents-directory-in-swift), [3](https://stackoverflow.com/questions/40138827/filemanager-says-file-doesnt-exist-when-it-does)] 

* Using CNContactStore to grab all of user's contacts - [[1](https://developer.apple.com/documentation/contacts), [2](https://stackoverflow.com/questions/33973574/fetching-all-contacts-in-ios-swift)]

* Center Map on User's Current GPS Coordinates - [[1](https://codewithchris.com/swiftui/swiftui-corelocation/), [2](https://stackoverflow.com/questions/25296691/get-users-current-location-coordinates)]

* And show the Map View within another View - [[1](https://www.hackingwithswift.com/quick-start/swiftui/how-to-show-a-map-view)]

Also some helpful documentation and general Swift programming language tutorials:

* [Apple Documentation](https://developer.apple.com/documentation/)

* [Swift.org](https://www.swift.org/)

* [Hacking With Swift](https://www.hackingwithswift.com/)