Everything you do with NSUserDefaults is to store settings and retrieve them. You would store what theme your user is using in them.

So do something like this when changing your themes (in your previous question you were already doing something like this):

let defaults = UserDefaults.standard

// Do something like this when using changing your theme to dark mode.

defaults.set(true, "darkModeEnabled")

// Do something like this when changing your theme to your standard one

defaults.set(false, "darkModeEnabled")
In the viewWillAppear of your themable view controllers, you just check the value of the key you specified in UserDefaults.

/// Check if the user is using dark mode in viewDidLoad.

override func viewWillAppear() {

    super.viewDidLoad()

    let darkModeEnabled = defaults.bool(forKey: "darkModeEnabled")

    if darkModeEnabled {

        // Apply your dark theme
    } else {

        // Apply your normal theme.
    }
}


This way your app your view will controllers will have the right theme upon loading, and the user will see the right one when loading the app.

Recommended reading: UserDefaults

As an aside note, the tutorial series you are following on YouTube is clearly not good enough for beginners, as it can be evidenced by the fact it mentions UserDefaults and even uses them but apparently never tells you how to use them. You should just get a good book on iOS development instead.

https://stackoverflow.com/questions/47622052/adding-user-defaults-to-dark-mode