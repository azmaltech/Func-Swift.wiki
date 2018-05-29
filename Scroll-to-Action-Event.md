        func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        
        if(velocity.y>0){
            print("dragging Up");
            textToSpeech(sendText: ttsText)
        }else{
            print("dragging Down");
            textToSpeech(sendText: ttsText)
        }
      }


    func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
        print("drag lastCellForRowAtIndex  \(indexPath.row)")
         print("tts text in down \(ttsText)")
        textToSpeech(sendText: ttsText)
    }