        var categoryNoToScroll = 0
    
        var onceOnly = false
    
       internal override func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
        if !onceOnly {
            let indexToScrollTo = IndexPath(item: categoryNoToScroll, section: 0)
            self.collectionView?.scrollToItem(at: indexToScrollTo, at: .left, animated: false)
            onceOnly = true
        }
       }
