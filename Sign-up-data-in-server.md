 https://www.boomer.org/ios/sdb/

https://stackoverflow.com/questions/41506461/swift-3-script-does-not-run-php-script-to-insert-data-in-mysql-database


 func createAccountBtnClick(_ sender: Any){

        print("create Account Btn Click")
        
        
            let url = NSURL(string: Configuration.URL_REGISTER) // locahost MAMP - change to point to your database server
            
            var request = URLRequest(url: url! as URL)
            request.httpMethod = "POST"
            
            var dataString = "secretWord=44fdcv8jf3" // starting POST string with a secretWord
            
            // the POST string has entries separated by &
            
            dataString = dataString + "&item1=\(userFirstName.text!)" // add items as name and value
            dataString = dataString + "&item2=\(userLastName.text!)"
            dataString = dataString + "&item3=\(userEmail.text!)"
            dataString = dataString + "&item4=\(userPhoneNumber.text!)"
            dataString = dataString + "&item5=\(userPassword.text!)"
            
            // convert the post string to utf8 format
            
            let dataD = dataString.data(using: .utf8) // convert to utf8 string
            
            do
            {
                
                // the upload task, uploadJob, is defined here
                
                let uploadJob = URLSession.shared.uploadTask(with: request, from: dataD)
                {
                    data, response, error in
                    
                    if error != nil {
                        
                        // display an alert if there is an error inside the DispatchQueue.main.async
                        
                        DispatchQueue.main.async
                            {
                                let alert = UIAlertController(title: "Upload Didn't Work?", message: "Looks like the connection to the server didn't work.  Do you have Internet access?", preferredStyle: .alert)
                                alert.addAction(UIAlertAction(title: "OK", style: .cancel, handler: nil))
                                self.present(alert, animated: true, completion: nil)
                        }
                    }
                    else
                    {
                        if let unwrappedData = data {
                            
                            let returnedData = NSString(data: unwrappedData, encoding: String.Encoding.utf8.rawValue) // Response from web server hosting the database
                            
                            if returnedData == "1" // insert into database worked
                            {
                                
                                // display an alert if no error and database insert worked (return = 1) inside the DispatchQueue.main.async
                                
                                DispatchQueue.main.async
                                    {
                                        let alert = UIAlertController(title: "Upload OK?", message: "Looks like the upload and insert into the database worked.", preferredStyle: .alert)
                                        alert.addAction(UIAlertAction(title: "OK", style: .cancel, handler: nil))
                                        self.present(alert, animated: true, completion: nil)
                                }
                            }
                            else
                            {
                                // display an alert if an error and database insert didn't worked (return != 1) inside the DispatchQueue.main.async
                                
                                DispatchQueue.main.async
                                    {
                                        
                                        let alert = UIAlertController(title: "Upload Didn't Work", message: "Looks like the insert into the database did not worked.", preferredStyle: .alert)
                                        alert.addAction(UIAlertAction(title: "OK", style: .cancel, handler: nil))
                                        self.present(alert, animated: true, completion: nil)
                                }
                            }
                        }
                    }
                }
                uploadJob.resume()
            }
        }
        
       
            func createAccountBtnClick(_ sender: Any)
    {
        print("create Account Btn Click")
        
         //let url = NSURL(string: Configuration.URL_REGISTER)
        
        let request = NSMutableURLRequest(url: NSURL(string: Configuration.URL_REGISTER)! as URL)
        request.httpMethod = "POST"
        let postString = "a=\(userFirstName.text!)&b=\(userPassword.text!)&c=\(userEmail.text!)&d=\(userPhoneNumber.text!)"
        request.httpBody = postString.data(using: String.Encoding.utf8)
        
        let task = URLSession.shared.dataTask(with: request as URLRequest) {
            data, response, error in
            
            if error != nil {
                print("error=\(error)")
                return
            }
            
            print("response = \(response)")
            
            let responseString = NSString(data: data!, encoding: String.Encoding.utf8.rawValue)
            print("responseString = \(responseString)")
        }
        task.resume()
        
        
    }

  
    
////        if (userFirstName.text != "") && (userLastName.text != "") && (userEmail.text != "") && (userPhoneNumber.text != "") && (userPassword.text != "") {
//           if (userEmail.text != "") && (userPassword.text != "") {
//            
//            
//                let requestURL = URL(string: Configuration.URL_REGISTER)
//            
//                //let requestURL = URL(string: URL_ADD_PERSONAGE)
//                
//                //creating NSMutableURLRequest
//                let request = NSMutableURLRequest(url: requestURL! as URL)
//                
//                //setting the method to post
//                request.httpMethod = "POST";
//            
//                let email = userEmail.text
//                let password = userPassword.text
//            
//                let postParameters = "email="+email!+"&password="+password!
//            
//                request.httpBody = postParameters.data(using: String.Encoding.utf8)
//            
//                let task = URLSession.shared.dataTask(with:request as URLRequest){
//                    data, response, error in
//                    
//                    if error != nil{
//                        print("error is ___________ \(error)")
//                        return;
//                    }
//                  
//                    do {
//                       
//                        let myJSON =  try JSONSerialization.jsonObject(with: data!, options: .mutableContainers) as? NSDictionary
//                        print( " MY joson ++++++ \(myJSON!)")
//                        if let parseJSON = myJSON {
//                         
//                            var msg : String!
//                           
//                            msg = parseJSON["message"] as! String?
//                            
//                            print("nnnnnnnnn nnnnn nnn   \(msg)")
//                            
//                        }
//                    } catch {
//                        print(error)
//                    }
//                    
//                }
//                //executing the task
//                task.resume()
//                
//        
//
//            
////           // signUpPostRequest()
////                        let user_id: Int = 0
////                        let firstName = self.userFirstName.text
////            //            let lastName = self.userLastName.text
////            //            let email = self.userEmail.text
////            //            let phone = self.userPhoneNumber.text
////            //            let password = self.userPassword.text
////            
////            var request = URLRequest(url: URL(string: Configuration.URL_REGISTER)!)
////            request.httpMethod = "POST"
////            let postString = "id="+String(user_id)+"&name="+firstName!
////            request.httpBody = postString.data(using: .utf8)
////            let task = URLSession.shared.dataTask(with: request) { data, response, error in
////                guard let data = data, error == nil else {                                                 // check for fundamental networking error
////                    print("error=\(error)")
////                    return
////                }
////                
////                if let httpStatus = response as? HTTPURLResponse, httpStatus.statusCode != 200 {           // check for http errors
////                    print("statusCode should be 200, but is \(httpStatus.statusCode)")
////                    print("response = \(response)")
////                }
////                
////                let responseString = String(data: data, encoding: .utf8)
////                print("responseString = \(responseString)")
////            }
////            task.resume()
////            
//
////            
////            //declare parameter as a dictionary which contains string as key and value combination. considering inputs are valid
////            
////            let parameters = ["user_id": user_id, "first_Name": firstName!, "last_name": lastName!, "email": email!, "phone": phone!, "password": password!] as [String : Any]
////            
////            //create the url with URL
////            
////            let url = URL(string: Configuration.URL_REGISTER)
////            
////            //create the session object
////            let session = URLSession.shared
////            
////            //now create the URLRequest object using the url object
////            var request = URLRequest(url: url!)
////            request.httpMethod = "POST" //set http method as POST
////            
////            do {
////                request.httpBody = try JSONSerialization.data(withJSONObject: parameters, options: .prettyPrinted)   // pass dictionary to nsdata object and set it as request body
////            } catch let error {
////                print(error.localizedDescription)
////            }
////            
////            request.addValue("application/json", forHTTPHeaderField: "Content-Type")
////            request.addValue("application/json", forHTTPHeaderField: "Accept")
////            
////            //create dataTask using the session object to send data to the server
////            let task = session.dataTask(with: request as URLRequest, completionHandler: { data, response, error in
////                
////                guard error == nil else {
////                    return
////                }
////                
////                guard let data = data else {
////                    return
////                }
////                
////                do {
////                    //create json object from data
////                    if let json = try JSONSerialization.jsonObject(with: data, options: .mutableContainers) as? [String: Any] {
////                        print(json)
////                        // handle json...
////                    }
////                } catch let error {
////                    print(error.localizedDescription)
////                }
////            })
////            
////            task.resume()
//            
//            
//            let alertController = UIAlertController(title: "SUCCESSFULL", message: "Thank you for sign up with us", preferredStyle: .alert)
//            
//            let OKAction = UIAlertAction(title: "OK", style: .default) { action in
//                
//            }
//            alertController.addAction(OKAction)
//            self.present(alertController, animated: true, completion: nil)
//           
//            // self.window?.rootViewController?.present(alertController, animated: true, completion: nil)
//            
////            
////          
////            let response:String
////            
////            NetworkRequestAPI.userRegisterData(firstName: firstName!, lastName: lastName!, email: email!, phone: phone!, password: password!) { (response, error) in
////                
////                DispatchQueue.main.async(execute: {
////                    
////                    print("sign up " + response)
////                })
////            }
//            
//            
//            
//            
//            
//        } else {
//            
//      
//            let alertController = UIAlertController(title: "Warning", message: "you must have fill every text", preferredStyle: .alert)
//            
//            let cancelAction = UIAlertAction(title: "Ok", style: .default) { action in
//                
//            }
//            alertController.addAction(cancelAction)
//            
//            
//          present(alertController, animated: true, completion: nil)
//            
//        }
//    
//    }