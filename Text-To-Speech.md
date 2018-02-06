  func textToSpeech(){
        
        
        // var myString = newsTextView.text
        
        let name: String = newsTextView.text
        let endIndex = name.index(name.endIndex, offsetBy: -3)
        let truncated = name.substring(to: endIndex)
        print("truncated  \(truncated)")
        
        
        
        //        let index2 = truncated.range(of: ".", options: .backwards)?.lowerBound
        //        truncated.substring(to: index2!)
        
        
        let index2 = truncated.range(of: ".", options: .backwards)?.lowerBound
        
        let substring3 = index2.map(truncated.substring(to:))
        
        // ok for first coma
        //      //  let index = truncated.index(of: ",")!   // for coma
        //         let index = truncated.index(of: ".")!
        //        let substr = truncated.prefix(upTo: index)
        // let newString = String(truncated.prefix(upTo: index))
        
        let utterance = AVSpeechUtterance(string: titleLabel.text!+". "+substring3!)
        
        // let utterance = AVSpeechUtterance(string: String(substr))
        utterance.voice = AVSpeechSynthesisVoice(language: "en-US")
        // utterance.voice = AVSpeechSynthesisVoice(language: "en-gb") // uk voice boy
        // utterance.rate = 0.2  // voice slow motion
        //utterance.rate = AVSpeechUtteranceMaximumSpeechRate / 4.0
        //utterance.pitchMultiplier = 0.25
        
        synth.speak(utterance)
        
     
    }