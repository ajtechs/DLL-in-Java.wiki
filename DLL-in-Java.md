Welcome to the DLL-in-Java wiki!

Hi all. After having lot of research in this topic: DLL(Dynamic link library) , I had a found working code that can read or execute a function written in C# to be executed in Java.

Requirements:
1. jni4net-0.8.3.0 library(This is little bit older version of jni4net but i found only this was working one. I tried using jni4net-0.8.8.0 but not worked).
2. C# IDE to generate dll file for your c# code. Better use free IDE like SharpDevelop version 3.2)
3. Eclipse
4. SDK any version greater than JDK 1.6

Steps:

Step 1: First of all I will create a C# code as below:(Please note this will be sample code as you can create your own code)

NetworkInformation.cs

using System;
using System.Net.NetworkInformation;
using System.Collections;

namespace NetworkInformation
{
	public class WindowsNetworkInformation
	{
		public static NetworkInterface activeNetworkInterface = null;
		
		public static bool getNetworkCardDetailswithInternetConnectivity(string hostName)
		{
			NetworkInterface[] networkInterfaceList = NetworkInterface.GetAllNetworkInterfaces();
			foreach (NetworkInterface networkInterface in networkInterfaceList)
        	{
				if(networkInterface.OperationalStatus == OperationalStatus.Up)
				{
					try
					{
						if(null == hostName)
						{
							hostName="www.microsoft.com";
						}
						System.Net.IPHostEntry ipHost =   
                                                System.Net.Dns.GetHostEntry(hostName);
						WindowsNetworkInformation.activeNetworkInterface=networkInterface;
						return true;
					}
					catch
					{
						continue;
					}
				}
			}
			return false;
		}
	
		public static string[] getTrafficDetailsfromNetworkInterface(string hostName)
		{
			if(null == WindowsNetworkInformation.activeNetworkInterface)
			{
				getNetworkCardDetailswithInternetConnectivity(hostName);
			}
			IPv4InterfaceStatistics ipStatistics=activeNetworkInterface.GetIPv4Statistics();
			String[] trafficData=new String[4];
			trafficData[0]=ipStatistics.BytesSent.ToString();
			trafficData[1]=""+ipStatistics.BytesReceived.ToString();
			trafficData[2]=(Convert.ToInt64(trafficData[0]) 
                                                             +Convert.ToInt64(trafficData[1])).ToString();
			foreach (UnicastIPAddressInformation unicastIPAddressInformation in 
                                    activeNetworkInterface.GetIPProperties().UnicastAddresses)
       		        {
           		    if (unicastIPAddressInformation.Address.AddressFamily == 
                                              System.Net.Sockets.AddressFamily.InterNetwork)
           		{
               		trafficData[3]=unicastIPAddressInformation.Address.ToString();
               		break;
          		}
       		}
			return trafficData;
		}
	}
}

Step 2: using Sharpdevelop tool build this code as Library and you will get a dll file in your project.I have created my dll file as WindowsNetworking_x86.dll

Step 3: We will build a jar file for this dll using jni4net. For this extract the jni4net-0.8.3.0-bin.zip to a folder say for example C:\Aj
Now you will see a bin folder in it .i.e after extraction. Iside this you can find a exe named proxygen.exe.
Step 4: Place your dll i.e.<my project code.dll>  file inside this folder
open a command prompt and execute the command
proxygen.exe <my generated dll file> -wd <an output folder for files generated>
e.g. proxygen.exe C:\Aj\jni4net\bin\WindowsNetworking_x86.dll C:\Aj\jni4net\bin\Test

Step 5: Now after executing this a new folder with some files will be generated in folder C:\Aj\jni4net\bin\Test
Step 6: edit and add some informations the build.cmd file inside C:\Aj\jni4net\bin\Test as below
     * Set JAVA_HOME 
     * Set JDK to your PATH
     * Set the dot net framework to path.Here i have used dot net framework 2.0 for my application.You need to set 
       the correct dot net framework path  which you used to generate the dll file.
Step 7: Execute build.cmd
Step 8: Now you can see two files are generated: WindowsNetworking_x86.j4n.dll and WindowsNetworking_x86.j4n.jar
Step 9 Now copy the files to your Java project:
     * jni4net.j-0.8.3.0.jar
     * jni4net.n-0.8.3.0.dll
     * jni4net.n.w32.v20-0.8.3.0.dll
     * jni4net.n.w32.v40-0.8.3.0.dll
     * WindowsNetworking_x86.dll
     * WindowsNetworking_x86.j4n.dll
     * WindowsNetworking_x86.j4n.jar
Step 10: Test your java application whether your dot net functions are working in your application as below:

import java.io.File;
import java.io.IOException;
import net.sf.jni4net.Bridge;
import networkinformation.WindowsNetworkInformation;

public class Test
{
	public static native String[] getTrafficDetailsfromNetworkInterface(String hostname);
	
	public static void main(String[] args) throws IOException
	{
		final String PATH=System.getProperty("user.dir");
		final String PATHSEPERATOR=System.getProperty("file.separator");
		Bridge.setVerbose(true);
                Bridge.init();
		Bridge.setDebug(true);
		Bridge.LoadAndRegisterAssemblyFrom(new            
                                 File(PATH+PATHSEPERATOR+"lib"+PATHSEPERATOR+"WindowsNetworking_x86.j4n.dll"));
                String[] test=WindowsNetworkInformation.getTrafficDetailsfromNetworkInterface(null);
                System.out.println(test[2]);
	}
}

Step 11: Huurrraiii it worked !!!!!!!!!!!!!!!!!!

 