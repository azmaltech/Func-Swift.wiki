    // it is ok
    func heartBtnClick(_ sender: Any) {
        heartBtn.isSelected = !heartBtn.isSelected
        // toggle the selected property, just a simple BOOL
    }
    
    //    it is ok
    
    //    func heartBtnClick(_ sender: Any) {
    //        // If checked, uncheck and visa versa
    //        (sender as? UIButton)?.isSelected = !((sender as? UIButton)?.isSelected)!
    //    }
    
    
    //  it is ok
    
    //    func heartBtnClick(sender: AnyObject) {
    //
    //        if let button = sender as? UIButton {
    //            if button.isSelected {
    //                // set deselected
    //                button.isSelected = false
    //            } else {
    //                // set selected
    //                button.isSelected = true
    //            }
    //        }
    //    }