        
      
    @objc func navMoreBtnClick(){
        print("nav more btn click")
        
        let url = URL(string: "https://itunes.apple.com/us/developer/mohammad-azmal/id1356881276")
        let svc = SFSafariViewController(url: url!)
        present(svc, animated: true, completion: nil)
        
//
//        let urlStr = "https://itunes.apple.com/us/developer/mohammad-azmal/id1356881276"
//
//        if #available(iOS 10.0, *) {
//            UIApplication.shared.open(URL(string: urlStr)!, options: [:], completionHandler: nil)
//
//        } else {
//            UIApplication.shared.openURL(URL(string: urlStr)!)
//        }
        
    }
    
    