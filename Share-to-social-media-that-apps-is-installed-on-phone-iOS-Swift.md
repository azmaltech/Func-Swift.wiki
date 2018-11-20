    @objc func shareAppBtnAction(sender: UIButton) {
        let textToShare = "English for Kids - Kids Games is awesome!  Check out this App about it!"

        if let myWebsite = NSURL(string: "http://itunes.com/apps/english-for-kids-to-pronounce/id1392384134") {
            let objectsToShare = [textToShare, myWebsite] as [Any]
            let activityVC = UIActivityViewController(activityItems: objectsToShare, applicationActivities: nil)

            activityVC.popoverPresentationController?.sourceView = sender
            self.present(activityVC, animated: true, completion: nil)
        }
    }
