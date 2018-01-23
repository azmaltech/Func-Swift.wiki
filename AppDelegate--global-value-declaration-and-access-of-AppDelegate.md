
** In AppDelegate

class AppDelegate: UIResponder, UIApplicationDelegate {

var window: UIWindow?
var someValue: Bool?
var someValue2: Int?

** class ViewController and other

var appDelegate=AppDelegate()  //You create a new instance, not get the exist one


//You need to access the exiting AppDelegate

let appDelegate = UIApplication.shared.delegate as! AppDelegate 
 let aVariable = appDelegate.someValue

