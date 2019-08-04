There are 3 different ways you can check the account balance 

First, you can just get the decimal value of your account's balance like this
     
    decimal bal = Account.GetBalance();
    Console.WriteLine("{0}", bal);

Secondly, if you wish to also get the account's balance with the currency type you can get it through an out string

    decimal bal = Account.GetBalance(out string currency);
    Console.WriteLine("{0} - {1}", bal, currency);

Finally, if you would prefer to get a tuple of the account balance you can

    Account.GetBalance(out Tuple<decimal,string> bal);
    Console.WriteLine("{0} - {1}", bal.Item1, bal.Item2);