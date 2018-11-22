     
     override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
   cell.okBtn.addTarget(self, action: #selector(nextPageButtonClicked), for: .touchUpInside)
     }

 // method one
  @objc func  nextPageButtonClicked(_ sender: AnyObject) {
        
        let visibleItems: NSArray = self.collectionView.indexPathsForVisibleItems as NSArray
        
        var minItem: NSIndexPath = visibleItems.object(at: 0) as! NSIndexPath
        for itr in visibleItems {
            
            if minItem.row > (itr as AnyObject).row {
                minItem = itr as! NSIndexPath
            }
        }
        
        let nextItem = NSIndexPath(row: minItem.row + 1, section: 0)
        self.collectionView.scrollToItem(at: nextItem as IndexPath, at: .left, animated: true)
    }


    //  method two
    @objc func arrowRightBtnClick(sender:UIButton!) {

       print("click to go next \n")

        let collectionBounds = self.collectionView?.bounds
        let contentOffset = CGFloat(floor((self.collectionView?.contentOffset.x)! + (collectionBounds?.size.width)!))
        self.moveToFrame(contentOffset: contentOffset)
    }
    func moveToFrame(contentOffset : CGFloat) {
        let frame: CGRect = CGRect(x : contentOffset ,y : (self.collectionView?.contentOffset.y)! ,width : (self.collectionView?.frame.width)!,height : (self.collectionView?.frame.height)!)
        self.collectionView?.scrollRectToVisible(frame, animated: false)
    }
    
