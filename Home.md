Welcome to the EasyVPN wiki!

EasyVPN is a tool to enable you to access your remote intranet contents from anywhere, you can use whatever clients like putty, WinSCP or mRemoteN to access your remote machine, file system or remote desktop.

EasyVPN includes EasyVPNSerer and EasyVPNClient

EasyVPNServer needs to be deployed to a machine with public ip address.
EasyVPNClient should be launched on a machine within the intranet, and then you'll be able to access your intranet resource from wherever you want.

EasyVPNServer
Usage: java EasyVPNServer <remote port number> <local port number>

EasyVPNClient:
Usage: java EasyVPNClient <EasyVPNServer host name> <port number> <Service Host Name> <Service Port Number>