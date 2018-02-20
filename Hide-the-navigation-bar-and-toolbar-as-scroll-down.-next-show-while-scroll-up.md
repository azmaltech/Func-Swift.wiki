    func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        
        if(velocity.y>0) {
            //Code will work without the animation block.I am using animation block incase if you want to set any delay to it.
            UIView.animate(withDuration: 2.5, delay: 0, options: UIViewAnimationOptions(), animations: {
                self.navigationController?.setNavigationBarHidden(true, animated: true)
                // self.navigationController?.setToolbarHidden(true, animated: true)
             self.tabBarController?.tabBar.isHidden = true
                
                self.tabBarCollectionView.isHidden = true
                
          
                
                print("Hide")
            }, completion: nil)
            
        } else {
            UIView.animate(withDuration: 2.5, delay: 0, options: UIViewAnimationOptions(), animations: {
                self.navigationController?.setNavigationBarHidden(false, animated: true)
                // self.navigationController?.setToolbarHidden(false, animated: true)
              self.tabBarController?.tabBar.isHidden = false
                self.tabBarCollectionView.isHidden = false
                
                
             
                print("Unhide")
            }, completion: nil)
        }
    }

https://stackoverflow.com/questions/40667985/how-to-hide-the-navigation-bar-and-toolbar-as-scroll-down-swift-like-mybridge/40670196