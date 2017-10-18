   // best
 let heartBtn: UIButton = {
       
        let btn = UIButton()
btn.setImage(UIImage(named: "heart_white_copy"), for: .normal)
      
        return btn
    }()
    
 func heartBtnClick(){
            print("box Btn click")
            
            if (heartBtn.isSelected == true)
            {
               
                heartBtn.setImage(UIImage(named: "whiteHeartwithRedColorBorderImage"), for: UIControlState.normal)
                heartBtn.isSelected = false
            }
            else
            {
               heartBtn.setImage(UIImage(named: "redheartImage"), for: UIControlState.selected)
                heartBtn.isSelected = true
              
            }
    }
        
************** *****
    func boxBtnClick(){
        print("box Btn click")
        
        if (boxBtn.isSelected == true)
        {
          
            boxBtn.setImage(UIImage(named: "empty_box"), for: UIControlState.normal)
            boxBtn.isSelected = false
        }
        else
        {
            
   
            boxBtn.setImage(UIImage(named: "check_box"), for: UIControlState.selected)
            boxBtn.isSelected = true
        }
    }




// it is ok 2222
    let heartBtn: UIButton = {
       
        let btn = UIButton()
        btn.setImage(UIImage(named: "heart_white_copy"), for: .normal)
        btn.setImage(UIImage(named: "heart_red_copy"), for: .selected)
        return btn
    }()
    func heartBtnClick(_ sender: Any) {
        heartBtn.isSelected = !heartBtn.isSelected
        // toggle the selected property, just a simple BOOL
    }
    ***********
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