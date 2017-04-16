# Using SharePC
## How to Use SharePC

1. Add the 'SharePC' class file to the project.
2. Create an instance of the SharePC.
````
SharePC pc = new SharePC();
````
3. To start sharing call the function shareControl.
````
 pc.shareControl();
````
````
public void shareControl()
{
    createSession();
    Connect(currentSession);
           
}
````
4. To get the connection string call the function getInvitationString. The number specifies the maximum number of connection allowed.
````
 String temp = pc.getInvitationString();
 Console.WriteLine("in main: \n"+temp);
````
````
public String getInvitationString()
{
     String invitationString = getConnectionString(currentSession,"Test", "Group", "", 16);
     Console.WriteLine("the invitation string: \n" + invitationString);

     return invitationString;
        
}
````

