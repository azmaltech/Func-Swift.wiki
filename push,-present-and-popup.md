

// one way
let navigation: UINavigationController = (UIApplication.shared.keyWindow?.rootViewController as? UINavigationController)!

navigation.pushViewController(SignInViewController(), animated: true)



// two way
        let rootViewController = self.window!.rootViewController

        let control = SignInViewController()
        rootViewController?.navigationController?.pushViewController(control, animated: true)




// three way
   _ = navigationController?.popViewController(animated: true)
self.dismiss(animated: true, completion: nil)


// four way
self.dismiss(animated: true, completion: nil)


