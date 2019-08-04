First, you need to add the namespaces

    using ClickATel;
    using ClickATel.Models;
    using ClickATel.Models.Results;

Then you need to configure your API key
    
    Authenticate.ApiKey = "yPOa9GfGSIGqWj8RVskJ2w==";

Next, you need to configure the country code

    Settings.CountryCode = 1;

If you are using a two-way integration you also need to specify a default from number. 

    Settings.DefaultFromNumber = "19702817674";

Finally, if you wish to check your API key and make sure it works call 
  
    Authenticate.Test_Login(true);

However, if you do **not** want the `Test_Login` method to throw an error you can call it like so
   
    bool LoginWorked = Authenticate.Test_Login();
    
    if(LoginWorked)
    {
        Console.WriteLine("Login sucessful!");
    }
    else
    {
        Console.WriteLine("Bad API KEY");
    }
