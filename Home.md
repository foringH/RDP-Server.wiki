# Using SharePC

1. Add the 'SharePC' class file to the project.
2. Add reference 'rdpcomapi 1.0 Type Library' from the COM tab of the reference option & add the following line in the beginning :
````
using RDPCOMAPILib;
````
3. Create an instance of the SharePC.
````
SharePC pc = new SharePC();
````
4. To start sharing call the function shareControl.
````
 pc.shareControl();
````
````
public void shareControl()
{
    createSession();
    ConnectWithControl();
           
}
````
5. To start Sharing view,call the function shareView.
````
pc.shareView();
````
````
public void shareView()
{
    createSession();
    connectWithView();
}
````
6. To get the connection string call the function getInvitationString. The argument takes the number that specifies the maximum number of connection allowed.
````
 String temp = pc.getInvitationString(16);
 Console.WriteLine("in main: \n"+temp);
````
````
public String getInvitationString(int clientLimit)
{
     String invitationString = connectionString(currentSession,"Test", "Group", "", clientLimit);
     Console.WriteLine("the invitation string: \n" + invitationString);

     return invitationString;
        
}
````
````
private string connectionString(RDPSession session, String authString,string group, string password, int clientLimit)
{
     IRDPSRAPIInvitation invitation = session.Invitations.CreateInvitation (authString, group, password, clientLimit);
     
     return invitation.ConnectionString;
}
````
7. To share control for certain users & just share view with others. Call shareControl method & get the invitation string for it. Then again call the shareView method & get another invitation string for it.
````
pc.shareView();
String viewInvitation = pc.getInvitationString(16);  
Console.WriteLine("for view:\n"+viewInvitation);
pc.shareControl();
String controlInvitation = pc.getInvitationString(16);
Console.WriteLine("for control:\n"+controlInvitation);
````
8. To end the connection, call the function disconnect. In case,you've shared both control & view,calling this function from server's end,stops both.
````
public void disconnect()
{
     try
     {
         currentSession.Close();
     }
     catch (Exception Ex)
     {
       // MessageBox.Show("Error Connecting", "Error connecting to remote desktop " + " Error:  " + Ex.Message, MessageBoxButtons.OK, MessageBoxIcon.Error);
         Console.WriteLine("error disconnecting"+Ex);
      }
}
````
