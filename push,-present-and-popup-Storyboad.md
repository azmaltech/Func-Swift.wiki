      // push
   if let homeCon = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: "LogInViewController") as? LogInViewController {
                
                let navigation: UINavigationController = (UIApplication.shared.keyWindow?.rootViewController as? UINavigationController)!

                navigation.pushViewController(homeCon, animated: true)
                
                homeCon.navigationController?.setNavigationBarHidden(false, animated: true)
                
            }


// pressent

      if let viewController = self.storyboard?.instantiateViewController(withIdentifier: "Main") {

                    UIApplication.shared.keyWindow?.rootViewController = viewController
                    self.dismiss(animated: true, completion: nil)
                }