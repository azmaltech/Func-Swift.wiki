        func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        
        if(velocity.y>0){
            print("dragging Up");
            textToSpeech(sendText: ttsText)
        }else{
            print("dragging Down");
            textToSpeech(sendText: ttsText)
        }
      }