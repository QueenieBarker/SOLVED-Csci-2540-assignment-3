Download Link: https://assignmentchef.com/product/SOLVED-Csci-2540-assignment-3

<p>For this assignment, you will be writing four classes, including Account, CheckingAccount,<br/>
SavingsAccount, and AccountTest class.<br/>
The Account class represents a bank account. An account can be used for deposit, withdraw, and<br/>
transfer. Each account has two variables, acctNo and balance. Use String type for acctNo and<br/>
double type for balance. The variables should be private.<br/>
CheckingAccount and SavingsAccount are subclasses of Account. CheckingAccount has an<br/>
additional variable that represents the overdraft amount. It also has a static variable that represent<br/>
the overdraft fee. SavingsAccount has an additional variable that represents the interest rate.<br/>
AccountTest class is the class with the main method. It tests all the methods (including<br/>
constructors) of the three other classes.<br/>
1. Account class<br/>
You will need to write the following methods for the Account class:<br/>
Constructors<br/>
All constructors should be defined as “public”.<br/>
• A one-parameter constructor should be included. The parameter is a given account<br/>
number (of String type). The default balance is zero.<br/>
• A two-parameter constructor should be included. The two parameters are a given account<br/>
number and an initial balance. The initial balance should be non-negative.<br/>
Public Methods<br/>
• getAcctNo – This is a “get” method used to get the account number.<br/>
• getBalance – This is a “get” method used to get the account balance.<br/>
• setBalance – This is a “set” method used to set the account balance.<br/>
Since the account number should not be modified manually, so there should be no set<br/>
method for acctNo.<br/>
• deposit – This method should receive a double value as a parameter. The parameter<br/>
indicates the amount to be deposited into the account. The amount should be positive<br/>
(otherwise it doesn’t do anything and the program should print a message). The account<br/>
balance should be updated accordingly.<br/>
2<br/>
• withdraw – This method should receive a double value as parameter. The parameter<br/>
indicates the amount to be withdrawn to the account and the balance should be decreased<br/>
accordingly. The withdrawal amount should be positive (otherwise it doesn’t do anything<br/>
and the program should print a message). If there is not enough money in the account to<br/>
be withdrawn, a message should be printed and no withdrawal is done.<br/>
• transfer – This method allows transferring money from this account to another account.<br/>
There are two parameters, an object of Account and the amount to be transferred to. The<br/>
amount should be positive (otherwise it doesn’t do anything and the program should print<br/>
a message). The balance of both accounts should be updated accordingly. If there is not<br/>
enough money in this account, a message should be printed and no transfer is done. For<br/>
example, to transfer $100 from account a1 to a2, it should call<br/>
a1.transfer(a2, 100.0)<br/>
• displayInfo – this method takes no parameter. It displays the account information in the<br/>
following format:<br/>
Account number:<br/>
Current balance:<br/>
Overridden Methods<br/>
The following method is inherited from the Object class, and you will need to overwrite it.<br/>
• toString – This method takes no parameter and returns a String object. It returns a String<br/>
object with the account information in the following format:<br/>
Account number:<br/>
Current balance:<br/>
• equals – This method has one parameter of Object type and returns a boolean value. If<br/>
the object that is passed as a parameter is not any type of account, it should return<br/>
false. Two accounts are equal if they have the same acctNo.<br/>
2. CheckingAccount class<br/>
CheckingAccount is a subclass of Account class. It has a new variable called overdraft (using<br/>
double type) that represents the overdraft amount (such as -200.0). A checking account can have<br/>
negative balance as long as it is not lower than overdraft amount. But every time an overdraft is<br/>
done, there is a fixed fee. Use a static variable called fee to represent the fee. This overdraft fee<br/>
is the same for all the checking accounts, so it should be static.<br/>
Constructors<br/>
All constructors should be defined as “public”. Keep in mind that a subclass’s constructor should<br/>
first call a constructor in the super class.<br/>
• A one-parameter constructor should be included. The parameter is a given account<br/>
number. The default balance and overdraft amount are zero.<br/>
3<br/>
• A three-parameter constructor should be included. The three parameters are a given<br/>
account number, an initial balance, and a given overdraft amount. The initial balance<br/>
should be non-negative.<br/>
Public Methods<br/>
• getOverdraft – This is a “get” method used to get the overdraft amount.<br/>
• setOverdraft – This is a “set” method used to modify the overdraft amount.<br/>
• getFee – This is a “get” method used to get the overdraft fee.<br/>
• setFee – This is a “set” method used to modify the overdraft fee.<br/>
Overridden Methods<br/>
The following methods are inherited either from the Object class or the Account class, and you<br/>
will need to overwrite them.<br/>
• toString – This method takes no parameters and returns a String object. It returns a<br/>
String object in the format of:<br/>
Account number:<br/>
Current balance:<br/>
Overdraft amount:<br/>
• withdraw – This method is similar to the withdraw method in Account class except that<br/>
even if there is not enough money in the checking account, a withdraw can be done as<br/>
long as it is within overdraft limit, but overdraft fee will be charged. The new balance<br/>
after the fee charge cannot be lower than the overdraft limit.<br/>
• transfer – This method is similar to the transfer method in Account class except that<br/>
even if there is not enough money in the checking account, a transfer can be done as long<br/>
as it is within overdraft limit, but overdraft fee will be charged. The new balance after the<br/>
fee charge cannot be lower than the overdraft limit.<br/>
• displayInfo – this method takes no parameter. It prints the checking account information<br/>
in the following format:<br/>
Account number:<br/>
Current balance:<br/>
Overdraft amount:<br/>
3. SavingsAccount class<br/>
This class is also a subclass of Account class. It has a new variable called interestRate (using<br/>
double type) that records the interest rate (such as 0.03). Saving accounts do not allow overdraft,<br/>
i.e., the balance cannot be negative.<br/>
4<br/>
Constructors<br/>
All constructors should be defined as “public”. Keep in mind that a subclass’s constructor should<br/>
first call a constructor in the super class.<br/>
• A one-parameter constructor should be included. The parameter is a given account<br/>
number. The default balance and interest rate are zero.<br/>
• A three-parameter constructor should be included. The three parameters are a given<br/>
account number, an initial balance, and a given interest rate. The initial balance should be<br/>
non-negative.<br/>
Public Methods<br/>
• getInterestRate – This is a “get” method used to get the interest rate.<br/>
• setInterestRate – This is a “set” method used to modify the interest rate.<br/>
• addInterest – Add the interest earned to the balance. New balance should be equal to<br/>
(1+interestRate)*balance.<br/>
Overridden Methods<br/>
The following methods are inherited either from the Object class or the Account class, and you<br/>
will need to overwrite them.<br/>
• toString – This method takes no parameter and returns a String object. It returns a String<br/>
object in the format of:<br/>
Account number:<br/>
Current balance:<br/>
Interest rate:<br/>
• displayInfo – this method takes no parameter. It prints the savings account information<br/>
in the following format:<br/>
Account number:<br/>
Current balance:<br/>
Interest rate:<br/>
4. AccountTest class<br/>
For the AccountTest class, you need to include a main method to test all the methods in<br/>
Account, CheckingAccount, and SavingsAccount class. You need to create multiple objects to be<br/>
able to test all the methods (including all the constructors and overridden methods) in all three<br/>
classes. You also need to test multiple cases for different possibilities when applicable. Please<br/>
also include a test case that transfers from a checking account to a savings account and vice<br/>
versa. Please also print sufficient messages about the output.<br/>
5<br/>
Technical Notes<br/>
• At the top of EVERY Java file you create, you must include a comment which states your<br/>
name and what the program does. Follow the standard “Javadoc” commenting style<br/>
(/** ……. */) for formatting your comments.<br/>
• YOU MUST PROVIDE COMMENTS for EVERY method that is included in your<br/>
class. Follow the standard “Javadoc” commenting style (/** ……. */) for formatting<br/>
your comments and include @param for each parameter and @return if there is a return<br/>
type that is not void. You should also include Javadoc comments before each constructor.<br/>
• You do not need to finish writing the entire class before you can start testing it.<br/>
• Programs that do not compile will receive an automatic grade of “F”.<br/>
Submission instructions:<br/>
You need to submit your programs electronically on Canvas.<br/>
Please use a named package for each of your assignment. For example, for assignment 3,<br/>
create a new package and name your package as assg3_yourPirateId (use lower case for<br/>
your pirate id), such as assg3_smithj21. You also need to include a statement such as<br/>
“package assg3_smithj21;” at the beginning of each of your .java file (it will be<br/>
automatically generated in Eclipse if you create the class inside the given package). Please<br/>
follow this naming convention exactly for all future assignments. You will be deducted<br/>
points for not doing so.<br/>
When you submit your files to Canvas, please submit a zip file with your package folder<br/>
inside the zip file. The package folder should include only .java files (make sure you<br/>
include .java files, not .class files). The name of the folder should match with your<br/>
package name. (You can use 7-zip software to zip files/folder). Once your zip file is<br/>
unzipped, it will generate a folder that matches your package name.</p>

Contact Email: Contact@assignmentchef.com