# Using SharePC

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
````
public static string getConnectionString(RDPSession session, String authString,string group, string password, int clientLimit)
{
     IRDPSRAPIInvitation invitation = session.Invitations.CreateInvitation (authString, group, password, clientLimit);
     
     return invitation.ConnectionString;
}
````
5. To end the connection, call the function Disconnect.
````
public static void Disconnect(RDPSession session)
{
     try
     {
         session.Close();
     }
     catch (Exception Ex)
     {
       // MessageBox.Show("Error Connecting", "Error connecting to remote desktop " + " Error:  " + Ex.Message, MessageBoxButtons.OK, MessageBoxIcon.Error);
         Console.WriteLine("error disconnecting"+Ex);
      }
}
````
