        
       // UINavigationBar.appearance().titleTextAttributes = [NSFontAttributeName: UIFont(name: "Arial", size: 30)!]
        
        let screenSize = UIScreen.main.bounds
        let screenWidth = screenSize.width
        
        UINavigationBar.appearance().titleTextAttributes = [NSFontAttributeName: UIFont(name: "Arial", size: screenWidth / 20)!, NSForegroundColorAttributeName: UIColor.white]
        UINavigationBar.appearance().barTintColor =  .orange
        
        //UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
        
    
        
        let backImage = UIImage(named: "arrow_left_white") // ?.withRenderingMode(.alwaysOriginal)
        UINavigationBar.appearance().backIndicatorImage = backImage
        UINavigationBar.appearance().backIndicatorTransitionMaskImage = backImage
        UIBarButtonItem.appearance().setBackButtonTitlePositionAdjustment(UIOffsetMake(0, -80.0), for: .default)
        
        //        UITabBar.appearance().tintColor = UIColor.brown
        //
        //        UITabBarItem.appearance().titlePositionAdjustment = UIOffset(horizontal: 0, vertical: -4)
        
        // UITabBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
        
        
        // select "Info.plist" in "project Navigator" add "View controller-based status bar appearance". Next select "Value" to "NO"
        //application.statusBarStyle = .lightContent