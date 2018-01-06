@IBAction func btn1Pressed(_ sender: AnyObject) {

    guard let button = sender as? UIButton else { return }

    if !button.isSelected {
        button.isSelected = true
        button.setTitleColor(UIColor.blue, for: UIControlState.normal)
        button.backgroundColor = UIColor.green
    }
    else {
        button.isSelected = false
        button.setTitleColor(UIColor.green, for: UIControlState.normal)
        button.backgroundColor = UIColor.blue
    }
}

https://stackoverflow.com/questions/39635349/toggle-between-select-deselect-uibutton