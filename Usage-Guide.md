## Project Setup

1. Add the 'SharePC' class file to the project.
2. Add reference 'rdpcomapi 1.0 Type Library' from the COM tab of the reference option & add the following line in the beginning :
using RDPCOMAPILib;

## Initiating Sessions and Producing Invitation String

1. Create an instance of the SharePC.

    SharePC pc = new SharePC();`

2. To share view with certain users call shareView method & get the invitation string for it. Clients won't be able to control your pc. If you want to share control, you need to call shareControl instead and get another invitation string. shareControl method allows view to controller client by default.


    pc.shareView();`
    String viewInvitation = pc.getInvitationString(16);  // this invitation is for viewers only`
    Console.WriteLine("for view:\n"+viewInvitation);`

    pc.shareControl();
    String controlInvitation = pc.getInvitationString(16); // this invitation allows both viewing and control
    Console.WriteLine("for control:\n"+controlInvitation);

3. To end the connection, call the function disconnect. In case,you've shared both control & view,calling this function from server's end,stops both.

    pc.disconnect();

## Maximum number of clients and authentication
To get the connection string call the function getInvitationString. The argument takes the number that specifies the maximum number of connections allowed. Inside it, connectionString method is called. It takes five arguments. currentSession is the RdpSession member defined in the SharePc class."Test","Group" & "" are respectively authentication string,group name string & password string.

    String temp = pc.getInvitationString(16);
    Console.WriteLine("in main: \n"+temp);
    public String getInvitationString(int clientLimit)
    {

         String invitationString = connectionString(currentSession,"Test", "Group", "", clientLimit); 

         Console.WriteLine("the invitation string: \n" + invitationString);

         return invitationString;
    }
